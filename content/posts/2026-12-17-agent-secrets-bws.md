---
title: "给两个 Agent 找密钥库：绕了一天，最后回到 Bitwarden Secrets Manager"
date: 2026-12-17T09:50:00+08:00
draft: false
description: "Hermes 和 Pi 的密钥一直散在 .env、compose 和环境变量里。我本来只想给机器发个令牌让它自己取密，却一路从 Vaultwarden 排到 OpenBao、sops+age、Deadbolt 和自建，最后发现 Bitwarden Secrets Manager 的免费档刚好够用。"
tags: ["Bitwarden", "Secrets Manager", "Vaultwarden", "Hermes Agent", "密钥管理", "Docker"]
categories: ["折腾"]
---

事情的起点很朴素：Hermes 和 Pi 的密钥散在 `.env`、宿主机 compose 环境和几个脚本里，想统一收进密钥库。需求也不复杂——不是给人用的密码管理器，而是**给机器发一个令牌，让机器自己来取**。两个 Agent，一台常开的小主机，最好别再养一个需要我盯着解封、写策略、维护备份的服务。

我原本以为这只是一个周末级别的整理，结果从下午一路折腾到凌晨，把能找到的方案基本翻了一遍，第二天才落下最后一刀。

## 一、先排除家里现成的 Vaultwarden

我本来就自建着 Vaultwarden，第一反应是“密码库不就是干这个的”。查了一圈发现不行：Vaultwarden 没有机器账号和服务账号，也不支持 Bitwarden 的 Secrets Manager。上游 issue 里明确写着因许可证原因不支持，不是版本落后，等升级也等不来。

拿组织加集合硬凑也不是不行，但它解决的是人怎么共享密码，不是“机器拿着自己的令牌来取一小组密钥”。而且 `bw sync` 这种客户端会把整个集合拉到本地，没有逐条读取审计；服务一旦出问题，客户端连同步都做不到。

然后看了一眼 1Password 和 Bitwarden 的常规套餐：服务账号、团队协作都在付费订阅里，两个人用起来都是商用订阅的账。到这里我一度以为这条路要拐向开源自建了。

## 二、开源自建方案一圈

一下午看了这些：

| 方案 | 机器身份 | 运维负担 | 为什么没选 |
|---|---|---|---|
| OpenBao | 令牌、AppRole，能力齐全 | 要初始化、解封、写策略，还要自己包一层注入 | 社区数据空载约 40 MB，512 MB 内存也够，但为一个服务配齐这些偏重 |
| sops + age | 基本没有，靠 `sops exec-env` 解密 | 宿主机 systemd 下很顺；容器里要宿主机解密再注入 | 静态文件思路，容器每次启动都绕不开外层的包装脚本 |
| Infisical / Phase | 有 | 要 PostgreSQL 或多个组件 | 比要解决的问题还重 |
| Deadbolt | 没有 | 本地库加 broker | 适合人机交互时注入，不是远程机器令牌那套 |
| NodeWarden | 没有 | Cloudflare Workers 上的 Bitwarden 兼容密码库 | 替代的是密码库，不是 Secrets Manager |
| 自建一个 | 想怎么做都行 | 约一千多行 Go 加 SQLite 可以先跑，做到稳定和补齐恢复、审计、权限则要按周算 | 维护成本最后会落回自己头上 |

中间还认真算过自建的工作量：核心存储加鉴权一两天能跑，做到稳定三到五天，加个简单网页再两三天，接近生产可用一到两周。对一个只有两个 Agent 的环境来说，这些时间不是没有价值，只是换来的东西还得我自己负责。

## 三、转折：Bitwarden Secrets Manager 有免费档

已经不抱希望的时候翻到 Bitwarden 的 Secrets Manager 定价页：免费档给了 **2 个用户、3 个项目、3 个机器账号，Secret 数量不限**。三个机器账号，刚好够 Hermes、Pi 和留一个余量。

它和 Vaultwarden 不是一条产品线：要在 bitwarden.com 的 Secrets Manager 控制台建账号和项目，不是登录自建 Vaultwarden。官方控制台和 `bws` 命令行目前没有中文，但操作对象很简单：项目里放键值对，给机器账号发令牌，程序拿令牌来取。对个人自用来说，免费档的限制根本没有碰到。

这次先把 Hermes 迁进去，Pi 的三个内网服务签发的密钥暂时没动——它们本来只在内网用，优先级低一些，但已经知道后续可以放进自己的项目和机器账号。

