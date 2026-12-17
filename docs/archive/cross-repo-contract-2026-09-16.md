# CLAUDE.md

> **归档状态：技术契约仍有效，仓库结构描述已被本 monorepo 取代（2026-12-17 导入）**
>
> 原文是旧「双仓库工作区」根目录的 `mole/CLAUDE.md`（2026-09-16），当时两仓平级独立、
> 无共享 Go module。**该前提已不成立**：自 2026-09-29 迁移起，本仓库为单 monorepo
> （`server/` + `client/` + `shared/` + `go.work`），协议单源已落在 `shared/proto`。
>
> 阅读时请按下表换算，其余内容（控制命令语义、`\x00<name>\n` 代理头、隧道类型职责划分、
> MQTT 信令与 topic 约定、p2p 两层 Para 契约）经核对**至今仍然有效**，是本项目跨端约束的
> 唯一集中表述，故予保留：
>
> | 原文说法 | 现状 |
> |---|---|
> | 「两个独立 git 仓库」「平级、不要建子目录放另一个仓库」 | 单仓库内 `server/` 与 `client/` 两个子目录 |
> | 「**没有共享的 Go module**——协议结构体两端各自定义，靠手工保持 JSON tag 一致」 | **已被推翻**：`shared/` 模块（`mole/shared`）经 `require + replace => ../shared` 接线，`shared/proto` 提供 `ControlCmd[T]` 与 `TunnelWireFields` 单源 + 三镜像 struct tag 锁测试；`shared/listenport`、`shared/tunnelvalidate` 同理 |
> | 路径 `moleAgent_client/...`、`moleAgent_Serv/...` | 加 `server/` 或 `client/` 前缀（Go module 名 `moleAgent_Serv`/`moleAgent_client` **未改**，import 路径零改写） |
> | 「改代码前先 `git pull` 两个仓库」 | 只需同步本仓库一次 |
> | 「各仓库 CLAUDE.md 是权威」 | 仍成立：`server/CLAUDE.md`、`client/CLAUDE.md`；monorepo 层约定见根 `AGENTS.md` |
>
> 另注：`p2p` 一节所述 fork 自 p2punch 的 11 个子包，现位于 `client/internal/p2p/`（fork 代码岛，
> 禁改约束见 `client/CLAUDE.md`）。

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 工作区性质

这个目录**本身不是 git 仓库**，而是一个工作区（workspace），下面并列两个**独立的 git 仓库**，分属同一个产品（moleAgent 内网穿透系统）的两端：

| 目录 | 角色 | git remote |
|------|------|-----------|
| `moleAgent_client/` | 内网穿透客户端（agent），部署在内网机器上 | `https://git.metme.top/viccom/moleAgent_client.git` |
| `moleAgent_Serv/` | 服务端，公网网关 + 控制面 + MQTT Broker | `https://git.metme.top/viccom/moleAgent_Serv` |

两个仓库各自有独立的 `go.mod`（`module moleAgent_client` / `module moleAgent_Serv`）、独立的 CLAUDE.md、独立的提交历史。**没有共享的 Go module**——协议结构体在两端各自定义，靠手工保持 JSON tag 一致。

> 改任一端的协议字段时，必须同步另一端。详见下方「跨仓库耦合点」。

各仓库内部的架构、命令、约定**已写在各自仓库根目录的 `CLAUDE.md` 里**，那是权威来源。本文件只描述「仓库之间的关系」和跨仓库协作时要遵守的约束。

## 仓库之间的关系（client ↔ server）

### 总体拓扑

```
                         外部用户
                            │ HTTP/TCP/UDP 请求
                            ▼
   ┌─────────────────────────────────────────────┐
   │              moleAgent_Serv                  │
   │  Gateway :9980   ← 外部请求入口              │
   │  Control :9981   ← 节点注册/控制             │
   │  API     :9983   ← REST API + 管理后台      │
   │  MQTT    :1883/:1882 (内嵌 mochi-mqtt)      │
   └───────────────┬─────────────────────────────┘
                   │ smux 多路复用会话
                   │ (TCP / WS / KCP 三选一，可同时监听)
                   ▼
   ┌─────────────────────────────────────────────┐
   │            moleAgent_client                  │
   │  连接 Control :9981 → Challenge-Response     │
   │  → 建立 smux → 注册节点 + 隧道配置          │
   │  本地服务 (HTTP/TCP/UDP/串口/SSH/VPN)        │
   └─────────────────────────────────────────────┘
```

