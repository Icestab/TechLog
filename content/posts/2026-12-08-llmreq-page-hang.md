---
title: "一个 124.6MB 的 JSON 响应：翻页卡顿差点被误诊为「缺索引」"
date: 2026-12-08T09:00:00+08:00
draft: false
description: "Hindsight 控制台「LLM 调用量」页翻页卡顿、选个筛选条件甚至把整个服务拖到无响应——SQL 明明是毫秒级。记录一次「查询慢」实为「搬运慢」的排查，和 SQL 层截断正文的修法。"
tags: ["hindsight", "postgresql", "性能优化", "排障", "jsonb"]
categories: ["踩坑记录"]
---

自建 Hindsight 用久了，网页控制台的「LLM 调用量」页面开始不跟手：点下一页明显卡顿；再选上「刷新心智模型」这个筛选条件，直接卡到整个服务无响应，健康检查都挂起，要等几十秒才缓过来。

我的第一反应很常规：那张记账表是不是缺索引了？——这篇就是这个直觉被光速打脸的记录。

## 一、先看表：确实肥，但索引都在

```
== tables by size ==
llm_requests   total 127 MB | table_only 9720 kB | n_live_tup 9284

== llm_requests indexes ==
CREATE UNIQUE INDEX llm_requests_pkey ON public.llm_requests USING btree (id)
CREATE INDEX idx_llm_requests_bank_started ON public.llm_requests USING btree (bank_id, started_at DESC)
CREATE INDEX idx_llm_requests_status_started ON public.llm_requests USING btree (status, started_at DESC)
CREATE INDEX idx_llm_requests_started ON public.llm_requests USING btree (started_at DESC)
CREATE INDEX idx_llm_requests_trace ON public.llm_requests USING btree (bank_id, trace_id, started_at)
```

表本体只有 9.7MB，总大小 127MB——大头是 TOAST：`input`/`output` 两个 jsonb 列存着完整的 prompt 与响应原文，单行 19～30KB。

然后是决定性的一击：

```
EXPLAIN (ANALYZE, BUFFERS) SELECT id, ..., input, output, ... FROM llm_requests
WHERE bank_id='pi' ORDER BY started_at DESC LIMIT 50 OFFSET 100;

Limit (cost=189.50..284.11 rows=50 width=1322) (actual time=0.375..0.440 ...)
```

0.44 毫秒。索引都在、查询走得好好的，**「缺索引」假设当场出局**。

## 二、真凶：列表接口把大 jsonb 全量吐给前端

翻服务端代码，列表查询共用的列清单长这样：

```python
_LLM_REQUEST_COLUMNS = (
    "id, bank_id, operation, scope, trace_id, span_id, parent_span_id, "
    "provider, model, status, started_at, ended_at, duration_ms, "
    "input_tokens, output_tokens, cached_tokens, thoughts_tokens, total_tokens, "
    "input, output, error, llm_info, metadata"     # ← input/output 全文
)
```

每条调用的完整 prompt 与响应原文都被 SELECT 出来、发给浏览器。更糟的是分组模式（`group=true`）：先取一页运行的 key，然后把**整组调用一次拉完**——SQL 里连 LIMIT 都没有，单个运行最多 474 条调用一起扇出。

再看数据分布，「刷新心智模型」恰好是最肥的那类：

```
hermes | refresh_mental_model | 3873 | 62 MB
hermes | consolidation        | 3087 | 16 MB
hermes | retain               |  917 | 5444 kB
hermes | recall               |  714 | 9297 kB
pi     | consolidation        |  326 | 817 kB

-- 最大的单个运行：474 次调用、10 MB
```

（这类调用特别肥有历史原因：早前一批单条输入最大 28KB 的判断调用共 3197 行、占了 56MB。）

## 三、复现：一条命令打出 124.6MB

```
$ curl -o resp.json -w 'HTTP %{http_code} | %{size_download} bytes | %{time_total}s' \
    -H "Authorization: ***" \
    "http://127.0.0.1:8888/v1/default/banks/hermes/llm-requests?group=true&limit=50&offset=0&operation=refresh_mental_model"
HTTP 200 | 124599496 bytes | 9.340435s
```

对照组更能说明问题——同样的数据、不同的取法：

