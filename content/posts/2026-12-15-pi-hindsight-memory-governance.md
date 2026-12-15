---
title: "给系统运维 Agent 的记忆库做减法：从 1844 条记忆到 740 条"
date: 2026-12-15T15:00:00+08:00
draft: false
description: "运维 Agent 的 Hindsight 记忆库两个月涨到 1844 条，流水账、重复和过期快照越积越多。转折点是把目录内的运维知识落成 AGENTS.md 和 RUNBOOK.md，记忆库只留文件里没有的：事件、决策理由和偏好禁令。"
tags: ["Hindsight", "记忆库治理", "运维手册", "RUNBOOK", "agent"]
categories: ["技术日志"]
---

pi 是这台 NAS 上的系统运维 Agent，和个人助理 Hermes 共用同一套 Hindsight 服务，但各用各的库（bank=pi / bank=hermes）。跑了两个多月，问题浮上来：库里的在用记忆涨到 **1,844 条**（10-09 刚部署时只有 54 条），还在每天几十条地涨。

翻一遍内容，大半是流水账——一次性验证记录、实测数字、待办清单，同一件事在 world / experience / observation 三层各存一份。同一天给 pi 库做纠偏时发现：**失效记录是 0 条**。Hermes 那边有 55 条失效记录（她有自己的周期审计），pi 库从没做过纠偏。

而真正的运维知识——配置、端口、渠道、踩坑——散在记忆里靠语义检索捞，目录里只有零星注释，没有成体系的文档。

这次治理的结果：**在用记忆 740 条**（world 264 / experience 49 / observation 427），累计失效 457 条（全部带原因、可恢复）。

## 一、先看库里到底有什么

```sql
-- 容器内 python3 + psycopg2 直连内嵌 pg，连接参数从 instance.json 读，不打印密码
select fact_type, count(*) from memory_units where bank_id='pi' group by 1;
-- observation 1156 / world 602 / experience 153，合计 1911（含已失效）
```

按天看，12-07 那一周新增 749 条。自动整合（consolidation）其实一直在跑：异步操作表里 pi 库的整合完成 92 次，最近一次就在当天 05:11 UTC。**「有自动整理」不等于「没有偏差」**——整理只做合并归纳，不会把过期的事实逐条对照现网判死。

和 Hermes 库一对比，差距更明显：

- Hermes 库 6,545 条，`observation_history` 2,351 条——说明 observation 经常被改写、合并；
- pi 库的 `observation_history` 只有 **18 条**——observation 写一次就不动，纯堆积。

还顺手挖出一个数据 bug：pi 库里有 **264 条在用 + 2 条已失效**的记录，tags 本该是标签数组，却被存成了单个字符串 `["newapi", "pi", ...]`。按标签过滤的召回会静默漏掉它们，不会报错。备份后解析 JSON 数组、去重、写回 `text[]`，266 行修完，残留 0。

## 二、第一次纠偏：34 条过期事实

思路是：筛出「当前状态类」的断言，逐条对照真实配置、数据库和接口，被推翻的做软失效。

```
PATCH /v1/default/banks/pi/memories/{id}
{"state": "invalidated", "reason": "memory-audit-20261215 ..."}
```

一轮下来软失效 34 条原始事实（world 30 + experience 4），比如：

- 「API 没有鉴权」的旧状态 4 条（实测已强制 Tenant API Key）；
- 「关闭重排 / Hermes 关闭自动整合」5 条（后来都恢复了）；
- 「决策模型走百炼 decision-model-preview」（10 条，12-08 已切直连 `hs-decide-1-flash`）；
- 「12-13 切到 hy4-flash」（5 条，同日已回滚回 deepseek-v4.1-flash）；
- 其余是临时超时值、旧版本号、节流时间之类的陈年快照。

系统随后自动重算了派生的 observation，在用数 1,911 → 1,821。**只对原始事实（world / experience）做失效，observation 是派生的，源事实一失效它会自己重算、清理**，不用手动动它。

## 三、转折：运维知识该落文件，不是落记忆库

当天在 newapi 目录开了一个会话，让 pi 从历史会话整理一份 `AGENTS.md`，结果它顺手还写了一份 `RUNBOOK.md`：部署架构、操作通道、带「截至」日期的现状快照、常见任务、踩坑表、历史会话位置、待办。

这个结构明显比记忆库好用：

- 每次会话按工作目录自动加载 `AGENTS.md`（当前目录 + 父目录），不用检索；
- 跟着目录版本化，改一处生效；
- 没有「派生 observation 复述」的冗余；
- 现状快照带日期、写明「以实际读回为准」，天然防过期；
- 踩坑表按「现象 → 原因 / 处理」组织，比按时间堆的记忆条目好查。

