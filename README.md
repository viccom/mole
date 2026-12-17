# mole

自托管的**内网穿透 / 隧道网关**，Go 实现，一个服务端 + 一个客户端构成完整闭环：
服务端持公网地址并把外部请求反向投递给客户端，客户端在内网侧主动连出并转发到本地服务。
除常规端口映射外，还内置 MQTT broker、串口接入、WebSSH 终端与 P2P 打洞直连。

- `server/` — 网关 + 控制面 + REST API + 管理后台 + 内嵌 MQTT broker + 内嵌 STUN
- `client/` — 部署在内网机器上的 agent，CLI / 桌面端 / 管理端三种形态，支持自更新
- `shared/` — 双端共享的协议与校验单源（仅 `go.work` 内引用，不对外发布）

## 能力

| 隧道类型 | 说明 |
|---|---|
| `http` / `https` | 按域名路由到内网 Web 服务 |
| `tcp` / `udp` | 网关监听端口，原始转发 |
| `ser2mq` / `ser2tcp` / `ser2udp` | 串口接入（`ser2mq` 走 ChaCha20-Poly1305-X 加密转 MQTT） |
| `vpn-manager` | 托管本机 VPN 程序 |
| `webssh` | 浏览器内远程终端（含文件传输） |
| `p2p` | 打洞直连，数据不过服务端（客户端需 `-tags p2p` 构建） |

隧道配置的**唯一权威源是服务端持久化层**（redka + SQLite），客户端只持内存快照，
由服务端 `tunnel_push` 下发、客户端 `tunnel_update` 回报。传输层 TCP / WebSocket / KCP 三选一。

## 布局

```
server/        module moleAgent_Serv      服务端（Go 1.25 + admin/mobile 两套 React 前端）
client/        module moleAgent_client    客户端
  cmd/moleagent-client/                   CLI
  cmd/moleagent-desktop/                  Wails 桌面端（独立 go.mod，已在 go.work 内）
  cmd/moleagent-manager/                  Wails 管理端（独立 go.mod，已在 go.work 内）
  internal/p2p/                           ★ fork 代码岛（gonc/p2punch），禁止直接改
shared/        module mole/shared         proto / listenport / tunnelvalidate / noisechan
scripts/       e2e harness 与发布冒烟脚本
docs/          monorepo 级记录（decisions.md、archive/）
```

`go.work` 声明 5 个模块（`./server`、`./client`、`./shared` 及两个 GUI 模块）。
**import 路径零改写**——合并成 monorepo 时没有改成单一 `go.mod`。

## 环境要求

- Go `1.25.8`（`go.mod` / `go.work` 均声明此版本）
- Node（构建 `server/admin`、`server/mobile` 两套前端）
- 构建桌面端另需 Wails；`_release/` 产物目录须位于仓库**外**且与仓库隔一层
  （Makefile 写死 `../../_release/...`，把仓库放在 `<父>/<父>/mole` 这种深度会错位）

## 构建与测试

```bash
cd server && go build ./... && go test ./...     # 服务端
cd client && go build -tags p2p ./... && make test   # 客户端（发布产物必须带 -tags p2p）
cd shared && go test ./...                       # 共享层
```

多平台产物与发布走 Makefile：`cd server && make release`（6 平台）、
`cd client && make release`（7 平台，含 `linux/armv7`）。详见 [AGENTS.md](AGENTS.md)。

## 快速上手

```bash
# 服务端：默认查找 config.yaml → configs/config.yaml
cd server && go build -o moleagent-serv ./cmd/moleagent-serv
./moleagent-serv -nodetoken "your-node-token"
#   网关 :9980 / 控制 :9981 / API :9983 / MQTT :1883(TCP) :1882(WS)

# 客户端：默认连 127.0.0.1:9981
cd client && go build -tags p2p -o moleagent-client ./cmd/moleagent-client
./moleagent-client -server 127.0.0.1:9981 -token "your-node-token"
```

管理后台在 API 端口下的 `/admin/`，配置项见 `server/configs/config.example.yaml`，
完整 API 与部署说明见 [server/README.md](server/README.md)。

## 发布纪律（摘要）

tag **只允许** `srv/vX.Y.Z` / `cli/vX.Y.Z` 双前缀，**禁止裸 `v*`**；`latest.json` 的
`version` 必须是干净的 `vX.Y.Z`，否则客户端自更新判定会失效。发布前先打 tag 再
`make publish`，且必须过 staging 自更新冒烟。完整红线见 [AGENTS.md](AGENTS.md)。

## 沿革

本仓库由 `moleAgent_Serv` + `moleAgent_client` 两个独立仓库于 2026-09-29 以
subtree merge 合并而来，**全历史保留**，历史 tag 已前缀映射为 `srv/*`、`cli/*`。
迁移方案与验收清单：[server/docs/plans/2026-09-29-monorepo-merge-migration.md](server/docs/plans/2026-09-29-monorepo-merge-migration.md)；
实施偏差与跨端裁决记录：[docs/decisions.md](docs/decisions.md)。

旧仓库 `git.metme.top/viccom/moleAgent_Serv` / `moleAgent_client` 已冻结（Gitea 端
archived 只读待设置），不应再向其提交。

> 本仓库托管于 GitHub 且为**公开**可见：提交前确认不含凭据、内部主机名或个人数据。
> 仓库未附带 LICENSE 文件，授权条款请先与维护者确认。
