# archive —— 旧仓库迁移遗留件

2026-12-17 归档。三处内容原先**不在本 monorepo**、且只存在于
`~/tools-git/mole` 工作区（旧仓库 `moleAgent_Serv` / `moleAgent_client` 已冻结，
本机工作树即将删除）。原文一字未改，仅各自加标注头说明现状。

| 文件 | 原始位置 | 现状 |
|---|---|---|
| `cross-repo-contract-2026-09-16.md` | 工作区根 `mole/CLAUDE.md`（不属任何 git 仓库，mtime 2026-09-16） | 前提已被 monorepo 取代，技术契约仍有效 |
| `../plans/2026-08-16-协议地基改造设计方案.md` | `moleAgent_Serv` 分支 `docs/protocol-foundation-design` tip `c6f6c01` | 三项中两项已实施、第三项未实施 |
| `legacy-reviews/*.diff` | 工作区根 `mole/{client_round1,server_round0}_review.diff` | 补丁内容已落地进代码 |

## 为什么它们会漏出来

`server/docs/plans/2026-09-29-monorepo-merge-migration.md` 的迁移按**分支 master + tag 全集**
搬迁（subtree merge，验收以 `srv/*`/`cli/*` 12+13 个 tag 与 master 可达性对账）。因此：

- `c6f6c01` 挂在一条**从未合入 Serv master** 的独立 docs 分支上 → 不在任何 tag 的可达集内 → 未被带入；
- 工作区根的两份文件**本来就在两个仓库之外**，迁移范围不含工作区根。

## 归档时的核验方式（可复现）

历史可达性用**零污染的 bare 克隆**测（不含任何本地 fetch 得到的对象）：旧仓库
7 条分支 tip（Serv `master`/`feature/p2p-tunnel`、Client `master` 及 4 条 feature/fix）
全部 `merge-base --is-ancestor` 于本仓库 `master`；`git rev-list --count master..<旧tip>`
对 Serv/Client 两侧均为 **0** → 旧仓库无独有提交。唯一例外即 `c6f6c01`，
在本仓库内 `cat-file -t` 失败（对象不存在）。

两份 `.diff` 的判定：抽样其新增行的 25 个长标识符，在旧仓库当前 master 上
`git grep -F` **25/25 命中** → 补丁所述改动已经落地，文件本身是审查过程的原始快照。

## legacy-reviews/*.diff 未加标注头的原因

`.diff` 是补丁文本，插入任何非补丁行都会破坏 `git apply`。其来源与判定见本文件。
两份的 pre-image blob 已核实存在于旧仓库对象库（`client.go@881dce3`、
`cmd/moleagent-serv/main.go@1c9876e`），即补丁是对**已提交状态**做的审查改动集，
不是随手抓的工作树差异。其新增内容已确认落地（如 `client.go` 的 `closed chan struct{}`
现在 `client/client.go:70`）。保留原件是为留住当轮的完整改动上下文。