| 请求 | 响应体 | 耗时 |
|---|---|---|
| 分组 + 筛选「刷新心智模型」 | 124.6 MB | 9.34 s |
| 分组第 1 页（无筛选） | 6.8 MB | 1.73 s |
| 平铺 limit=50 第 1 页 | 946 KB | 0.05 s |
| 平铺 limit=50 第 1000 页 | 2.6 MB | 0.10 s |

## 四、根因：不是查询慢，是返回体太大

慢的是把 30KB×N 行搬出数据库、搬给浏览器的整条管道。而服务是 asyncio 单事件循环架构：Postgres detoast → JSON 解析 → 模型组装 → HTTP 序列化，这 9.3 秒里的大头**全堵在事件循环上**，期间健康检查和一切其他请求都排不上队——用户看到的「服务中断」就是这么来的。浏览器那边还要 `JSON.parse` 125MB，直接冻死。

顺带记一条故障模式的区分：在这类单循环服务里，「数据库慢」表现为请求排队但进程还活着；「序列化慢」表现为整个进程假死。两者的排查方向完全不同。

## 五、修复：SQL 层截断 + 存储瘦身

**改动一：列表查询在 SQL 层把正文截成预览**（本地补丁，只动列清单这一处，bind mount 进容器，原文件已备份）：

```python
-        "input, output, error, llm_info, metadata"
+        "CASE WHEN input IS NULL OR length(input::text) <= 2000 THEN input "
+        "ELSE jsonb_build_object('_truncated', true, 'preview', left(input::text, 2000)) END AS input, "
+        "CASE WHEN output IS NULL OR length(output::text) <= 2000 THEN output "
+        "ELSE jsonb_build_object('_truncated', true, 'preview', left(output::text, 2000)) END AS output, "
+        "error, llm_info, metadata"
```

要点：截断放在 **SQL 层**而不是应用侧拿到全量再切——125MB 的网络传输和 JSON 解析一起省掉；短行走 CASE 原样分支，返回值与改动前逐字节一致；完整原文仍留在库里，要查走 SQL。

**改动二：存储瘦身，纯环境变量、不用补丁**：

```yaml
HINDSIGHT_API_LLM_TRACE_MAX_CHARS: "4000"   # 默认 50000
```

今后写入的记账行 prompt 原文最多存 4000 字符，单行 30KB 降到约 4KB。

## 六、验证

| 请求 | 修复前 | 修复后 |
|---|---|---|
| 分组 + 筛选「刷新心智模型」（卡死元凶） | 124.6 MB / 9.34 s | 13.5 MB / 3.61 s |
| 分组第 1 页（无筛选） | 6.8 MB / 1.73 s | 2.3 MB / 0.27 s |
| 平铺第 1000 页 | 2.6 MB | 174 KB |

关键不只是体积：剩余的 3.6 秒是 Postgres 在自己进程里做 detoast（不经过事件循环），应用侧的解析与序列化负担基本消失，服务不再被拖死。我也独立复核了接口的现状：长行的 `input` 现在返回 `{_truncated: true, preview: …}` 预览结构、短行原样返回，与设计一致。边界情况（NULL、短行、图表接口、记账写入、保留期清理、导出）逐点核过不受影响。

## 七、坑与取舍

- **别被「表很大」带偏**：127MB 的表、9284 行，两头都不极端，恰好落在「SQL 毫秒级、管道 GB 级」的区间。EXPLAIN 是第一个该跑的命令，也是最快推翻直觉的。
- **分组扇出没有上限是第二个元凶**：就算截断了正文，一个 474 调用的运行仍是「整组一次拉完」。这次靠截断把最坏页压到 13.5MB 可接受；如果以后更肥，得给分组模式加每组调用数上限。
- **bind mount 补丁的升级风险**：被改的是核心引擎文件、版本间改动频繁，升级镜像前必须先查上游是否已修（或先摘掉挂载——摘掉等于回到卡死 bug）。
- **回滚**：删掉补丁挂载那行并重建容器；环境变量那行删掉即可。

可迁移的结论就两条：翻页卡顿先量**响应体大小**再怀疑索引——`curl -w '%{size_download} %{time_total}'` 一条命令就能把「查询慢」和「搬运慢」分开；列表接口不要 SELECT 大 jsonb 正文列，正文留给详情接口，列表只给摘要或预览。谁适合这个修法？自托管、能接受「查看器只显示前 2000 字符」的个人部署；需要在界面里逐字读完整 prompt 的团队，应该去给分组查询加条数上限和详情接口，而不是砍正文。
