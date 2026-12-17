# mole — monorepo 项目约定

由 `moleAgent_Serv` + `moleAgent_client` 于 2026-09-29 以 subtree merge 合并
（全历史保留，tag 前缀映射为 `srv/*`、`cli/*`）。

面向人的项目介绍见 [README.md](README.md)。模块内部架构与编码约定见各自的
CLAUDE.md（[server/CLAUDE.md](server/CLAUDE.md) / [client/CLAUDE.md](client/CLAUDE.md)）。
**本文件只放 monorepo 层的跨模块约定与发布红线。**

## 项目信息

- 布局：多 Go 模块 + `go.work`——**现有 import 路径零改写**，不做单一 `go.mod`
  - `server/`：module `moleAgent_Serv`（服务端；含 `admin/`、`mobile/` 两套 React 前端）
  - `client/`：module `moleAgent_client`（客户端；发布产物必须 `-tags p2p`，
    裸 `go build` 经 `client_p2p_stub.go` 得到零 P2P 实现——发布一律走 make）
  - `shared/`：module `mole/shared`，**仅 go.work 内本地引用，不对外发布**；
    双端 `go.mod` 以 `require + replace => ../shared` 接线，workspace 与单模块两种形态都可构建
  - `client/cmd/moleagent-desktop/`、`client/cmd/moleagent-manager/`：Wails GUI，
    **各自独立 go.mod**，已在 `go.work` 内
- `go.work` 共 **5 条 `use`**：`./server`、`./client`、`./shared`、
  `./client/cmd/moleagent-desktop`、`./client/cmd/moleagent-manager`
- `server/mobile/` 有空 `go.mod`（`module moleAgent_Serv/mobile`）：把纯前端目录切出
  模块图，否则 `npm install` 带进来的 `node_modules/*/golang` 绑定会被 `go list ./...`
  收进包集，使本机包集与干净 clone / CI 不一致（2026-10-02 B-5）。**勿删**
- Go 版本：`go.mod` / `go.work` 均声明 `go 1.25.8`
- **远端：`https://github.com/viccom/mole`（分支 `master`，GitHub 上为 PUBLIC）**
  - 公开可见 ⇒ 提交前确认不含凭据、内部主机名、个人数据、未授权第三方代码
  - 仓库**无 LICENSE 文件**，授权条款待维护者确认；勿自行补一个
- 旧仓库 `git.metme.top/viccom/moleAgent_Serv` / `moleAgent_client` 已冻结，
  **禁止再向其提交**（Gitea 端 archived 只读待设置；归档前后 `ls-remote`/`clone` 仍可用）。
  本仓库在 Gitea 上**并不存在** `viccom/mole`，勿把远端写成 gitea 地址
- 迁移方案与验收清单：[server/docs/plans/2026-09-29-monorepo-merge-migration.md](server/docs/plans/2026-09-29-monorepo-merge-migration.md)；
  实施裁决记录：[docs/decisions.md](docs/decisions.md)

## 常用命令

```bash
# 质量门禁（新会话改代码前先把这三组跑通）
(cd server && go build ./... && go vet ./... && go test ./... -count=1)
(cd client && go build ./... && go vet ./... && go test ./... -count=1)
(cd shared && go build ./... && go vet ./... && go test ./... -count=1)

# client 必须**两种构建标签都验**——p2p 代码在默认标签下是空桩
(cd client && go vet -tags p2p ./... && go test -tags p2p ./... -count=1)
(cd client && make test vet)   # 目标已含双标签 + GUI 子模块，比手搓更全

# GUI 两模块（独立 go.mod，须在各自目录内跑）
(cd client/cmd/moleagent-desktop && go build ./...) && (cd client/cmd/moleagent-manager && go build ./...)

# 发布（先打 tag，再 publish；见下方发布纪律）
(cd server && make release)     # 6 平台，产物落 _release/moles/
(cd client && make release)     # 7 平台（含 linux/armv7），产物落 _release/molec/，-tags p2p
```

包数口径（供判断"是否漏跑某个包"）：`go list ./...` 默认标签下
server 17 / client 13 / shared 4；`-tags p2p` 使 client 增出 `internal/p2p/*` 与 `internal/proxy/p2p`。

2026-10-02 起 client 全绿（`nodeid` 2 例曾因测试只设 `HOME` 未设 `USERPROFILE` 在
Windows 常红、被误记为"既有基线"，已改判缺陷并修复——**勿再引入无红灯基线**）。

### 已知不绿项：gofmt（**勿顺手全量格式化**）

`make fmt-check` 在 `master` 上是**红的**，且 `.github/workflows/` 里**没有质量门禁作业**
（唯一 workflow 是 `release.yml`，只在打 tag 时构建发布），所以长期无人拦。
用项目声明的 `go1.25.8` 与本机 `go1.27.3` 复核，计数一致，**非工具链漂移假象**：

