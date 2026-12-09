---
title: "Hindsight 换脑记：切 DeepSeek V4.1 Flash、补 x-opencode-session、思考强度按操作拆开调"
date: 2026-12-09T19:00:00+08:00
draft: false
description: "opencode 降价六成后，把记忆服务的 LLM 换成 DeepSeek V4.1 Flash：补上被网关吃掉的会话头、用缓存路由 A/B 实锤验证、思考强度按延迟与质量重新分档。"
tags: ["hindsight", "opencode", "deepseek", "newapi", "reasoning-effort", "LLM网关", "记忆系统"]
categories: ["技术日志"]
---

两件事撞在一起，促成了这次计划内的「换脑」：

1. **opencode Zen 的 DeepSeek V4.1 Flash 降价 60%**：官方价格页挂着 `DeepSeek V4.1 Flash (60% off)`，输入 ~~$0.30~~ → **$0.12**/M、输出 ~~$1.20~~ → **$0.48**/M、缓存读 ~~$0.006~~ → **$0.0024**/M；
2. mimo 额度告急，Hindsight 需要新上游。

于是决定：Hindsight 的 LLM 从 mimo-v2.6-flash 切到 deepseek-v4.1-flash（经内网 newapi 网关记账），并**放开此前为省成本关掉的思考**——降价后思考 token 便宜了，官方对各操作的思考建议也和之前的省钱配置不同，正好全面重排。

环境：Hindsight 1.3.1-slim（Docker Compose）、new-api v1.0.0-rc.51（内网 LLM 网关）、opencode Zen（DeepSeek V4.1 Flash 1017）、PostgreSQL 16。影响面是记忆服务的全部 LLM 调用（retain / consolidation / reflect / 心智模型刷新），切换期间零中断。

## 一、现象：不是故障，是三个前置问题

这次没有报错日志可查，要解决的是三个前置问题：

- opencode 上游对客户端有反滥用要求：自报 User-Agent、`x-opencode-client`、每会话稳定的 `x-opencode-session`（缺 client 头按匿名档限流；缺 session 头丢 prompt cache 路由，Zen 曾警告未来会直接拒）。Hindsight 作为 OpenAI 兼容客户端**不会自动发这些头**；
- Hindsight 各操作的思考强度（`reasoning_effort`）之前是「一刀切」的省钱配置（心智模型刷新和 reflect 关思考），切到推理模型后需要按操作重新分档；
- 上游价格变了，网关（newapi）的计费表达式需要同步。

## 二、排查过程

### 2.1 Hindsight 到底发不发 opencode 的头？——源码考古

先在 Hindsight 容器里搜源码（1.3.1-slim）：

```
$ grep -rn "x-opencode" /app/api/hindsight_api
/app/api/hindsight_api/engine/cache_affinity.py:42:OPENCODE_SESSION_HEADER = "x-opencode-session"
```

结论有三层：

1. **`x-opencode-session` 会自动注入**：`cache_affinity.py` 的 `apply_opencode_session()`，值是每个操作 run 的 trace_id 哈希成 32 位十六进制（同一 run 内所有调用含重试共用，不同 run 不同）——正是「会话内稳定」的语义。三个 provider 路径（openai_compatible / anthropic / openai_responses）都调它；
2. **但它按 host 白名单触发**：`_OPENCODE_DOMAINS = ("opencode.ai",)`——走 newapi 网关时 host 是 `<内网网关域名>`，整个跳过；
3. **UA 和 x-opencode-client 完全不发**：OpenAI SDK 默认 UA 是 `OpenAI/Python 2.24.0`，缺 client 头会被 Zen 按匿名档限流（Hermes 之前踩过同款坑）。

UA/client 的解法是官方配置项（**不是补丁**）：`HINDSIGHT_API_LLM_DEFAULT_HEADERS`，JSON 字典，透传给 SDK 的 `default_headers`。实测（Hindsight 容器内自带 openai SDK 2.24.0）：

```
c = openai.AsyncOpenAI(base_url="https://example.com/v1",
                       default_headers={"User-Agent": "hindsight/1.3.1", "x-opencode-client": "hindsight"})
→ User-Agent = hindsight/1.3.1        # 覆盖了 SDK 默认 UA
→ x-opencode-client = hindsight       # 正常附加
```

### 2.2 让 session 头走网关也自动注入——一行补丁

把镜像里的 `cache_affinity.py` 拷到 `patches/`，只改一行：

```diff
-_OPENCODE_DOMAINS = ("opencode.ai",)
+_OPENCODE_DOMAINS = ("opencode.ai", "<内网网关域名>")
```

compose 里 bind mount 覆盖（与此前 memory_engine.py 记账补丁同款套路）：

```yaml
- ./patches/cache_affinity.py:/app/api/hindsight_api/engine/cache_affinity.py:ro
```

