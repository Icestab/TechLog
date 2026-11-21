---
title: "决策模型不是聊天模型：把 Jev 接进 Hindsight 整合链路（地区锁、16 题上限、计费三坑）"
date: 2026-11-21T21:00:00+08:00
draft: false
description: "给 Hindsight 整合链路接决策模型的完整记录：成本 A/B 推翻直觉、Jev 地区锁改道百炼、16 题上限让补丁上岗，以及免费模型的计费读法。"
tags: ["hindsight", "jev", "decision-model", "newapi", "百炼", "token 成本"]
categories: ["技术日志"]
---

先做了一轮「夜间 4 点集中整合 vs auto 整合」的 token 成本 A/B，结论反直觉；随后把决策模型（Jev/System One）接进 Hindsight 的 consolidation 快筛路径，想把 auto 模式多花的思考 token 砍回来。结果获取路径一路踩坑：插件名对不上、地区锁、模型名白名单死锁、16 题上限，一个不落。本文是这条线的完整记录。

## 一、现象

两个问题驱动：

1. 「把整合集中到夜间 4 点是否真的节约 token？」——此前凭直觉认为批量省，但没有同口径数据。
2. Hindsight 1.2.1 起原生支持决策模型（`engine/decision_model.py`，System One 协议），consolidation 路径可以用它做「复述/闲聊」快筛，只有需要真正写观察的事实才进 LLM。想接来试试，但 Jev 的获取路径一路踩坑。

## 二、排查过程（按时间线）

### 2.1 成本 A/B：批量 vs auto（11-16 起 5 天）

对比口径：按 retain 数归一化（消除活动量差异），数据来自 Hindsight `llm_requests` 表（经容器内 pg0 直查，`pg0.info("hindsight").uri` 拿连接串）。

```sql
select
  sum(case when operation='consolidation' then 1 else 0 end),
  sum(case when operation='consolidation' then coalesce(input_tokens,0) end),
  ...
  sum(case when operation='retain' then 1 else 0 end)
from llm_requests
where bank_id='hermes' and started_at >= $1 and started_at < $2
```

结果（单价 in ¥1/M、out ¥2/M、cache ¥0.025/M，thoughts 按 output 计）：

| 指标 | 批量期 10-22~11-15 | 实验期 11-16~11-21 | 变化 |
|---|---|---|---|
| ¥/retain | ¥0.0064 | ¥0.0162 | ×2.5 ↑ |
| calls/retain | 1.09 | 2.17 | ×2.0 ↑ |
| thoughts/retain | 1,350 | 3,723 | ×2.8 ↑ |
| 缓存命中 | 44% | 31% | ↓ |

结论：**auto 整合比夜间批量贵 2.5 倍**（批量摊薄了调用数与思考块，且批内连续调用缓存命中高）。但权衡后保持 auto（记忆新鲜度优先），于是转向用决策模型把成本砍回来。

### 2.2 决策模型接入面（Hindsight 内置，零开发）

`config.py` 与 `engine/decision_model.py` 确认：

- 支持 provider：`typesafe`（System One，`POST <base_url>/v1/systemone`）、`hindsight`、`cloudflare`、`openai`（Decisions API `POST <base_url>/v1/decisions`）
- per-op 覆盖环境变量：`HINDSIGHT_API_{RECALL,REFLECT,CONSOLIDATION}_DECISION_MODEL_{PROVIDER,API_KEY,MODEL,BASE_URL}`
- `DEFAULT_CONSOLIDATION_USE_DECISION_MODEL = True`：设好 provider 即生效——triage 先把「复述/闲聊」结案，其余进 LLM
- 共识：recall 重排继续留给 Qwen3-Reranker（专业排序模型），只开 consolidation

### 2.3 Jev 获取路径的三个坑

**坑 1：newapi 找不到「jev」插件**。官方插件市场里叫 **「TypeSafe」**（QuantumNous/new-api-plugins 仓库，key=`typesafe`，路由 `/v1/systemone` + `/typesafe/v1/systemone` 双注册，最新 1.2.0），搜「jev」搜不到。

**坑 2：opencode zen 的 Jev 被地区锁死**。第三方汇总文给的地址起初无法核实（两派来源打架），最后用官方模型注册表拍板：

```bash
$ curl -s https://opencode.ai/zen/v1/models | jq '.data[] | select(.id|test("jev")) | {id, api}'
# jev-1.13 / jev-1.13-free 都是:
# "api": {"systemone": {"base_url": "https://opencode.ai/inference/systemone/v1"}}
```