数据流向是**反向**的：外部请求打到服务端网关（`:9980`），服务端通过已建立的 smux 会话向客户端 `OpenStream`，由客户端转发到内网本地服务。这正是内网穿透的本质——由内网侧的 client 主动连出，建立可复用的隧道。

### 共享的传输与控制协议

两端通过 **smux 流**交换 JSON 控制命令。协议层结构体：

- **client**: `moleAgent_client/internal/protocol/types.go`（`ControlCmd`、`ControlResponse`、`Tunnel`、`TunnelStatus`、`SysInfo`）
- **server**: `moleAgent_Serv/internal/tunnel/control.go`（`ControlCmd`）+ `moleAgent_Serv/internal/core/domain.go`（`Tunnel`、`TunnelType`）

控制命令（`ControlCmd.Cmd` 字段，两端约定一致）：

| 方向 | 命令 | 说明 |
|------|------|------|
| C→S | `register` | 注册节点（带 tunnels + sysinfo） |
| C→S | `ping` / S→C `pong` | 心跳，带 ts 算 RTT |
| C→S | `sysinfo` | 周期上报系统信息 |
| C→S | `tunnel_status` | 周期上报各隧道运行时状态 |
| C→S | `tunnel_update` | 本地变更写服务端持久化 |
| S→C | `tunnel_push` | 全量替换客户端 tunnels[] |
| S→C | `tunnel_action` | 远程 start/stop/restart |
| S→C | `restart` | 远程重启客户端 |
| C→S | `p2p_signal_token` | p2p 信令 MQTT 凭据请求（TTL 24h；仅 `-tags p2p` 客户端发送） |

TCP/UDP 数据流有独立协议头：服务端经 smux stream 转发时先发 `\x00<tunnel-name>\n` 标识头，客户端 `dispatchStream()` 据此路由（首字节 `{` → 控制命令，`\x00` → TCP/UDP，`\x01` → WebSSH，HTTP 可解析 → HTTP 代理，fallback → 原始）。

### 隧道配置的真相源

**服务端持久化层（Redka/SQLite）是隧道配置的唯一权威源**，客户端不持久化隧道配置，仅持有内存快照：

- **S→C**：管理后台改配置 → 服务端 `tunnel_push` → 客户端替换内存 `tunnels[]` → `notifyManagers()` 分发到各类型 Manager 增量启停
- **C→S**：客户端本地 API 操作 → `tunnel_update` → 服务端 `TunnelConfigService` 落库 → 成功后才更新内存态

节点重连时，服务端以持久化配置优先（覆盖客户端上报的空配置）。

### 隧道类型的职责划分

| 类型 | 路由参与方 | 谁校验 |
|------|-----------|--------|
| `http` / `https` / `tcp` / `udp` | 服务端网关路由 + 客户端转发 | 两端都校验 target |
| `ser2mq` / `ser2tcp` / `ser2udp` / `vpn-manager` / `webssh` | **仅客户端本地处理**（不参与服务端路由） | 仅客户端注册时通过；服务端 REST API 的 `ApplyTunnel` 会拒绝这些类型，只接受 `SyncFromClient` 入口 |
| `p2p` | **不参与服务端路由**（数据两端打洞直连） | 服务端校验 para 两层结构 + room 配对（同 room 全局 ≤2 条、分属 2 节点）；打洞与映射全在客户端（`-tags p2p` 构建） |

服务端对这些客户端本地类型不解析 `Para`，原样存 `json.RawMessage`。**新增客户端本地隧道类型时**，要同步更新：
- client: `tunnel.go` 常量 + `Validate()` + `dispatchStream()` + `notifyManagers()`
- server: `service/tunnel_service.go` 的 `validateTunnel`（否则新类型在 REST 路径会被当未知类型拒绝）