小坑一枚：给这行加注释时续行缩进了 1 个空格，代码行跟着缩进直接 `IndentationError: unexpected indent`——Python 注释可以任意缩进，但**代码行不行**。

副作用评估：发往网关的其它模型（mimo 等）也会带上这个头，上游不认识则忽略，无害。该函数是 user-wins 语义（`setdefault`），所以 `LLM_DEFAULT_HEADERS` 里**不要**再写静态 session，写了也会被动态值盖掉。

### 2.3 验证 session 头真的到达上游——缓存路由 A/B

直觉的验证法（带/不带头打一发看状态码）**无效**：Zen 目前并不硬拒缺 session 的请求，两边都 200。改用 session 头的本职用途做证据——prompt cache 路由（同 session 落同一后端缓存组）：

```
同一段 431-token prompt，max_tokens=1：
session=aaaa…（预热）   cache_read = 0    cost = $5.22e-05
session=bbbb…（换值）   cache_read = 0    ← 不同 session = 不同缓存组，miss
session=aaaa…（回原值） cache_read = 384  ← 回到同组，hit
无 session（对照）      cache_read = 384  ← 兜底分组（此前已暖）
```

**bbbb miss 而 aaaa hit 是决定性证据**：如果网关把头丢了，所有请求会落在同一组，bbbb 应该照样命中。顺带看到收益：命中后 cost 约为冷启动的 **1/7**（$5.2e-05 → $7.0e-06）。

### 2.4 思考强度研究

**DeepSeek V4.1 Flash 在 Zen 上的档位**（`GET /zen/go/v1/models` 官方模型卡）：`reasoning.effort = ["low", "high", "max"]`——**没有 medium**。实测四档（同一道小学数学题，看 reasoning_tokens / cost）：

| reasoning_effort | reasoning_tokens | cost |
|---|---|---|
| 不发参数（默认档） | 45 | $2.89e-05 |
| none | 0（无 reasoning_content） | $3.72e-06 |
| low | 52 | $3.23e-05 |
| high | 38 | $2.56e-05 |
| max | 65 | $3.85e-05 |

- `none` 实测可把思考完全归零（这条对 Hindsight 的 `REASONING_EFFORT=none` 很关键，不像某些家会直接 400）；
- 默认档在 high/low 同量级，社区实测说法是「不设置思考强度 ds 默认就是 high」；
- max 过度思考反而质量下降（社区反馈），别用。

**Hindsight 官方对思考强度的口径**（官方 Performance/Models 文档）：

- extract/consolidation 路径：`set it low — extra reasoning tokens are pure latency`（推荐 low）；
- 心智模型刷新：官方 per-op 示例配的是 **high**（「consolidation can run at medium while mental model refresh stays at high」）——凌晨批处理，质量即价值；
- reflect：官方无推荐值；`none` 在文档里的定位是「给自托管推理模型掐 thinking block 的工具值」，不是给 reflect 的建议。

**两个隐藏机制**（读源码发现，文档没写）：

1. 心智模型刷新的配置 fallback 链是 `MENTAL_MODEL_REFRESH > REFLECT > 全局`——因为**刷新内部就是跑一遍 reflect agent**（源码注释 "Run reflect with the source query"）。所以 llm_requests 里 `scope=reflect/reflect_tool_call` 的条目也可能是凌晨刷新的内部调用，不全是用户触发的 reflect；
2. **超时配套**：`HINDSIGHT_API_MENTAL_MODEL_REFRESH_LLM_TIMEOUT` 的 fallback 是全局 `HINDSIGHT_API_LLM_TIMEOUT`（120 秒），**不是** reflect 的超时。给刷新开思考必须同时调高它，否则单次调用被 120 秒掐死、刷新整体失败——此前那次「思考导致刷新超时」的事故（后来写成了[《报错让你调大超时，真因是模型的思考 token》](/posts/2026-10-10-thinking-model-read-timeout/)）根源就是这个。官方原话：「Nobody is waiting on a background refresh, so this is usually set much higher」。

### 2.5 网关计费同步

new-api v1.0.0-rc.51 的模型定价在 `options` 表的 `billing_setting.billing_expr`（tiered_expr 表达式）。本次在面板上手动调成折扣价：

```
"deepseek-v4.1-flash": "tier(\"base\", p * 0.12 + c * 0.48 + cr * 0.0024)"
```

与官方 60% off 价完全一致；实测账单反推（23 prompt + 2 completion = $3.72e-06）分毫对得上。注意 `/zen/go/v1/models` 模型卡上的 `cost` 字段（0.15/0.6）与折扣实付价（0.12/0.48）不一致，**以价格文档页的 (60% off) 行和实测账单为准**。

## 三、设计结论（无故障，此节是设计判断）