（`/zen/v1/systemone` 是旧别名，两条路径都真实存在——乱写路径对照组返回 404，这两条返回 403。）但从国内 NAS 实测：

```
403 {"type":"error","error":{"type":"RegionError","message":"This model is not available in your country"}}
```

opencode 渠道此路不通。**改为阿里百炼 `decision-model-preview`**（2026-09-24 上线）：

| 项 | 值 |
|---|---|
| 协议 | TypeSafe System One 原生兼容（noul/choice/score） |
| 端点 | `POST /compatible-mode/v1/systemone`（DASHSCOPE_API_KEY） |
| 价格 | 限时免费（北京+新加坡，截止日未公布） |
| 上下文 | 65,536；限流 1200 请求/分钟、200 万 token/分钟 |
| 实测延迟 | p50 46ms 左右，输出 0 token |

**坑 3：单请求 16 题上限**（下面 2.5 详述）。

### 2.4 接线（newapi 侧：任务插件与模型名白名单）

newapi 过 System One 线格式要走任务插件机制，官方插件叫「TypeSafe」（key=`typesafe`，任务插件渠道类型），装好后 `/v1/systemone` 路由就位。但接 Jev 时撞上一个上游 bug，值得完整记一笔。

插件源码里模型名白名单是硬编码的四个官方名（`jev-1.14.0`、`jev-1.13.0`、`jev-latest`、`jev-preview`），而且校验发生在模型重定向**之后**（取 `ctx.upstreamModel || ctx.model`）。于是死锁：

- 不做重定向，发 `jev-1.13.0` → 上游（opencode）查无此模型——它的真名是 `jev-1.13`，不带 `.0`；
- 做重定向 `jev-1.13.0` → `jev-1.13` → 请求体正确了，插件却校验改名后的 `jev-1.13` 不在白名单，直接报：

```
Unsupported TypeSafe model; use a declared Jev model or map an alias to it
```

报错文案让你「map an alias to it」，但映射过去恰好被它自己拒了——白名单与上游命名没有交集，配置层无解。这是上游已知 bug（issue QuantumNous/new-api-plugins#3，修复分支已写好、按「原名或改名后任一命中即放行」放宽校验，截至本文未合并）。本地补丁两步走：

1. **1.2.1-local**：照 issue #3 的修法放宽校验，实质一行——`if (!MODELS.includes(model) && !MODELS.includes(ctx.model))`。Jev 名字死锁解除，请求可达上游；
2. Jev 随后撞上地区锁（坑 2）放弃，改百炼同协议模型——白名单里又没有百炼的名字，于是 **1.2.2-local** 补上 `decision-model-preview` 与 `decision-model-preview-2026-09-24` 两个名字，百炼直通。

补丁以 plugin.js 整文件上传安装（管理面板 → 任务插件 → 插件市场 → 上传）；上游哪天合并 #3，删本地版换正式版即可。

渠道配置两处容易填错：

- **Base URL 必须带业务空间 ID**：`https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode`。dashscope 通用域名（`dashscope.aliyuncs.com/compatible-mode/v1/systemone`）实测 404——决策模型只挂在业务空间网关上。插件会剥掉 Base URL 尾部的 `/v1` 再拼 `/v1/systemone`，所以填到 `compatible-mode` 层或 `compatible-mode/v1` 都行。
- 模型名直接用 `decision-model-preview`，无需重定向。

三型混合题一发实测（choice/noul/score 同请求）：200、56ms、`usage.input_tokens` 正常返回，choice 带 probabilities、score 带 legend 与置信度——响应结构比单题冒烟丰富，Hindsight 的解析不用动。

### 2.5 接线（Hindsight 侧）与冒烟 4 成 4 败 → 16 题上限

Hindsight 侧经实测确认链路通：

```bash
$ curl -X POST https://<内网 newapi 网关>/v1/systemone \
    -H "Authorization: Bearer ***" -H 'Content-Type: application/json' \
    -d '{"model":"decision-model-preview","state":"The sky is blue.","questions":{"q1":{"type":"noul","instructions":"Is this statement about the sky?"}}}'
{"answers":{"q1":{"noul":1,"type":"noul"}},"latency_ms":37,"model":"decision-model-preview","request_id":"...","usage":{"input_tokens":21}}
```

