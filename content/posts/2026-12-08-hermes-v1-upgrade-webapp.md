---
title: "Hermes 1.0 升级实录：从 v0.23.3 到 Olympus，顺手把弃用的 Web Dashboard 迁成 Webapp"
date: 2026-12-08T22:30:00+08:00
draft: false
description: "一次计划内升级的完整实录：v0.23.3 → v1.0.0（Olympus），含备份撞权限墙、配置自动迁移、把弃用的 Web Dashboard 迁到 gateway Webapp 的全过程，以及三条可迁移的结论。"
tags: ["hermes", "docker", "升级", "webapp", "运维"]
categories: ["踩坑记录"]
---

2026-12-08 晚一次「计划内升级 + 顺手处理弃用提示」的完整过程。分工：升级由 Pi（宿主机）执行、验收由 Hermes（容器内）完成。

环境：Debian 系 NAS（Linux 6.1.0-57-amd64）、Docker 29.10.1、Docker Compose v5.8.1，hermes-agent 容器镜像 linux/amd64，compose 部署、数据挂载卷持久化。影响面：容器重建期间 QQ Bot 断连 30~60 秒（自动回连）；Web 界面从旧 Dashboard 换成新版 Webapp，地址端口不变。

<!--more-->

## 一、现象

两件事叠在一起：

**① 计划内升级**：Hermes v1.0.0（Olympus）于 2026-12-08 发布，待办里排好的升级是 v0.23.3 → v1.0.0，由 Pi 在宿主机执行重建、Hermes 在容器内做验收。

**② 升级后的新提示**：重建完成后打开 Web 界面，顶部一条弃用通知（原文）：

```
The Web Dashboard is deprecated: the gateway's Webapp (`hermes webapp`) and Hermes Desktop replace it.
See what a move would do with `hermes gateway migrate --backends --apply --dry-run`.
```

不是报错——旧 Dashboard 还能用，但官方在劝退，且给了迁移预演命令。

## 二、排查过程（按时间线）

### 升级前：确认目标版本

假设：1.0.0 刚发一天，可能已有回归修复版（v1.0.1），别停在有已知回归的版本。

```
$ curl -s "https://api.github.com/repos/NousResearch/hermes-agent/releases?per_page=10" | grep -E '"tag_name"|"prerelease"|"published_at"'
"tag_name": "v1.0.0",        "prerelease": false,  "published_at": "2026-12-08T12:23:18Z"
"tag_name": "canary.20261204T064749Z-v0.23.6", "prerelease": true
"tag_name": "v0.23.6",       "prerelease": false
```

结论：最新稳定 tag 就是 v1.0.0，没有 v1.0.1，目标定为 v1.0.0。

### 备份时撞权限墙

```
$ cd <compose目录>/data && cp -a config.yaml config.yaml.bak-v1.0.0pre
bash: cd: <compose目录>/data: Permission denied

$ ls -la <compose目录>/
drwx------ 51   10000  10000 4096 Dec  8 21:43 data
```

`data/`（容器内 `/opt/data`）属主是容器里的 uid 10000，权限 700，宿主普通用户进不去。`sudo` 又要密码：

```
$ sudo -n cp -a ...
sudo: a password is required
```

**解法：借容器自己的手复制**（挂载的是同一个目录，内容不经过会话）：

```
$ docker exec hermes cp -a /opt/data/config.yaml /opt/data/config.yaml.bak-v1.0.0pre
$ docker exec hermes cp -a /opt/data/.env /opt/data/.env.bak-v1.0.0pre
```

顺带撞了个小怪事：确认备份时 `ls /opt/data/config.yaml*` 报 `No such file or directory`，但点名完整路径 `ls /opt/data/config.yaml /opt/data/config.yaml.bak-v1.0.0pre` 就正常列出——**通配符没展开**（glob 展开需要列目录权限），shell 把 `config.yaml*` 原样传给了 ls。点名路径即可，别被这个假象骗成「备份没成功」。（机制待补充：cp 能按名读写、glob 却不展开，与该目录的权限位组合有关。）

### 升级重建（标准动作，无坑）

```
$ docker pull --platform linux/amd64 nousresearch/hermes-agent:v1.0.0
Status: Downloaded newer image for nousresearch/hermes-agent:v1.0.0

# docker-compose.yml：image 从 v0.23.3 钉死到 v1.0.0（不要 :stable，方便回滚）
$ docker compose up -d
 Container hermes Recreated
 Container hermes Started
```

首次启动新镜像，日志里出现**自动配置迁移**（惊喜，不用手搬）：

