---
title: "更快的模型为什么让流水线变慢 6 倍：Hy4 Flash 接入记忆服务的实测复盘"
date: 2026-12-13T08:30:00+08:00
draft: false
description: "把记忆服务的上游换成吞吐高 2–4 倍的 Hy4 Flash，真实流水线却慢 3.5–6 倍、单次贵约 1.9 倍：思考只有两档、思考 token 按输出价计费、300 秒墙钟直接砍掉后台刷新。"
tags: ["LLM 选型", "思考强度", "reasoning tokens", "Hindsight", "订阅制计费", "基准测试"]
categories: ["踩坑记录"]
---

换订阅套餐那天，配额和模型目录一起变了。顺手把一个更便宜、吞吐更高的小模型（腾讯混元 Hy4 Flash）接进记忆服务做上游，还按自己一贯的偏好把**所有操作的思考全部打开**——想着降价了、也更快了，没理由压着不用。

单次调用看起来一切正常。跑满一个多小时才发现：抽取类操作从 10 秒级涨到 40–60 秒级，后台的心智模型刷新干脆在 300 秒墙钟上被砍掉。**更快的模型，把整条流水线拖慢了 3.5–6 倍。**

环境：Hindsight 1.3.2-slim（Docker，内嵌 PostgreSQL），自建 new-api 网关，上游为 OpenCode Go 订阅渠道；单机 NAS，容器限额 1 CPU / 800MB。影响面只有自用记忆服务的两个 bank，实验窗口约 1.5 小时，随后整体回滚。

## 一、现象：单个调用正常，三个问题一起冒头

接入后立刻出现三类问题：

1. **延迟崩坏**：抽取类操作从 10 秒级涨到 40–60 秒级，p90 到 145 秒；
2. **偶发输出截断**：`OutputTooLongError`，引擎靠二分重试自愈；
3. **后台任务超时**：心智模型刷新在 300 秒墙钟上被砍掉，任务标 failed：

```
Task exceeded the 300s wall-clock limit for 'refresh_mental_model'
(stage=llm.openai.mental_model_delta_ops.attempt=1/4.backoff) and was cancelled.
Raise HINDSIGHT_API_REFLECT_WALL_TIMEOUT if this is a legitimately long operation,
or set it to 0 to disable the limit.
```

触发方式是手动打一次刷新接口，约 300 秒后 op 状态变 `failed`，`retry_count=0`——**不自动重试，等于空跑一轮**；心智模型内容没被破坏，`last_refreshed_at` 不变，所以不看日志根本发现不了，只会觉得「最近模型好像没更新」。

## 二、先证明它确实快：裸基准没骗人

换之前先做了裸模型基准，通过网关发流式请求并在 usage 里读思考 token，记录首 token 时间（TTFT）与生成速度：

| 场景 | TTFT | 总耗时 | 输出 tok | 其中思考 tok |
|---|---|---|---|---|
| hy4-flash 默认（开思考）长文 | 1.41s | 11.96s | 1683 | 1200 |
| hy4-flash 默认（开思考）短问答 | 1.4s | 4.0s | 400（耗尽） | 400 |
| hy4-flash 关思考 长文 | 1.82s | 5.20s | 382 | 0 |
| deepseek-v4.1-flash 默认 长文 | 1.38s | 14.32s | 850 | 478 |

换算成吞吐：hy4 整体约 140 tok/s、纯生成约 113 tok/s；deepseek 约 59 tok/s、纯生成约 29 tok/s。**快 2–4 倍，TTFT 还持平**。假设成立，于是切。

## 三、关键约束：思考只有「全开」和「关」两档

切之前漏看了一个细节：这个模型的思考档位是二值的。

```
{"reasoning_effort": "none"}       → reasoning_tokens: 0  ✅
{"reasoning_effort": "no_think"}   → reasoning_tokens: 0  ✅
{"thinking": {"type": "disabled"}} → reasoning_tokens: 0  ✅
```