Hermes 自带 Bitwarden 密钥源，配置启用后，启动时会用 `.env` 里的 `BWS_ACCESS_TOKEN` 去拉项目，把 Secret 注入进程环境：

```bash
# 在项目里查看和创建 Secret
bws secret list <项目ID> --output json
bws secret create NEWAPI_TOKEN <值> <项目ID>

# 机器自己跑命令时也可以只注入一个项目的密钥
bws run --project-id <项目ID> -- <命令>
```

配置入口在 Hermes 容器里：

```bash
docker exec -u hermes <容器名> <hermes安装目录>/.venv/bin/hermes secrets bitwarden setup
```

向导会把 `BWS_ACCESS_TOKEN` 写进 `.env`，然后自动安装 `bws` 并试拉一次 Secret。密钥源默认会写一份 300 秒的本地缓存，避免每次有新进程启动都去请求一次；缓存带来几秒级的旧值窗口，这个取舍我接受了。

## 四、真正麻烦的是边界

迁移本身不难：建项目、写 Secret、回读核对哈希、让 Hermes 重启后确认拉取成功。难的是分清哪些东西**不该**塞进去。

第一条是引导凭据：`BWS_ACCESS_TOKEN` 必须留在 `.env`。它本身不能存进 BWS，否则就是“先有鸡还是先有蛋”。这份令牌只负责解锁 Hermes 那个项目，丢了就在控制台吊销重新生成。

第二条是开机就要用的平台凭据。有些消息平台适配器在启动和热重载时直接读 `.env`，不经过外部密钥源。我曾把一个平台密钥从 `.env` 删掉，正好遇到适配器重载，直接启动失败，消息漏了一段；只能从 BWS 把值写回 `.env`，再删掉 BWS 的重复项。这类“开机早期就要用”的凭据，暂时不适合交给外部密钥源。

第三条更隐蔽：Hermes 的 cron 脚本在子进程里跑，子进程环境会过滤掉一批它认为敏感的变量。实测下来，`HINDSIGHT_API_KEY`、`FIRECRAWL_API_KEY` 会被剥离，连 `NEWAPI_TOKEN` 也在过滤列表里。所以 `HINDSIGHT_API_KEY` 只能继续留在 `.env` 给几个定时脚本读；`NEWAPI` 和 `OPENCODE_CONSOLE_SERVICE_KEY` 没有被过滤，我把脚本改成“先读环境变量、读不到回退 `.env`”，再把 `OPENCODE_CONSOLE_SERVICE_KEY` 也迁进 BWS，最后才从 `.env` 删掉这两条。

还有一次纯手滑：在宿主机上跑容器内向导时忘了加 `-u hermes`，生成的文件属主变成了 root，网关读不了 `.env`，平台重连失败；最后靠 `chown` 改回属主才恢复。容器里写文件这件事，永远要先看用户。

最后留下的是：

| 位置 | 内容 |
|---|---|
| BWS 的 Hermes 项目（5 条） | `NEWAPI_TOKEN`、`NEWAPI`、`VIKUNJA`、`FIRECRAWL_API_KEY`、`OPENCODE_CONSOLE_SERVICE_KEY` |
| `.env`（9 键） | 5 个消息平台配置、2 个外部 CLI 环境变量、`HINDSIGHT_API_KEY`、`BWS_ACCESS_TOKEN` |

此外还删了两条本来就不起作用的配置：`HERMES_AGENT_NOTIFY_INTERVAL` 已在 `config.yaml` 里有同值设置，`HINDSIGHT_TIMEOUT` 也早已写在 Hindsight 自己的配置里。有些和平台强绑定的键研究后仍留在原处，改动要连带迁移白名单和默认投递频道，还要冒一次重连的风险；不值得。

## 五、谁适合，谁不适合

如果只有一个或两个 Agent，想要机器账号和令牌、不想维护 Vault/OpenBao，也不介意密钥放在 Bitwarden 的云上，Bitwarden Secrets Manager 免费档很合适。它不是“最强的方案”，但可能是这个规模下最省事的方案。

如果要求全部自建、离线可用，或者需要动态数据库凭据、短期租约、细粒度审计，那还是应该回到 Vault/OpenBao 那条线；sops + age 更适合纯宿主机、systemd 管理的场景。自建也永远是一个选项，只是先算清楚维护时间，再决定要不要把问题接回自己手里。

绕了一天，最后用的既不是开源项目也不是自建，而是把免费档用对位置。选型最贵的往往不是软件，是花在比较和验证上的时间。