### MQTT 的角色

服务端内嵌 mochi-mqtt Broker（`:1883` TCP / `:1882` WS）。客户端 `ser2mq` 隧道作为 MQTT client 连接这个 Broker，实现串口↔MQTT 双向转发（ChaCha20-Poly1305-X 加密）。MQTT topic 约定 `/mole/<nodeId>/serial/<port>/out|in`。即：**Broker 在 server 仓库，MQTT client 逻辑在 client 仓库**，但 client 可以连任意 MQTT broker（不强制是 server 内嵌的）。

p2p 隧道复用 MQTT 做打洞信令：客户端默认**公共 broker 优先（hivemq/emqx/mosquitto，同 p2punch）+ 本服务端内嵌 broker 兜底**（列表并发建连、信令跨全部已连 broker 广播）；服务端 broker 对信令强制 `p2p-signal:` 凭据（`p2p_signal_token` 控制命令签发，TTL 24h）。服务端另内嵌 STUN `:3478` 作打洞探测兜底。

## 跨仓库耦合点（改一处必须想到另一处）

1. **协议结构体**：`ControlCmd` / `Tunnel` 的字段名和 JSON tag 两端必须一致。改 `protocol/types.go`（client）就要对照 `tunnel/control.go` + `core/domain.go`（server）。
2. **节点 ID 格式**：固定 8 字符，首字符字母。`nodeid.go`（client）的生成与 `isValidNodeID()`（server）的校验要同步。
3. **TCP 代理头 `\x00<name>\n`**：服务端发、客户端读，两端协议头格式必须保留。
4. **新隧道类型**：见上表，两端都要加分支。
5. **传输协议（tcp/ws/kcp）**：两端都用 `xtaci/smux` + `xtaci/kcp-go`，KCP 重连有特殊机制（probe byte `\x00`、keepalive 5s/15s、conv 路由），改任一端的 KCP 处理要同步。
6. **版本/自更新**：两端都依赖 `github.com/viccom/go-selfupdater`，客户端有 `-self-update` 子命令。
7. **p2p Para 契约**：两层 schema（连接参数 + `mappings[]`）与校验规则（§0.2/§0.3）两端逐字一致，共享测试向量 I1-I12/V1-V7 两端必须同步覆盖。权威文档：两仓库 `docs/plans/2026-09-15-p2p-mapping-redesign-{server,client}.md` 的 §0（冻结契约）——**改契约先改向量表，再改两侧代码与测试**。

## 各仓库的构建与测试

具体命令见各仓库 CLAUDE.md，这里只列最常用的：

**moleAgent_client**
```bash
cd moleAgent_client
make build
go vet ./...
go test ./...
# 桌面端（Wails）
cd cmd/moleagent-desktop && wails dev
```

**moleAgent_Serv**
```bash
cd moleAgent_Serv
go build -o moleagent-serv ./cmd/moleagent-serv
./moleagent-serv -config configs/config.example.yaml
go test ./...
# 前端
cd admin && npm install && npm run build   # 或 npm run dev
cd mobile && npm install && npm run build  # 手机端独立前端
```

默认端口（server）：网关 `:9980`、控制 `:9981`、API `:9983`、MQTT `:1883`/`:1882`。client 默认连 `127.0.0.1:9981`。

## 跨仓库开发约束

- **改代码前先 `git pull`**：两个仓库都独立跟踪远程，开工前各自同步最新。
- **协议变更要双向验证**：改了协议字段后，两端都要跑测试；理想情况下用同一份命令实际连一次（client 连 server）验证控制命令真的通。
- **提交各自仓库**：不要试图在某个仓库里建子目录放另一个仓库；它们是平级的独立仓库。
- **各仓库 CLAUDE.md 是权威**：仓库内部的包结构、API 路由、数据流、AI 编码陷阱等细节，看对应仓库根目录的 CLAUDE.md，不要凭本文件推断。