```
[config-migrate] Migrating config schema 54 -> 57; backups: /opt/data/backups/config/config.yaml.pre-docker-migrate.20261208-214832, ...
  ✓ Subagents now have no iteration cap by default (delegation.max_iterations was the old default 250...)
Config version: 54 → 57
  → Resolving Python dependencies…
```

此前排查过的已知坑（换镜像后插件依赖缺 → 记忆只写失败 `retain failed: No module named ...`、PM 工具链漂移 → `install out of sync`）本次**均未踩到**，日志 grep 干净。

### 处理弃用提示：先跑预演，再手动补全

```
$ docker exec hermes hermes gateway migrate --backends --apply --dry-run
Backend migration plan (dry run — nothing changed)
  ✗ s6 dashboard cannot be migrated automatically. Nothing changed.
    The backend is an s6 slot declared by the container image. ...
    The old backend's command line could not be read, so the address it serves is unknown.
```

预演说「不知道旧 dashboard 监听哪个地址，所以没法自动迁」。那就自己找——旧 dashboard 是镜像里 s6 拉起的，看进程命令行：

```
$ docker exec hermes sh -c 'ps aux | grep -iE "dashboard|webapp" | grep -v grep'
root   31  s6-supervise dashboard
hermes 1304  /opt/hermes/.venv/bin/python -P -c ... dashboard --host 0.0.0.0 --port 9119 --no-open --external-supervisor
```

地址有了：**0.0.0.0:9119**。再确认要不要搬环境变量（只看变量名，不看值）：

```
$ docker exec -u 0 hermes sh -c 'grep -rhoE "HERMES_DASHBOARD[A-Z_]*" /etc/services.d /etc/cont-init.d /etc/s6-overlay 2>/dev/null' | sort -u
HERMES_DASHBOARD
HERMES_DASHBOARD_BASIC_AUTH_USERNAME
HERMES_DASHBOARD_HOST
HERMES_DASHBOARD_INSECURE
HERMES_DASHBOARD_OAUTH_CLIENT_ID
HERMES_DASHBOARD_PORT
```

宿主 `.env` 里一个 `HERMES_DASHBOARD_*` 都没有（compose 里只有 `HERMES_DASHBOARD: "1"` 开关）→ **没有需要搬运的环境变量**。

再看新 webapp 的凭据放哪（关键发现）：

```
$ hermes webapp password --help
...Stores only an scrypt password hash (config.yaml, dashboard.basic_auth) and
creates a signing secret when missing...
```

**webapp 的登录凭据存在 `dashboard.basic_auth`——和旧 Dashboard 完全同一处**。旧配置里已经有 `dashboard: {theme, basic_auth: {username, password_hash}}`，凭据无缝沿用，不用重设密码。

### 执行迁移

```
$ docker exec hermes hermes webapp --host 0.0.0.0 --port 9119 --no-open
✓ Hermes Webapp renderer is up to date: /opt/hermes/apps/desktop/dist-webapp
Turned the Webapp on in /opt/data/config.yaml (webapp.enabled: true).
Set webapp.host: 0.0.0.0 in /opt/data/config.yaml.
Set webapp.port: 9119 in /opt/data/config.yaml.
webapp.host 0.0.0.0 reaches beyond this machine, so the gateway serves the Webapp only behind sign-in,
and keeps it off without a sign-in provider. ...
The gateway reads webapp.host and webapp.port when it starts. Restarting it to apply them...
The gateway did not start (draining).
```

一条命令把三个配置键写好了、bundle 也确认最新。两处提示：

1. host 超出本机就必须有登录门（sign-in provider），已有的 `basic_auth` 正好满足；
2. 「did not start (draining)」是 v1.0.0 的新行为——gateway 要等手头的活干完才重启，没排上就报这个。不慌，反正下一步是整容器 recreate，全新配置直接生效。

然后把旧 dashboard 的开关从 compose 摘掉并重建：

```diff
     environment:
-      HERMES_DASHBOARD: "1"
       TZ: Asia/Shanghai
```

```
$ docker compose up -d
```

## 三、根因

- 升级本身是标准动作，真正的「事」是 v1.0.0 的 **Web Dashboard 弃用**：旧 Dashboard（`hermes dashboard`，镜像内 s6 槽位）被 gateway 内置的 Webapp（`hermes webapp`）取代。
- 自动迁移工具失效的原因：dashboard 由镜像的 s6 拉起，迁移器**读不到它的命令行**，不知道旧地址。但 `ps` 一看命令行就有答案——预演缺的信息，进程表里全有。
- 迁移其实极省：配置只有 `webapp.enabled/host/port` 三个键 + 摘掉 `HERMES_DASHBOARD=1`；凭据因新旧共用 `dashboard.basic_auth` 而零迁移。