| 模块 | `gofmt -l` 命中 | 说明 |
|---|---|---|
| `server/` | 32 | 含 `internal/auth/jwt.go` 等；差异多为结构体字段对齐 |
| `client/` | 7（豁免 `internal/p2p/` 后 1） | `internal/p2p/` 是上游 fork，`fmt-check` 已显式豁免 |
| `shared/` | 1 | |

处置约定：**只格式化你本次真正改动的文件**，别做全仓 `gofmt -w`——那会把 40 个无关
文件卷进 diff，淹掉真实改动并制造冲突面。新写的代码必须 gofmt 合规。
要收口这笔债请单开一个纯格式化提交。

## tag 前缀发布纪律（红线）

- tag **只允许** `srv/vX.Y.Z`（服务端）/ `cli/vX.Y.Z`（客户端）前缀形态；
  **禁止裸 `v*` tag**（两旧仓库 tag 全重叠，裸 tag 必冲突——迁移时已全部前缀映射）。
  现存 25 个 tag：`srv/*` 12 + `cli/*` 13，裸 `v*` 为 0
- VERSION 由 `git describe --tags --always --dirty --match '<前缀>/*'` 推导，再 `sed` 剥前缀；
  `check-tag` 守卫：剥前缀后必须无 `-N-g` / `-dirty` 后缀
- `latest.json` 的 `version` 字段必须是干净的 `vX.Y.Z`（与合并前产物逐字节同构）——
  脏 version 会被 `go-selfupdater` 的 `fallbackParse` 解析成 pre-release，
  SemVer 判定其低于同号正式版，**老客户端会认为"无更新"，升级永不生效**
- **注意 `cli/v0.2.0-test` 这个历史测试 tag 也会被 `--match 'cli/*'` 匹配**
  （仅影响极早期 commit 的 describe）
- **纯单端提交后发另一端会被 `check-tag` 拒绝**（describe 越过最近 tag 带上 `-N-g` 后缀）
  → 需先补打另一端新 tag（即便该端代码无变化）。这是特性：防「server-only 提交触发
  全舰队客户端自更新」
- 发布顺序：**先 `git tag <srv|cli>/vX.Y.Z` → 再 `make publish`**
- **每次 publish 前必须过 staging 自更新冒烟**（gen_manifest 事故红线：发布工具链改动后
  未实测不得上生产更新源）。`latest.json` 一律由 Makefile 的 `manifest`/`publish` 生成，
  **禁止在 CI 或脚本里复刻生成逻辑**——曾因平台键漂移造成 armv7 机型全量升级失败
- `make publish` 走 `scp` 上传到 `px:/lhcos-data/appupdater/{moles,molec}`，
  更新源 `https://fs.px.metme.top/app/...`。**这是生产动作，需人工确认目标后再执行**
- GitHub Release 由 `release.yml` 在推 tag 时自动构建，**仅上二进制 + `latest.json`**
  （与 `make publish` 的 scp 面一致，不含前端 dist）；升级服务器的正式发布仍走 `make publish`。
  其中 **21 个存量 tag 指向合并前的单仓库布局**（无 `server/`、`client/` 子目录），
  由 meta 作业的布局守卫跳过——只有合并后新打的 tag 会真正构建发布；
  `workflow_dispatch` 只做构建验证，不创建 Release、不跑 `check-tag`

## _release 规则

- `_release/` 是**编译产物目录，位于仓库外**，不属于仓库；双端 Makefile 以
  `RELEASE_DIR := ../../_release/{moles,molec}` 指向它。**因此本仓库必须放在
  「与仓库同级目录存在 `_release/`」这一层深度**（例：`<workdir>/mole/_release` +
  `<workdir>/mole/mole`），换机器 clone 后先确认深度，否则 `make release` 会写到错误位置
- 根 `.gitignore` 已防御性忽略 `_release/`（即使误建在仓库内也不入库）
- e2e harness 脚本入仓在 `scripts/`：`scripts/e2e/{e2e_run.sh,echo_server.py,enc_proxy.py,capture_verify.sh,staging_server.py}`
  与 `scripts/smoke_release.sh`；产物二进制（`moles/`、`molec/`、`bin/`）与运行时数据
  （`logs/`、`data/`、`admin/`）一律不入库
- `scripts/e2e/e2e_run.sh <起始场景号> <结束场景号>`：安全修复 R1 矩阵 + 通道加密
  方案 B（sc18-24）+ ws/kcp（sc25-26）。场景号 1–26，其中部分场景断言多条，
  最近一次记录（2026-10-02）为 **PASS=29 FAIL=0**
