---
title: "决策模型搬家记：半价、送 $5、没有 16 题限制，还顺手删了一个补丁"
date: 2026-12-08T09:30:00+08:00
draft: false
description: "把 Hindsight 的决策模型从百炼 decision-model-preview 切到官方 Hindsight Inference（hs-decide-1-flash）：价格约一半、没有 16 题限制，拆批补丁顺手退役，赶在免费期结束前完成切换。"
tags: ["hindsight", "decision-model", "LLM", "成本优化", "自托管"]
categories: ["技术日志"]
---

自建 Hindsight 的记忆加工里有一类「判断题」：整合时判重、反思时编排检索，都交给一个只做选择题的小决策模型（TypeSafe System One 协议，输出结构化答案，不写字）。此前它跑在百炼的 decision-model-preview 上——限时免费，但带着两个定时炸弹：

1. **免费期快到了**：官方公告这个 preview 模型将于 2026-12-14 正式下线、届时推理无法返回，正式版收 ¥0.30/百万输入 token；
2. **单请求 16 题上限**（百炼接口特有限制）：判重的题数是 `2 + 2×候选数`，候选 10 个时 22 题全撞 400 报错、降级走大模型兜底，之前被迫打了本地补丁把候选数从 10 砍到 7 来凑这 16 题的线。

赶在到期前搬家，目标是 Hindsight 官方的推理服务。

## 一、先说一段弯路

最初的调研方向是 TypeSafe 官方的 Jev（$0.042/百万、无题数限制），一度按「注册送 $5」规划——查证后发现那条免费额度 2026 年 9 月下旬就对新账户停发了，二手教程全是旧闻，而且它在国内访问直接 403 地区锁。

教训很朴素：**「注册送 XX」这类信息必须抓一手来源和时效**。顺手记个反例：这次 Hindsight Inference 的 $5 也不是「注册就送」那么稳——额度挂在账户上，删组织会连余额一起没。预算规划别把免费额度当收入。

## 二、为什么是官方 Inference API

真正对的选项是 Hindsight 自家的 Hindsight Inference——决策模型本来就是 Hindsight 检索背后那个模型（开源权重，针对记忆场景调校），官方不可能不适配自己的服务。三个关键事实：

- 端点 `POST /v1/systemone`，**兼容 TypeSafe System One 协议**——现有接入只需换地址和 key；
- `hs-decide-1-flash`：**$0.02/百万输入**、输出免费（约为百炼正式版的一半）；
- **无题数限制**：文档只给了 2MB 请求体上限，官方口径单次可排几百条记忆、上下文 131k。

另外计费干净：错误请求不计费，余额不足返回 402 但不截断服务。

## 三、先测再切

有过 Jev 地区锁的前科，动手前先量连通性：

```
$ curl -o /dev/null -w 'HTTP %{http_code} | connect %{time_connect}s | total %{time_total}s' \
    --max-time 15 https://inference.hindsight.ai/v1/models
HTTP 401 | connect 0.265812s | total 0.741935s
```

401 = 可达、只差 key，无地区锁。再实测「无 16 题限制」——单请求塞 20 道选择题：

```
POST /v1/systemone  （state + 20 个 choice 题）
HTTP 200 | answered questions: 20 | usage: {'input_tokens': 1031, 'output_tokens': 0}
```

20 题一次过，成本约 $0.00002。限制确实只是百炼接口自己的。

## 四、切换

compose 改动只有一组三行、两个决策槽各来一遍（改动前整份备份）：

```diff
  HINDSIGHT_API_CONSOLIDATION_DECISION_MODEL_PROVIDER: typesafe
- HINDSIGHT_API_CONSOLIDATION_DECISION_MODEL_BASE_URL: https://<自建网关域名>
- HINDSIGHT_API_CONSOLIDATION_DECISION_MODEL_MODEL: decision-model-preview
+ HINDSIGHT_API_CONSOLIDATION_DECISION_MODEL_BASE_URL: https://inference.hindsight.ai
+ HINDSIGHT_API_CONSOLIDATION_DECISION_MODEL_MODEL: hs-decide-1-flash
  # REFLECT_DECISION_MODEL 一组同样改这几行
```

key 由用户自己写进 `.env` 引用，不进对话——本项目有过凭据进会话日志被盗刷的前科。为什么不走自建网关统一记账：网关的任务插件是照百炼写的，透传 Hindsight Inference 未验证、是新故障面；直连是官方明说支持的姿势，用量记账就在 Hindsight 控制台。

顺手把 16 题拆批补丁撤了：删掉 bind mount 前先 diff 确认该补丁唯一改动就是一个常量（候选 10→7），删后恢复镜像原版，限制随百炼一起退役。

## 五、验证

- 启动日志两个决策槽都指向新上游，零报错；
- 端到端跑一次深度反思，检索编排实测打到新上游，单轮判了 227 条证据、一个请求直通过——这在 16 题限制下要拆 15 批；
- 切换当天的后续观察：整合判重也开始有机走新上游，到中午为止五十余次判断题调用全部成功，单次输入两三千 token。

**成本口径**（按网关记账实测：preview 上线至今 19 天输入合计 1533 万 token、日均约 83 万，折月约 2500 万）：走百炼正式版约 ¥7.5/月，走官方 $0.02/百万约 $0.5/月——**$5 免费额度按这个量够烧约 10 个月**。判断题这种小文本场景，输出免费的计费方式天然占便宜。

## 六、坑与取舍

- **额度政策随时变**：$5 赠送挂不挂注册渠道、送不送新号，以注册当场为准，别按旧教程规划；
- **记账搬家了**：决策模型用量不再进网关日报，要看 Hindsight 控制台的余额与用量；好处是预算天然封顶（烧完 402，不会撞限流出事故）；
- **回滚**：compose 备份整份换回、重新挂上拆批补丁即可。

谁适合这么切：和我一样单机自托管、判断题量小、能接受用量记账多看一个控制台的用户——协议兼容让迁移成本约等于改三行配置。谁该留在统一网关：多客户端要一张账单、或者上游要走内网代理统一出线的场景，那多一层网关的运维复杂度是值得的。

最后一条可迁移的结论：**选型时优先挑协议兼容的替代品**。这次从百炼到官方服务连客户端代码都没动——「限免到期换上游」这种本来最赶时间的迁移，因为协议同构变成了改配置。