于是决定把 `compose` 根目录下所有受管服务目录（hermes 除外）补齐 `AGENTS.md` + `RUNBOOK.md`：hindsight、vikunja、postgres、caddy、vaultwarden、hacs、ddns-go、dufs、portainer（newapi 上一轮已沉淀），外加宿主机用户主目录一份统一手册，覆盖备份脚本、定时任务、防火墙、zram、SMART、PAC 等。

素材来源：各目录的 compose、配置、备份注释，加上 pi 自己按工作目录保存的历史会话（hindsight 目录 36 个会话 23MB、newapi 13 个、主目录 34 个）以及历史记忆里的相关事实。

## 四、两轮精炼

手册齐了，再回头清记忆库，分两轮：

1. **清流水账**（127 条原始事实）：过期待办、一次性验证/备份/升级流水、12-13 的逐次测试数字、10 月成本分析的过程数字、重复的旧规范……在用数 1,844 → 1,513。
2. **清被手册覆盖的目录内事实**：用关键词对 1,532 条在用记忆做盘点，产出候选清单 TSV；按「含用户决定 / 不要提议 / 事故 / 教训」等标记保留 60 条，其余候选里只对 world / experience 做软失效，命中 **296 条**（newapi 263、hindsight 361、vikunja 29、postgres 22、hacs 24、caddy 14、portainer 4、vaultwarden 2……按首匹配主题归并）；派生 observation 被系统重算/清理约 480 条。

最终**在用 1,532 → 740**，累计失效 457 条。每一条都有失效原因，需要时把 `state` 改回 `valid` 就能恢复。

## 五、写入新规矩

光清理不管用，写入端不收口还会再堆起来。给 pi 库的 `retain_mission` 和 `observations_mission` 收紧成：

```text
Extract ONLY durable, cross-cutting facts that have no file home:
decision rationales, incident/event timelines, user preferences/rules,
cross-project conventions. NEVER record directory-specific procedures,
configuration/channel/pricing snapshots, API usage, raw command output,
measurements, verification/backup/upgrade logs, todos/plans, or greetings.
Prefer nothing over a low-value fact.
```

同时写进全局 `AGENTS.md` 的「写入前四问」：

1. 属于某个目录的操作知识或现状？写进该目录的 `AGENTS.md` / `RUNBOOK.md`；
2. 已经写在手册、配置里的？不写；
3. 半年后还有用吗？一次性过程、临时数字、已解决的待办、验证/备份/升级流水都不写，待办进任务系统；
4. 只有跨目录、无文件可落的（决策理由、事故时间线、用户偏好与禁令、跨项目约定）才写——一条一事、结论加最小参数、带日期。

## 六、踩过的坑

- **observation 不能单独失效**：接口只允许改 world / experience 原始事实；observation 是派生的，源事实失效后自动重算。直接改库删 observation 风险大，没有归档、可能被重新生成、还会破坏引用。
- **软失效不等于删除**：`state` 改成 `invalidated` 后进归档表，可以恢复；不确定的一律软失效，别硬删。
- **不要拿 Hermes 的标准要求 pi**：Hermes 有 mission、observation、两个心智模型加周期审计；pi 是系统维护角色，不需要个人画像和心智模型。
- **配置优先级是 环境变量 → tenant → 库**：Hermes 库曾经有库级覆盖把环境变量盖住，调完参数以为生效其实没有，排查要先看三层。
- **`cat docker-compose.yml` 会把凭据哈希带进会话**：当天读 dufs 的 compose 时就中招了，随后安排轮换评估。读含凭据的文件先打码。
- 其他写进各目录手册的老坑：补丁 bind mount 盖住上游文件、升级后要重新 diff；LLM trace 列表一次吐 124MB 堵死事件循环；`pg_dumpall` 不含集群配置；`rsync --delete` 不删被排除的文件。

## 七、结论

**记忆库不是知识库。** 把运维知识往记忆里塞，结果是越用越臃肿、越用越不可信。

- 目录内的操作知识、配置现状、踩坑表 → 落 `AGENTS.md` / `RUNBOOK.md`：自动注入、随目录版本化、带日期、按现象组织；
- 记忆库只留**文件里没有的**：事件时间线、决策理由、用户偏好与禁令、跨项目约定；
- 治理手段要可逆：写入前四问 + 收紧的 mission 管源头，软失效和自动重算管存量，做不做纠偏由人说了算，不做周期性扫描；
- Agent 分角色配策略：个人助理适合细粒度长期记忆，系统维护 Agent 要「宁少勿滥」。

适合抄这套的：长期跑在一台机器上、知识大多跟着目录走、又开了记忆库的运维类 Agent。如果你的 Agent 本来就是陪聊或助理角色、记忆以偏好和历史事件为主，它的库未必需要这么动——先分清哪些知识该有「文件的家」。