传 `low` / `medium` 直接报错，只有高思考（默认）和关闭两种。

这意味着**没法给「抽取类」操作单独降压**。而记忆引擎的官方口径恰恰相反：事实抽取、整合这类操作里的思考属于「纯延迟」，应当压到低档。原来那条上游能压到 low，hy4 只能全开或全关——这条约束是整个事故的引信。

## 四、真实调用：第一次就 38 秒

切换后第一条真实抽取：

```
slow llm call: scope=retain_extract_facts, model=openai/hy4-flash,
input_tokens=3929, output_tokens=420, total_tokens=4349,
thoughts_tokens=7000, time=37.911s, ratio out/in=0.11
```

一次抽取烧掉 7000 个思考 token。紧接着的整合：

```
slow llm call: scope=consolidation, model=openai/hy4-flash,
input_tokens=4610, output_tokens=333, total_tokens=4943,
thoughts_tokens=4683, time=27.901s, ratio out/in=0.07
```

这时才意识到不能只看单条，于是从引擎的调用台账按 `scope × 模型` 聚合，把切换前后的数据摆在一起：

| 模型 | scope | 次数 | p50 | p90 | 思考 tok 中位 | 错误 |
|---|---|---|---|---|---|---|
| deepseek | consolidation | 34 | 10.1s | 28.0s | 494 | 0 |
| deepseek | retain_extract_facts | 28 | 12.3s | 20.9s | 474 | 0 |
| hy4-flash | consolidation | 13 | 59.7s | 145.4s | 10,374 | 2 |
| hy4-flash | retain_extract_facts | 11 | 42.9s | 75.5s | 7,482 | 1 |

思考 token 相差 **15–20 倍**，墙钟慢 **3.5–6 倍**。「更快的模型会更快」这个朴素假设，到这里才被推翻。

## 五、根因：档位粒度 × 输出计费 × 输出预算

不是模型差，是**思考档位的粒度与流水线的工作负载不匹配，而且思考 token 按输出价计费**。三点叠在一起：

1. 只有 high / 关两档，无法给高频抽取降压；全开后单次思考稳定在 5k–10k token，对照模型压到 low 后约 500。
2. 思考 token 计入 `completion_tokens`，**按输出价计费**。便宜的输出单价乘上 1 万思考，比贵单价乘 500 更贵。
3. 思考还会占用输出预算：`max_tokens` 被思考吃掉后正文被截断 → `OutputTooLongError`；长任务直接撞墙钟。

单次整合的成本粗算（输入按 9000 tok、输出按 1000 tok，取当次网关谷时价）：

```
deepseek:   9000 × 0.15/M + (494 + 531) × 0.60/M   ≈ $0.0020
hy4-flash:  9000 × 0.07/M + (10374 + 766) × 0.281/M ≈ $0.0038   # 约 1.9 倍
```

**便宜的输出单价是假象，思考量才是账本的主项。**

## 六、回滚：恢复按操作分档

修法不是调大超时，而是回滚到原上游，并恢复每个操作独立的思考档位（引擎本来就支持按操作单独给模型、端点、思考强度，这次先求稳）：

```yaml
# docker-compose.yml（记忆服务）
HINDSIGHT_API_LLM_MODEL: deepseek-v4.1-flash        # 从 hy4-flash 改回
HINDSIGHT_API_LLM_TIMEOUT: "120"                    # hy4 期间临时放宽到 240，复原
HINDSIGHT_API_RETAIN_LLM_REASONING_EFFORT: "low"
HINDSIGHT_API_CONSOLIDATION_LLM_REASONING_EFFORT: "low"
HINDSIGHT_API_REFLECT_LLM_REASONING_EFFORT: "low"
HINDSIGHT_API_MENTAL_MODEL_REFRESH_LLM_REASONING_EFFORT: "high"
```

改之前备份 compose 文件，`docker compose up -d` 重建，再进容器确认变量真的生效：

