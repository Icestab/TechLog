---
title: "快照不是备份：周备份包暴涨 100M 的归因与备份体系重构（698M→443M）"
date: 2026-12-13T15:00:00+08:00
draft: false
description: "周备份包一周涨 108M，顺藤摸瓜查到追踪表和双份存储；借这次机会把「快照」与「备份」拆开，重构成白名单打包，698M 降到 443M。"
tags: ["备份", "rsync", "tar", "sqlite", "docker", "运维", "踩坑"]
categories: ["踩坑记录"]
---

每周日凌晨 cron 打一次 compose 备份包，上周上传对象存储时 590M，这周就 698M——**一周 +108M**，照这个速度一个月翻倍。

环境：家用 NAS（Debian 系，x86_64），Docker Compose 跑了 11 个服务（PostgreSQL 16、Hindsight 1.3.2-slim、Hermes Agent v1.0.0、Vaultwarden、Vikunja、Home Assistant 2026.12.2、Caddy 等），备份产物每周上传腾讯云 COS。影响面只有备份链路，服务本身无感，但包一直在长，存储成本和异地恢复包的管理都会跟着变难。

日志类文件当时特意商量过要留（不大、压缩率高），所以第一反应不是日志。

## 一、先看包里到底是什么

```bash
tar -tzvf compose.tar.gz | awk '{print $3, $6}' > tarlist.txt
awk '{split($2,a,"/"); s[a[2]]+=$1} END {for (k in s) print s[k], k}' tarlist.txt | sort -rn | head
```

按顶层目录一汇总，问题立刻露头：

```
hindsight   533.2M
postgres    502.5M
hermes      496.5M
hacs        145.9M
```

两个结构性浪费：**postgres 的原始数据目录（449M）和 `pg_dumpall.sql`（53M）各存一份**；**hindsight 的原始库（430M）和 `hindsight-backup.zip`（100M）也是同一份数据存两遍**。

## 二、增量归因：拿 rsync 日志当上周清单

本地没有上周的包（COS 同名覆盖），但备份脚本的 `rsync -v` 日志里记了每个文件的传输大小。而每周日那次运行会全量重传一遍（快照目录被轮转走、重新建镜像），**那个周日的日志本身就是一份完整的「文件名 + 大小」清单**。

把两个周日的日志解析后做差，就得到周环比的净增：

```python
# 文件名行 + 进度行，进度行取 "(xfr#" 之前最后一个 "N 100%" 的 N 当大小
# 两个周日的结果按路径对齐，只留净增为正的，降序取 TOP
```

结果（净增排行）：hermes 的 `state.db` +35M、hindsight 大表 +42M、`hindsight-backup.zip` +17M、pg_wal 滚动 5×16M、可再生缓存 `index-cache` +15M、`py-spy` 二进制 +8M。

**和日志无关**。主因是两个数据库自然增长，而且每个都在包里存了两份。

## 三、解剖 hindsight-backup.zip：大头在追踪表

```bash
unzip -l hs-backup.zip | sort -k1 -rn | head
```

```
  251343217  llm_requests.bin      ← 251M，占 zip 三分之二
   34352135  memory_units.bin      ← 真正的记忆本体
   11905043  mental_model_history.bin
```

`llm_requests` 记录的是**每一次 LLM 调用**（请求消息、回复、token 统计）的追踪表。查配置：

```bash
docker exec hindsight sh -c 'env | grep -Ei "trace|retention|audit"'
# HINDSIGHT_API_LLM_TRACE_MAX_CHARS=4000
# HINDSIGHT_API_LLM_TRACE_RETENTION_DAYS=30     # 官方默认只有 1 天
```

解析 COPY 格式的 `llm_requests.bin`（12,514 行、均 20KB/行）：**input 列 205M，占 82%**。`MAX_CHARS=4000` 是「每条消息」的截断，一次请求带几十条消息照样 16KB 往上。按 scope 统计，`decision_page_impact` 一项就占 107M（43%）。

第一反应是「那个门控不是关了吗」，于是翻行级时间戳：