（顺带：`"model":"jev"` 别名不被映射，返回 `{"detail":"model \"jev\" is not served by this plugin"}`，直接用正式模型名。）

compose 增量（只开 consolidation，recall/reflect 不动）：

```yaml
      HINDSIGHT_API_CONSOLIDATION_DECISION_MODEL_PROVIDER: typesafe
      HINDSIGHT_API_CONSOLIDATION_DECISION_MODEL_BASE_URL: https://<内网 newapi 网关>
      HINDSIGHT_API_CONSOLIDATION_DECISION_MODEL_API_KEY: ***
      HINDSIGHT_API_CONSOLIDATION_DECISION_MODEL_MODEL: decision-model-preview
```

启动日志确认：`Decision model (consolidation): provider=typesafe, model=decision-model-preview`，global provider 仍为 `none`。

配置生效后第一次真实 consolidation，triage 大半失败：

```
2026-11-21 13:24:55 [CONSOLIDATION][triage] facts=8 asked=8 restates=2 chatter=0 decision_input_tokens=8963 seconds=0.58
```

`llm_requests` 里 `model=decision-model-preview` 4 条 success 4 条 error，错误原文：

```
UpstreamHTTPError: HTTP 400 from https://<内网 newapi 网关>/v1/systemone:
{"detail":"{\"code\":\"ValidationError\",\"message\":\"<400> InternalError.Algo.ValidationError:
questions: 20 exceeds the limit of 16\",\"request_id\":\"...\"}"}
```

翻失败请求的 `input` 列看请求体：triage 是**每条事实一个请求**，题数 = `relation`(1) + `match`(1) + N 个候选观察 × 2（`covers_oN`/`touches_oN`）。`consolidation/triage.py` 里 `MAX_CANDIDATES = 10` → 最多 22 题 > 百炼 16。候选 ≤7 的事实（≤16 题）成功、>7 的全失败**降级 LLM**——恰恰候选最多（最该筛）的事实全漏给了最贵的路径。

而 Hindsight 自带的分包器 `MAX_QUESTIONS = 700`（`decision_rerank_interface.py`，按 Jev 的 ~750 题/请求校准）只在 `ask_all()` 里生效，triage 走的是单请求 `ask()`，没有按题数分包的机会；也不存在「每请求题数上限」的配置项。

### 2.6 本地补丁：MAX_CANDIDATES 10→7

`patches/triage.py` bind mount 进容器（挂到容器内 `engine/consolidation/triage.py`，只读），改动一处：

```diff
-#: Candidates offered per fact: the head of the fact's own recall, which is ranked.
-MAX_CANDIDATES = 10
+#: 2026-11-21 本地补丁：10 → 7。triage 每事实一个 System One 请求，题数 = relation(1) +
+#: match(1) + N×2(covers/touches)；上游按 Jev 的 ~750 题/请求校准，但百炼 decision-model-preview
+#: 上限 16 题/请求，N=10 时 22 题全撞 400 ValidationError 降级 LLM（候选越多越漏），N=7 时
+#: 2+2×7=16 正好卡线。差的 3 个是低相关尾部候选，对判重影响很小。
+MAX_CANDIDATES = 7
```

宿主文件属主需与容器运行 UID 一致（本镜像 rootless 跑 UID 1000，`chmod 644` 即可读）。升级镜像时 diff 上游是否已修（按题数分包/可配题数上限），修了删挂载回滚。

## 三、根因

三个独立根因：

1. **「批量省 token」的直觉只对了一半**：批量省的是触发次数的固定开销 + 思考块摊薄 + 批内缓存；单条记忆的边际处理成本不变。auto 模式每条记忆孤零零触发整轮（2.17 调用/记忆、思考 3,723/记忆），所以贵 2.5 倍。
2. **16 题上限**：决策模型的「每请求题数上限」是服务端属性（Jev ~750、百炼 16），Hindsight 的分包器按 Jev 校准且只在 `ask_all` 路径生效，triage 单请求路径无防护。
3. **newapi 显示 token 为 0 不是没记账**：任务插件的用量存 `logs.other.usage_facts.input_tokens`（每笔真实），不回填 `prompt_tokens` 标准列；`quota=0` 是计费表达式单价配的 0（免费模型）。

## 四、解决方案