- e2e 铺 WSL 以仓库 `scripts/e2e` 脚本 + 外部 `_release/e2e/bin` 物料为源
- 历史遗留（原开发机 Windows）：旧版源码参照 `wt-cli-old`/`wt-serv-old` 与
  `_release` 曾位于 `E:\Go_codes\mole\` 下，本机环境请按上面的深度约定放置，勿假设 Windows 路径

## shared 抽取守则

- 任何共享化抽取的前置：**先出双端实现的逐条差异清单并逐条裁决**
  （字段、规则、错误文案、边界值），裁决记录进 `docs/decisions.md`
- 等价性由单测锁定（集合值 / 文案逐字断言）；抽取后双端全量测试绿才算完成
- **双端行为必须保持不变**：语义分叉不强行统一，shared 提供参数化规则核心，
  双端薄适配层保留各自现状（形态参考 `shared/listenport`、`shared/tunnelvalidate`）
- **行为函数不抽**（如 `readBoundedLine` 双端错误路径行为有意不同，见 decisions.md）
- 新增共享代码必须先出现在 `shared/` 再被双端引用，禁止复制粘贴双份
- 已落地 4 个包：`proto`（协议常量 + 纯传输结构体单源）、`listenport`、
  `tunnelvalidate`、`noisechan`（Noise XXpsk2 通道升级，shared 引入的**首个第三方依赖**
  `github.com/flynn/noise v1.1.0`，go.mod+go.sum 锁版本、无 vendor）
- `shared/proto` 以 `TunnelWireFields` 锁定三镜像 struct（`core.Tunnel`、client 根包
  `Tunnel`、`protocol.Tunnel`）的**字段名 + json tag**（顺序敏感）。字段**类型**允许按端
  分叉（如 `RateLimit`：server 为 `*TunnelRateLimit` 结构化、client 为 `json.RawMessage`
  透传）——锁的是决定 wire 兼容的那一项。任一端加字段另一端漏改时 JSON 反序列化会
  **静默丢字段**（编译与普通测试均不报错），靠各模块的 `*_tags_test.go` 锁测试用
  `reflect` 兜底。**改协议字段必须同步改这个契约**

## 跨端契约速查

- 隧道类型 **10** 个，取值单源在 `shared/proto/proto.go`：
  `http` `https` `tcp` `udp` `ser2mq` `ser2tcp` `ser2udp` `vpn-manager` `webssh` `p2p`
- 控制命令 **9** 个合法取值（`shared/proto` 声明）：
  C→S `register` `ping` `tunnel_update` `sysinfo` `tunnel_status` `p2p_signal_token`；
  S→C `tunnel_push` `tunnel_action` `restart`
- `p2p` 的 `Para` 是两层 schema（连接参数 + `mappings[]`），双端校验规则与共享测试
  向量必须同步；权威文档 `server/docs/plans/2026-09-15-p2p-mapping-redesign-server.md` 与
  `client/docs/plans/2026-09-15-p2p-mapping-redesign-client.md` 的 §0「协议契约（冻结，两端逐字一致）」
- 改任一端的协议字段 / 隧道类型 / 校验规则，先查上表再动手；跨端语义的集中表述见
  [docs/archive/cross-repo-contract-2026-09-16.md](docs/archive/cross-repo-contract-2026-09-16.md)
  （注意其「两个独立仓库、无共享 module」前提已被本 monorepo 取代，文件头部有换算表）

## fork 代码岛

`client/internal/p2p/`（`easyp2p` / `engine` / `session` / `tunnel` / `crypto` / `netx`）
fork 自上游 `p2punch`（再上游 `gonc`），**禁止直接修改**，亦**不按第一方规范审查/重构**
——大函数、非 Go 命名、缺测试均为上游血统；除非同步上游，否则不重写，
每次改写都在制造与上游的永久分歧。例外：`crypto/rand.go` 等标注 "gonc parity" 的
单文件替身是签名 + 行为对等的重写，属第一方可控范围。
上游改动请在本仓库外的工作副本（本机 `mole/p2punch/`）做完再同步进来。

## 其他

- 行尾：`.gitattributes` 全仓 LF（`go:embed` 的 web 资源与 bash 脚本对 CRLF 敏感）；
  Windows 工作区改动后若测试诡异，先查行尾
- `docs/decisions.md`：方案文档与实际偏差、跨端语义裁决、发布工具链风险的**强制记录点**
  （追加式，不删旧条）
- `docs/plans/` 全量随 `server/` 树带入；新计划文档放 `server/docs/plans/`（沿用旧惯例）
  或根 `docs/`（monorepo 级）。`docs/archive/` 是旧仓库退出维护时迁入的遗留件，只读