```
decision_page_impact 最后一次调用：12-06 04:02（之后断流）
env: HINDSIGHT_API_MENTAL_MODEL_DELTA_USE_DECISION_MODEL=false   ✅ 确实关了
```

**107M 是关之前攒下的历史存量**，30 天保留没到期，要到 1 月 5 日前后才自动滚掉。但 `decision_consolidation_triage` 等其它决策流程还在跑（12-09 单日 1933 次调用）——关掉的只是门控那一个开关，不能拿它推全局。

## 四、两个 core dump

排查中还翻出一个 170M 的怪文件，躺在字体目录下面：

```bash
head -c 16 core | od -c
0000000 177   E   L   F ...        # ELF，type=ET_CORE
```

从 core 的进程信息段里读出：进程是 python3，命令行是虚拟环境里跑一个 docx 预览临时脚本，终止信号 6（SIGABRT）——是脚本崩溃留下的转储。更早还有一个 Home Assistant 崩出来的 **479M** core 躺在它的配置目录里；`back_exclude.txt` 里早就有一条排除规则，就是当年为它加的。

两个 core 删掉后要加排除规则，结果踩了 rsync 的两个坑（见第八节）。

## 五、重构动因：rsync 那一步其实只是快照

做着做着想通一件事：

- **rsync 那步是快照**（本盘镜像，求全，能随时回滚）；
- **tar 打包上传 COS 的才是备份**（求可恢复且合理，只留恢复必需的东西）。

那排除规则就不该做在快照上——快照有洞就不叫快照。正确做法是**打包时按白名单取**：有热备产物的服务只打 dump + 配置，没有热备的整目录打。

顺手还发现旧脚本一个时序 bug：tar 排在当天 rsync **之前**，包里装的永远是**前一天 02:30 的状态**，连本次运行开头刚生成的新鲜 dump 都进不了包。

## 六、hermes 也有热备

```bash
hermes backup --help
# usage: hermes backup [-h] [-o OUTPUT] [-q] [-l LABEL] [-k N] [--routines-paused]
```

实测全量包 253MB / 3170 条目，47.7 秒。机制是对的：所有 `*.db` 走 SQLite 的 `backup()` 接口热拷贝（网关在跑也一致），**不打包 `-wal` / `-shm` 侧文件**（避免拼出撕裂库），自带跨进程锁。覆盖 state.db、技能、会话、记忆、密钥、配置、博客仓库，自动排除虚拟环境和工具目录。

## 七、新结构：快照照全，备份挑着打

```
每天：热备(pg_dumpall / sqlite backup API / hindsight-admin) → rsync 全量镜像（零排除）
周日：再加 hermes backup 热备 → rsync → tar 白名单打包 → sha256 → 快照轮转 → 重建镜像
```

关键点：**热备和镜像同步都排在打包之前**，包里是「本次运行时刻」的状态，不再滞后一天。

打包规则外置成一个文本文件，四类指令：

```text
full <服务>              整目录打包（无热备产物，或小而重要、值得全留）
dump <服务>              只打服务根目录下的文件（热备产物 + compose 配置）
file <服务> <相对路径>    点名文件
find <服务> <相对目录>    点名目录

full vaultwarden      # 小而重要，原始数据 + 热备副本都留
dump postgres
file postgres data/postgresql.conf       # ⚠️ pg_dumpall 不含集群配置
file postgres data/postgresql.auto.conf
file postgres data/pg_hba.conf
dump hindsight
find hindsight patches                   # ⚠️ 挂进容器改行为的自定义补丁
dump hermes
file hermes data/backups/hermes-backup.zip
```

白名单式：用 `find -type f` 生成成员清单，**白名单外的不进包，`full` / `find` 目录下的新文件自动纳入**——向「多备」的方向失败。清单里不存在的路径自动跳过，首次运行时热备 zip 还没生成也不会翻车。

core 排除规则要写对：

```text
+ core/    # 放行名叫 core 的目录（博客主题里的 css/core/、undici 的 lib/core/）
- core     # 排除名叫 core 的文件（崩溃转储）
```