1. Hindsight compose 加 4 行 per-op 决策模型环境变量（见 2.5），global provider 留 `none`。
2. `patches/triage.py` bind mount，`MAX_CANDIDATES = 7`（见 2.6 diff）。
3. newapi 侧：TypeSafe 任务插件渠道指向百炼 System One 端点（Base URL 填 `/v1` 的上一层，插件拼 `/v1/systemone`），模型名白名单本地补丁 1.2.1-local → 1.2.2-local（见 2.4）。

## 五、验证

- 补丁后再次触发真实 consolidation：

```
2026-11-21 13:34:18 [CONSOLIDATION][triage] facts=8 asked=8 restates=2 chatter=0 decision_input_tokens=19412 seconds=4.37
```

- `llm_requests` 近 5 分钟 `model=decision-model-preview`：**8 成 0 败**（补丁前 4 成 4 败）。
- 双侧对账一致：Hindsight `llm_requests` 计 28,375 input（triage 两轮 8,963+19,412）≈ newapi `usage_facts` 合计 28,517（14 次含 2 次 curl 冒烟），平均 ~2,037 input/次、output 恒 0。
- 降级路径边界：triage 请求失败时事实转 LLM 处理（`return_exceptions=True`，「a failed request must not cancel the others」），无数据损坏风险。

## 六、坑与注意点

- **决策模型 ≠ 聊天模型**：线格式是 System One（`state` + 类型化 `questions`），不是 Chat Completions，普通 OpenAI 兼容渠道过不去；要走 newapi 的**任务插件（Task Plugin, type=61）**机制。
- **官方插件叫「TypeSafe」不叫「jev」**；插件的 `icon` 字段只认 LobeHub 图标名或 `text:XX` 文字头像，**内联 data URI 和远程 URL 会被拒绝**（`docs/plugin-api/v1.md`），厂商 logo 走 sidecar 文件随包分发。
- **模型名精确匹配，且校验在重定向之后**：插件对 `jev` 别名不映射；opencode 的 `jev-1.13` 与 TypeSafe 的 `jev-1.13.0` 命名不一致会撞白名单（本地补丁解决，见 2.4）；百炼的 `decision-model-preview` 同样要进白名单。
- **百炼端点挂在业务空间网关**：dashscope 通用域名下没有 `/systemone` 路由（实测 404），Base URL 必须是带 `{WorkspaceId}` 的网关地址。
- **第三方汇总文的端点地址不可信**：两派来源打架时以官方模型注册表 `GET /zen/v1/models` 的 `api.systemone.base_url` 为准；验证路径存在性可用乱写路径对照（404 vs 403）。
- **16 题上限要自己防**：任何 System One 服务端的题数上限都是服务端属性，Hindsight 分包器按 token 和 700 题切，小状态多题的请求会整体超限；撞限的报错是 `questions: N exceeds the limit of 16`。
- **newapi 任务插件的 token 显示**：`logs.other.usage_facts.input_tokens` 才是真数，`prompt_tokens`/`completion_tokens` 列为 0；查账要走 JSON 字段：`sum(((other::json)->'usage_facts'->>'input_tokens')::bigint)`。
- **免费模型的计费表达式**：`tier("base", u("input_tokens") * 0 / 1000000)` 里的 `0` 是单价，免费期结束改这里即可恢复计费；不配表达式回退按次计价。
- **bind mount 打补丁的回滚**：compose 里删挂载行即回镜像原版；升级镜像时必须 diff 上游是否已修。
- 决策模型的概率校准与 Jev 不同款（有实测文警告「文档示例阈值会让自动化率变 0%」），实验期要盯 triage 的 restates/chatter 结案比例是否异常——**待观察（实验数据 3-5 天后出）**。

## 七、可迁移的结论

1. **决策模型的接入成本在「协议适配」而非「模型能力」**：System One 是独立线格式，网关要任务插件类机制才能过；但 Hindsight/百炼/TypeSafe 都说同一套 noul/choice/score 原语，一朝接通即可换上游（Jev → 百炼只改 base_url + 模型名）。
2. **「每请求上限」类参数（题数/图片数）是跨服务集成的隐藏契约**：客户端按 A 服务校准的分包器打 B 服务必撞墙，且撞限后的降级路径（退回贵的 LLM）会让成本不降反升——冒烟时要看错误率，不能只看 happy path。
3. **批量 vs 增量的成本对比必须按业务量归一化**（¥/记忆而非 ¥/天），否则活动量差异会淹没真实信号。