## 四、解决方案

宿主机（Pi 执行）：

```bash
# 1. 备份（借容器的手，避开 700 权限 + sudo 密码）
docker exec hermes cp -a /opt/data/config.yaml /opt/data/config.yaml.bak-v1.0.0pre
docker exec hermes cp -a /opt/data/.env /opt/data/.env.bak-v1.0.0pre

# 2. 拉镜像 + compose 钉死 tag + 重建
docker pull --platform linux/amd64 nousresearch/hermes-agent:v1.0.0
# docker-compose.yml: image: nousresearch/hermes-agent:v1.0.0
docker compose up -d

# 3.（迁移）容器里启用 webapp，接管旧 dashboard 的地址
docker exec hermes hermes webapp --host 0.0.0.0 --port 9119 --no-open

# 4. compose 摘掉 HERMES_DASHBOARD: "1"，再重建
docker compose up -d
```

验证通过后，把升级任务和验收任务都在 Vikunja 关单，收工。

## 五、验证

```
$ docker exec hermes hermes webapp --status
Serving at http://...          # webapp 已由 gateway 服务

$ docker exec -u 0 hermes sh -c 'ps aux | grep -E "hermes.*dashboard --" | grep -v grep'
（无输出——旧 dashboard 进程不再拉起）

$ curl -sI http://127.0.0.1:9119/
HTTP/1.1 302 Found
server: uvicorn
location: /login?next=%2F
```

- 9119 端口不变，访问即跳 `/login` 登录门（302），旧 Dashboard 的用户名/密码直接登录新版界面。
- 完整验收由 Hermes 在容器内跑，7 项里 6 项全绿：版本、QQ 收发、hindsight 写入无 `retain failed`、cron 真跑、pm doctor、User-Agent 署名头。没过的是浏览器冒烟——命中的是浏览器工具自身对 webapp 页面的已知卡死（已定位触发点、与本次升级无关），不影响升级本身。

## 六、坑与注意点

- **`data/` 目录 700 属主 10000，宿主用户进不去、sudo 要密码** → 借 `docker exec` 里的 cp 做备份。注意只复制别 `cat`——里面有凭据。
- **容器内 glob 不展开 ≠ 文件不存在**：`ls /opt/data/config.yaml*` 报不存在，点名路径就有。确认文件时点名，别被 glob 假象误导。
- **自动迁移预演说「地址未知」≠ 无法迁移**：迁移器读不到 s6 槽位进程的命令行，`ps` 一看就有。预演缺的信息，进程表里常有。
- **`gateway did not start (draining)` 不是故障**：v1.0.0 的 gateway 等空闲才重启，没排上会报这个；用 `docker compose up -d` recreate 就好了。
- **host 写 0.0.0.0 就必须有登录门**：`webapp` 明确说「keeps it off without a sign-in provider」。好在 webapp 的密码与旧 `dashboard.basic_auth` 同一处，老凭据直接顶上；想换密码跑 `hermes webapp password`（只存 scrypt 哈希）。
- **一次性登录链接里带 token**：`--no-open` 会打印一次性登录链接，含敏感 token——输出重定向到文件再打码展示，别让 token 进对话/日志。
- **两个旧坑备忘（本次未踩）**：换镜像后插件依赖缺失的症状是「记忆只写失败（`retain failed: No module named ...`）读正常」，只看读会误判；`install out of sync` = PM 工具链漂移，`hermes pm install pnpm` 即修。
- **回滚**：compose image 改回 v0.23.3 + `docker compose up -d`，配置/会话在挂载卷不丢；降级后 QQ 异常先禁用 qqbot 插件再起。迁移本身要回退的话：config 删 `webapp` 三键、compose 加回 `HERMES_DASHBOARD: "1"` 再重建。
- 老实说：compose 里 s6 仍留着一个空壳 `s6-supervise dashboard`（槽位是镜像声明的），无进程、无端口冲突，无害，不用管。

## 七、可迁移的结论

1. **大版本升级前先查 releases 列表**：刚发的 1.0.0 若已有回归修复 tag，就升修复版，别停在首发版。
2. **迁移工具报「信息不足」时，先翻进程表/运行时现场**：`ps`、`netstat`/`ss`、实际配置里的键名，往往就是迁移器要的答案；别急着放弃自动迁移改手动瞎搬。
3. **弃用迁移先找「新旧是否共用同一存储」**：webapp 密码与旧 dashboard 共用 `dashboard.basic_auth`，一处查询省掉整个凭据迁移环节——这个思路适用于一切「换壳」类迁移。