裸写 `core` 会把合法的 `core/` 目录一起排掉；这种 `+/-` 规则在 `rsync --exclude-from` 里生效（实测 rsync 3.5.0）。tar 侧的对应做法是在 `find` 里加 `! -name core`，只排文件名、不动目录。

## 八、验证

| | 旧包 | 新包 |
|---|---|---|
| 压缩包 | 698M | **443M**（-37%） |
| 条目数 | 12,217 | 516 |
| postgres 原始数据 + dump 双份 | 有 | 只剩 dump + 5 个集群配置文件 |
| hindsight 原始库 + zip 双份 | 有 | 只剩 zip + 补丁 |

- `sha256sum -c` 通过；包内两个热备 zip 逐一用 `zipfile.testzip()` 校验 CRC，全部通过；
- 必备产物逐项抽查：pg_dumpall、`postgresql.conf` / `pg_hba.conf` / `PG_VERSION`、hindsight-backup.zip、3 个补丁脚本、Vaultwarden 的 config.json 与附件目录、HA 的 `.storage` 与 secrets 都在；
- 不该有的全部为 0：core、postgres 的 `data/base`、pg_wal、hindsight 的 `data/`、虚拟环境目录。

后续预期：1 月 5 日前后 `llm_requests` 的 30 天窗口滚过门控关闭点，zip 会自动从 100M 缩到 45M 左右，包大概还能再降到 350M。

## 九、坑与注意点

1. **`rsync --delete` 不会删「已被 exclude 匹配」的接收端文件**。给文件加了排除之后，接收端已存在的副本会永远留着，下周照样进包——要么手动清一次，要么加 `--delete-excluded`。
2. **exclude 裸模式 `core` 会误伤同名目录**。rsync 模式没有「仅文件」修饰符，得用 `+ core/` / `- core` 这对规则。
3. **`pg_dumpall` 不含 `postgresql.conf` / `pg_hba.conf` / `pg_ident.conf` / `postgresql.auto.conf`**。「只打 dump」必须显式点名这几个文件，否则恢复出来的集群是默认配置。
4. **服务的自定义补丁要单独点名**：Hindsight 用 bind mount 把 `patches/memory_engine.py` 一类的文件挂进容器改行为，只留数据库 dump 等于永久丢补丁。
5. **白名单里的路径是相对路径**，脚本里必须先 `cd` 到目标目录——cron 环境下的 cwd 不是你以为的那个。
6. **`mv` 到同名目录会把源目录挪进去**（`mv compose compose_20261213` 撞上已存在的目录，结果变成 `compose_20261213/compose`）。一天一跑的轮转多年无事，手动补跑才会撞；把嵌套残留删掉即可，不必为此改命名逻辑。
7. **日志可以当清单用**：`rsync -v` 的输出（文件名 + 传输大小）在「全量重传」那次运行里就是完整文件清单，适合做周环比归因——前提是知道哪一天是全量重传。
8. **`llm_requests` 的 `MAX_CHARS` 是按消息截断**，多消息 prompt 照样很大；看追踪表膨胀要按行均大小和 scope 分布看，不能只看单条上限。

## 十、可迁移的结论

1. **快照和备份是两种语义**：快照求全（零排除、可回滚），备份求可恢复且合理（dump + 配置，或整目录）。把排除规则做在快照上，两边都不合格。
2. **备份包本身要定期审计**：解开看、按表/文件归因，膨胀大头往往不是你以为的那类数据。「压缩后会更小」的直觉对已经预压缩的格式（zip、tar）完全不成立，它们在 tar.gz 里就是 1:1。
3. **打包用白名单，并向「多备」方向失败**：新文件自动进包，比静默丢数据安全得多；配套的规则文件比硬编码进脚本更值得维护。

省下来的不是压缩算法的功劳，是「想清楚哪份数据该进备份、哪份只需要留在快照里」。这套分法以后每加一个服务都照着套：先问它有没有热备产物，再决定 full 还是 dump。