```bash
docker exec <容器名> env | grep -E 'LLM_MODEL|REASONING_EFFORT'
```

没核这一步就等于没改——环境变量写错一个名字，容器起来照样跑旧配置。

另外有一条没实施的混合思路，供以后参考：引擎有按操作覆盖模型的变量（`HINDSIGHT_API_{RETAIN,CONSOLIDATION,REFLECT,MENTAL_MODEL_REFRESH}_LLM_MODEL` 以及对应的 `_LLM_BASE_URL`、`_LLM_REASONING_EFFORT`）。高频抽取类用小模型 + 关思考（便宜、快），低频高质量任务（心智模型刷新）用大模型 + 高思考——前提是候选模型得允许把「关思考」作为合法档位。

## 七、验证：一次真实链路跑通

回滚后立刻跑真实链路，不再只信裸基准：

| 调用 | 输入/输出/思考 tok | 耗时 |
|---|---|---|
| retain（写入一条探针记忆） | 3627 / 499 / 158 | 7.3s |
| consolidation | 4721 / 353 / 173 | 5.4s |
| consolidation | 8088 / 1117 / 995 | 15.6s |
| 心智模型刷新（手动触发） | delta_ops 13784 / 788 / 2924 | 整轮 125s 完成 |

刷新结果 `outcome=content_written`，正文 22,603 字符，`delta_ops_applied=4`，不再撞 300 秒墙钟，全部调用零错误。

hy4 期间留下的两类错误也记一笔：retain 与 consolidation 各有 1 次 `OutputTooLongError`（二分重试后恢复），心智模型刷新 1 次墙钟超时（无自动重试，等于空跑一轮）。

## 八、几个坑

- **「更快的模型」必须按流水线的实际 token 结构来比**：裸跑 tok/s 高 2–4 倍，但在「长输入 + 大量思考」的作业形态下，墙钟反而慢 3.5–6 倍。
- **思考 token 按输出计费**：不能看输入单价判断便宜，要看「思考量 × 输出单价」。
- **档位粒度是硬约束**：只有全开/关两档的模型等于没有低思考档，抽取型流水线会被直接顶到最贵的配置。
- **墙钟超时是沉默杀手**：后台任务超时只把 op 标 failed、不重试，心智模型内容停在旧版本，往往几天后才发现。
- **思考截断的报错形似「输入太长」，实为「输出预算被思考吃掉」**：

  ```
  LLM batch call failed ... with a non-retryable OutputTooLongError;
  not re-sending the identical payload: LLM output exceeded token limits
  ```

  引擎会二分重试，最终能出结果，代价是延迟和重复计费。
- **可观测性要求**：这类问题看单次调用日志看不出来，必须按 `scope × model` 聚合 p50/p90 与思考 token 中位数。台账里真正有用的是 `scope`、`model`、`input_tokens`、`output_tokens`、`thoughts_tokens`、`duration_ms`、`error` 这几列。
- **回滚成本必须低**：改前备份 compose、改后用 `env` 校验，三分钟能退回来。

## 九、可迁移的结论

1. **换上游前先量化「作业形态」，而不是「模型性能」**：统计一次真实作业的输入 token、输出 token、思考 token、调用次数分布，再套单价和延迟模型算总账。裸基准只能说明上限。
2. **思考档位是选型的一等公民**：流水线里只要存在「思考是纯延迟」的环节，就得先确认候选模型支持低档或关闭；二值档位的模型只适合交互式短任务。
3. **给后台 LLM 任务留一个「墙钟预算使用率」指标**：回滚后同一次刷新整轮用掉 125s / 300s，已经四成；数据一长就会继续逼近上限。这个指标比「任务成功/失败」更早报警。

谁适合用这种高频小模型？**短交互、单轮问答、不需要长时间自循环的场景**——它确实快、确实便宜。谁该留在原来的模型上？**有后台任务、有抽取/整合这类「思考属于纯延迟」环节的流水线**。这次省下的几分钱，全赔在超时和重跑上了。