1. opencode 的三个身份头里只有 `x-opencode-session` 有自动化注入，且被 host 白名单挡在网关之外——**多一层网关就丢了「直连等价」的两个特性**（session 注入 + UA 透传），必须显式补齐；
2. 思考强度的「开/关」不该按写入/输出二分，该按**延迟敏感 vs 质量敏感**分：用户在线等的 reflect 要轻思考，凌晨批处理的心智模型刷新反而最值得花思考；
3. 刷新超时的 fallback 链是隐藏陷阱：给后台任务开思考，配套超时必须一起改。

## 四、解决方案

### 4.1 补丁（patches/cache_affinity.py + bind mount）

见 2.2 的 diff 和 compose 片段。回滚：删掉 bind mount 那行。升级镜像时 diff 上游。

### 4.2 Hindsight 配置（docker-compose.yml 片段）

```yaml
HINDSIGHT_API_LLM_BASE_URL: https://<内网网关域名>/v1   # 记账照旧走网关
HINDSIGHT_API_LLM_API_KEY: ${NEWAPI_KEY}
HINDSIGHT_API_LLM_MODEL: deepseek-v4.1-flash
# opencode 身份头（session 不在此配置，由补丁动态注入）
HINDSIGHT_API_LLM_DEFAULT_HEADERS: '{"User-Agent": "hindsight/1.3.1", "x-opencode-client": "hindsight"}'
# 思考强度按操作分档
HINDSIGHT_API_RETAIN_LLM_REASONING_EFFORT: "low"
HINDSIGHT_API_CONSOLIDATION_LLM_REASONING_EFFORT: "low"
HINDSIGHT_API_REFLECT_LLM_REASONING_EFFORT: "low"
HINDSIGHT_API_MENTAL_MODEL_REFRESH_LLM_REASONING_EFFORT: "high"
# 配套超时：fallback 是全局 120s，开思考必须调高
HINDSIGHT_API_MENTAL_MODEL_REFRESH_LLM_TIMEOUT: "450"
```

## 五、验证

1. **启动日志**确认每个操作的槽位解析正确（`reasoning_effort=low/low/low/high`，全局槽 `not sent`）；
2. **记账确认**：`GET /v1/default/banks/{bank}/llm-requests` 显示新调用 `model=deepseek-v4.1-flash, scope=reflect_tool_call`，决策模型（hs-decide-1-flash）不受影响；
3. **思考恢复**：reflect 冒烟 `thoughts_tokens: 96`（此前 none 时为 0）；
4. **缓存路由 A/B**（2.3）证明 session 头穿过网关参与 Zen 缓存路由；
5. 服务 healthy、日志零报错、recall/reflect 冒烟通过。

待观察（试用期两天）：当晚 4 点首次带 high 思考的心智模型刷新（耗时 + 质量）；consolidation 在 low 档的结案/送审比例；账单里思考 token 占比（对比 mimo 时代的 25%）。

## 六、坑与注意点

- **验证「头是否到达上游」不能看状态码**：Zen 不硬拒缺 session 的请求（200 照给），要用缓存命中做证据——同 session 命中 / 异 session miss 才是铁证；
- **`LLM_DEFAULT_HEADERS` 里别写静态 session**：会和动态注入打架（per-request extra_headers 赢），只放 UA + client；
- **deepseek 没有 medium 档**（low/high/max），配 `medium` 属于无效值；
- **给后台任务开思考，配套超时必须一起调**（fallback 陷阱见 2.4）；
- **llm_requests 的 scope 会误导**：`reflect*` 不一定是用户触发的，凌晨刷新也在用 reflect agent；
- 网关模型卡 `cost` 字段与实付折扣价可能不一致，以文档价格页 + 实测账单为准；
- 回滚方案全程保留：compose 备份改回 mimo 只需一行。

## 七、可迁移的结论

1. **多一层 LLM 网关会静默丢失上游的「协议级」要求**（身份头、cache 路由头）——接新上游前先问「直连客户端会发什么头」，网关转发是否覆盖；
2. **「验证头有没有生效」要用该头的本职功能做证据**（缓存路由、限流档位），状态码 200 不代表头生效；
3. **LLM 的思考强度按「延迟敏感 vs 质量敏感」分档，不按写入/输出分**：在线问答宁可不思考，无人等待的批处理反而最值得开；
4. 接推理模型前先查档位表（low/high/max 还是 minimal/xhigh）和默认档，各家不一样，配错值轻则无效重则 400。

谁适合跟着换：有内网网关、愿意花半小时做头验证的记忆/批处理类服务，六折的推理模型是真香现场；谁该留在原地：直连上游、或上游本来就给你发全套身份头的客户端——没有「网关吃头」这层问题，就不必碰补丁，改两行配置即可。
