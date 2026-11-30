# 产品验证报告

## 2026-11-30 教师端 0.1.13 同卡复刷与启动画面

Windows 教师端单元测试 143 项、Electron / HTTPS / PostgreSQL 17 集成测试 16 项、正式打包程序测试 2 项和 ACR 读卡进程单元测试 6 项通过。真实集成用例在自动登记成功页等待 550 毫秒后刷同一张测试卡，产生一次结束，校园查询计数从一次变为两次。另一个用例从全新配置启动，验证动画使用 256 像素的 SVG，在窗口管理关闭开关后重启进入管理后台。安装程序和教师端 EXE 各自内嵌的十个图标尺寸已逐帧与新 ICO 比对。目标机 ACR1552U-M1 的实卡长贴、移开和快速复刷仍需现场验证。

## 2026-11-25 教师端 0.1.11 自动重连

在 Windows 上运行真实 Electron、TLS、SQLite 和独立 PostgreSQL 17 实例的集成套件，16 项全部通过。新增用例在标签已提交后切断 TLS 响应，确认本机保留一条待确认请求。随后将服务端时钟推进超过会话期限，在设置页停留并关闭状态悬浮窗。恢复网络后，主进程自动登录一次，核对原提交，待确认归零，数据库中只有一条标签。用例使用独立的测试教师地址以隔离其他用例的服务器登录限流。

客户端单元和组件测试共 142 项通过，覆盖退避、并发、主动退出、清除凭证、覆盖连接、拒绝错误密码及迟到的旧会话响应。覆盖率门禁、类型和格式检查通过。安装与启用条件见[运行说明](operations.md)。

## 2026-11-25 晚间任务网关漏放行修复

现场 API 升级且迁移成功后，启用晚间任务仍陷入待确认。核查确认：初始 `b06fe6e` 的 `deploy/nginx.conf` 仍只放行两个午间任务；晚间配置/执行返回 HTML 404，客户端按未知结果保留意图，查询不到原提交后重放仍被挡。前次 Electron 用例绕过 Nginx，全链路用例没有覆盖新增加载项写路由，所以此前 CI 成功不能证明该路径已验证。这是实现与测试遗漏，不是现场迁移失败。

修复只扩展网关的明确 ID 白名单，不改变教师端持久队列、认证或数据库结构。新增真实 TLS/Nginx 全链路测试遍历内置目录的全部配置/执行路由（未登录必须为 JSON 401），验证晚间启用、原提交查询、原键幂等重放、手动执行及禁用；未知任务与非法操作仍为 404。客户端 27 项协调器测试通过，新增 SQLite 意图在非 JSON 拒绝后保留、修复路由后使用相同请求体和 requestId 恢复的回归。真实 Docker 结果以本修复提交的 Actions `full-chain` 为准。

已修正升级说明：宿主配置是 bind mount，更新镜像不能代替同步配置，原子替换文件后应重建 gateway。已部署 0.1.10 只需修配置和重建网关，再在原教师端查询原提交，不需新安装包、数据迁移或清队列。现场诊断与热修复流程见 [运行说明](operations.md#晚间任务启用后一直提交待确认0110-网关热修复)。

## 2026-11-24 每日 18:15 全部结束（0.1.10）

新增默认禁用的内置任务 `end-all-evening`；服务端北京时间 18:15 结束截止前已提交的全部活动记录（含未知/冲突班级），沿用事务、行锁、持久幂等、当天补执行和正常结束审计。旧库通过 `005-evening-addon` 新增任务，两个午间任务状态与历史保持；新教师端显示全部范围，支持开关与确认手动执行。升级顺序和 Compose 命令见 [运行说明](operations.md#0110-晚间全部结束任务)。

- 服务端单元 44 项通过；真实 PostgreSQL 17 独立数据库的加载项/迁移测试 10 项通过，验证旧库升级、18:15 边界、未知年级、并发/重启、容量失败/补执行、截止后提交保护与手动幂等。
- 服务端覆盖率套件 76 项通过、4 项跳过（本地未配置 SQL Server fixture）；statements 92.40%、branches 88.33%、functions 92.80%、lines 94.38%，门禁通过。
- 客户端单元/组件 135 项通过；statements 91.63%、branches 86.10%、functions 87.28%、lines 92.98%，门禁通过。
- 真实 Electron + HTTPS + PostgreSQL + SQLite 集成 15 项通过；新用例经实际 IPC 验证新任务显示、启用、确认执行、禁用及 PG 状态。截图 `test-results/electron/evening-addon.png` 已人工检查。
- 共享包/服务端/集成客户端构建、TypeScript、Prettier 和 diff 检查通过。本机未提供 Docker CLI，Docker 全链路/SQL Server fixture、Windows 正式打包/发布版测试由本次提交的 CI 继续执行，结果以该提交 Actions 及 0.1.10 Release 为准，不借用旧版通过结果。

学校生产服务端未在本次操作中自动部署；目标机器安装升级、真实学校 SQL Server/卡和代码签名仍需现场验收。定时边界以可控时钟测试真实调度/数据库行为，没有等待现场实际 18:15。

## 2026-11-13 三窗口教师端审查合并与发布验证（本轮）

审查并准备合入 `origin/feature/three-window-split`（`1ff57ee5e42348c08c6462149da6f595371d46ae`）。分支新增管理后台、专用刷卡窗口和状态悬浮窗；逐项检查刷卡门控、异卡重预览/同卡确认、窗口关闭撤销、IPC 角色权限、多显示器状态、原卡号生命周期、配置覆盖、并发幂等、断线恢复和回归测试。合并无代码冲突。审查修复两处确定问题：刷卡窗口重新打开后清除主窗口遗留的“刷卡窗口已关闭”提示；三窗口 Electron 集成首测补齐登录前置。正式文档、决策表、测试矩阵和四张图同步删除结束页旧的 5 秒自动确认规则，统一记录 10 秒无操作取消、同卡确认、异卡重预览。

| 检查 | 本轮实际结果 |
| --- | --- |
| Git/分支 | 已 `fetch --prune`；除远端 `feature/three-window-split` 外无新的未合入提交；根目录既有删除、`aaaaaa.txt` 和 `no-planned/` 未跟踪内容保留，未纳入本轮提交；其他 worktree 未改动 |
| 静态与构建 | `build:shared`、TypeScript、Prettier、Rust fmt 通过；格式化后 `format:check` 全部通过；三窗口客户端 integration build 通过 |
| 服务端单元 | 26/26 通过 |
| 客户端单元 | 119/119，10 个文件通过 |
| 覆盖率门禁 | 服务端 48/52（4 个真实 SQL Server/provider 条件用例跳过）: statements 92.07%、branches 88.54%、functions 92.68%、lines 93.86%；客户端 119/119: statements 92.15%、branches 86.28%、functions 87.18%、lines 93.27% |
| 独立服务端集成 | 22/26 通过，4 个需外部 SQL Server/provider 条件的用例按配置跳过；真实 PostgreSQL、迁移、并发、日志和配置覆盖已执行 |
| Rust 读卡进程 | workspace 12/12 通过（手动输入、串口、ACR1552U） |
| 真实 Electron | 13/13 通过，含三窗口启停/不可关闭、IPC 白名单、TLS pin、SQLite 跨重启、自动登录、配置覆盖、读卡进程切换、局部更新和正式流程 |
| Docker 全链路 | 首次运行暴露空闲行测试定位器的严格模式错误，已改为 `data-status=free` 状态断言并完整重跑；客户端 5/5、服务端 31/31 通过，真实 PostgreSQL、网关、日志归集、并发、重启、故障恢复、卷持久化均执行 |
| Windows 发布包 | `record-only/release/three-window-merge/cyez-library-0.1.8-x64-setup.exe`，119693962 字节，SHA-256 `ebe39c6dd3fa5af3172a45fd0f590eebf67e43b311b36543f9e139e41db060dc`；发布包测试 2/2 通过，包含三个 Rust 读卡进程且开发入口关闭 |

本轮未使用学校真实 Concard、实物 ACR1552U 或现场学生卡；TBD-02/03/04/05/06 的真实资料、硬件、证书和签名验收仍需外部输入。训练对话通知已成功发送，未等待训练结束；本次一次性自动任务完成后应删除，不再重复运行。

## 2026-11-12 同卡确认与 ACR1552U 配置分支审查合并

本轮基于 main `13deff2`，审查并合入本地已提交分支 `codex/acr1552-uid-options`（83320bb）及远端 `feat/rescan-confirm`（9bc5ee5）。ACR 分支合并为 `cb27e76`；文档冲突保留 UID 字节顺序/PC/SC 配置和主线批量导入待确认立即停止规则。已有根目录删除和未跟踪材料不纳入提交，其他 worktree 保持原样。

审查修复：同卡关联改用学生哈希，原 UID 在单次刷卡处理后清空；二次刷卡确认须在线且已登录，取消、离开流程、登出或覆盖连接立即失效；拒绝的并发刷卡不解除正在进行的扫描锁；导航/会话变化后的迟到预览不能重开流程。表单复用原提交保护，断线、释放弹窗、超时或连续确认均不能绕过。renderer 只响应当前 previewId，已取消预览的确认不能提交新流程。修复 ACR 示例文字与既有图标规范检查的冲突。

| 检查 | 本轮实际结果 |
| --- | --- |
| 静态/依赖 | Yarn 4 immutable 安装、TypeScript、全工程 Prettier、Rust fmt、图源一致性通过；锁定依赖未变 |
| 客户端单元/组件 | 100 项通过；statements 90.82%、branches 85.48%、functions 88.18%、lines 91.71%，覆盖门禁通过；新增取消/离线/认证丢失/弹窗/重复提交/迟到响应及旧预览确认回归 |
| 服务端单元 | 26 项通过，包含 UID 正反序无符号十进制映射；本轮没有重跑原服务端覆盖率套件，完整 CI 另行执行 |
| Rust | Windows 三读卡进程共 12 项通过；ACR 6 项包含字节序、协议、共享方式和严格参数校验；Linux 串口 PTY 留给 Linux CI |
| 真实 Electron | 12 项通过，实际 TLS、PostgreSQL、SQLite、自动登录、局部更新与配置覆盖；新增二刷登记/结束，暂停结束倒计时后用二刷确认，并核对 preview 查询计数不增加 |
| Docker 全链路 | 新隔离项目 `cyez-fc-mwd6e407-a29ea9`，API/PostgreSQL/gateway 镜像构建成功；真实 Electron 5 项、服务端 31 项全部通过，无跳过；含并发、持久幂等、API/DB 故障、日志归集与命名卷恢复；运行后清理本次栈及卷 |
| Windows 正式发布 | NSIS 构建通过，正式 exe 2 项通过；三个 Rust 读卡进程随包分发，ACR 新控件可操作，开发注入入口不可用 |

本机安装包：`record-only/release/rescan-acr-merge/cyez-library-0.1.8-x64-setup.exe`，119688854 字节，SHA-256 `8a5b2c4f58ceb762a17dfb718f05dbf0ae83bc086e33219f061ced79730506cb`，未签名。旧包保留。

学校真实 Concard、实物 ACR1552U 与两张学生卡的映射及目标机器安装升级仍待现场验收；不将测试 provider 或本机包启动结果当成这些验收。远端 CI 结果以本轮最终合并提交的 Actions 为准。ACR 独立分支的历史验证记录仍保留，当前合并结果以上表为准。

## 2026-11-12 再次审查合并与真实 Docker 全链路验证

本轮同步并审查 `feat/bulk-device-import`（822d844）和 `test`（bea1dd3），保留 main 上次的审计权限、日志游标、容量复检、卷初始化和 nginx 动态 DNS 修复。批量导入先合并为 2685a69；新增标签的旧轮询覆盖、待确认提交误报失败并继续发送、无效标签 UUID 未提前校验均已修复并加入行为回归。导入遇到待确认会停止后续发送，明确区分成功、失败、待确认与未发送。

测试分支的审查修正包括：新运行拒绝覆盖旧目录/数据库；限定项目、命名卷和路径，隔离宿主 Compose 环境变量；不自动探测/重启宿主 PostgreSQL；诊断移除子进程环境口令；使用当前 init-volumes 和 secrets 权限；数据库结果改用 Sequelize 读取；显式确定服务端文件顺序；API 重建时保持 gateway 不动；结束操作幂等用例实际重启 API 后验证。原 Compose 专用用例由自动建栈的套件替代，上次的安全端口选择保留。修正测试矩阵中 DB 停机仍可结束等错误描述。

| 检查 | 本机实际结果 |
| --- | --- |
| 静态/依赖 | TypeScript、全仓 Prettier、图源一致性、Rust fmt 通过；依赖版本与锁文件未变 |
| 客户端单元/组件 | 86 项通过；statements 89.90%、branches 84.02%、functions 87.73%、lines 91.01%，门禁通过 |
| 服务端单元/集成 | 52 项通过，真实 PostgreSQL 与独立合成资料 SQL Server TLS fixture；statements 95.57%、branches 90.48%、functions 95.60%、lines 97.18%，门禁通过 |
| Rust | Windows 三个读卡进程共 10 项通过；Linux PTY 用例由 Linux CI 执行，未计入本机结果 |
| 编排单元 | 8 项通过，包含路径/项目/卷隔离、拒绝覆盖已有 run、宿主环境变量隔离与诊断口令清除 |
| 原有 Electron | 11 项通过，真实 TLS/SQLite/PG/SQL Server，覆盖局部刷新保留滚动和编辑草稿、自动登录、读卡配置和校园配置单向覆盖 |
| Docker 完整链路 | `CYEZ_DOCKER_WSL=1 corepack yarn test:full-chain --suite=all`；全新项目 `cyez-fc-mwd46qd7-8ce948`，三个镜像构建并通过 init-volumes/migrate，真实 Electron 5 项与服务端 31 项全部通过、无跳过 |
| Docker 场景 | 首刷建缓存、再刷刷新、provider 拒绝/故障、设备/标签/并发/批量结束、历史只读、实际 TLS/pin、网络/端口/权限隔离、API 重启和改密、DB 停机恢复、三类日志归集、down/up 卷持久性；新增 JSON 批量导入通过真实 UI 验证成功与重复编号失败 |
| Windows 发布 | NSIS 构建与正式 exe 2 项通过；`release/merge-20261112/cyez-library-0.1.8-x64-setup.exe`，119686688 字节，SHA-256 `bf247119709256cf9b0ee10831358a475a9d65e6503a5115a62b354c27962d2e`，未签名；旧包保留 |

首次联调揭示自动选中设备后按钮名称变化导致旧定位超时，已改为读取选中状态；随后服务端测试的一条旧断言把无效 JSON 认作 503，按当前契约修正为 422/INPUT_INVALID。最终以新空库完整复跑通过，没有自动重试或放宽产品约束。测试栈的容器、网络与卷用后单独清理，原有集成部署及 SQL/PG fixture 保留；根目录已有删除及未跟踪材料不纳入提交。

本轮未运行 Docker-free 的本机 PostgreSQL/nginx 预检分支，不将历史记录视为本轮验证。学校真实数据源、实物卡和目标安装升级/签名验收仍需外部条件；未连接学校数据库。远端 CI 结果以本次合并提交的 Actions 为准。


## 2026-11-10 审查修复分支合并验证

审查 `fix/record-only-audit-remediation` 的 `7f69f2d`（39 个文件），合入现有主分支前保留校园数据源保存错误码、阶段日志、审计 INSERT-only 修复及 Electron 安全测试端口。修复错误处理冲突和重复文案。审查发现并修正以下问题：

- 新日志 ID 公式破坏旧版本去重；在真实 PG 预置旧版已提交日志、模拟游标 ACK 丢失，修复前重复计数，修复后 generation 0 保持旧公式。
- 校园查询后移除了容量复查；真实 PG 测试让空间在 provider 返回时跌破保留线，修复前仍写入缓存并返回 200，修复后拒绝且缓存/审计不变。
- NTFS 文件 ID 超出 JS 安全整数，分支误判有效游标损坏并反复归集；改用 bigint stat 和字符串 inode，Windows 文件系统及 PG 重放测试通过。
- 损坏游标重置先移走原文件且未持久选择新代号；改为保留原文副本、先写入新代号再归集，新增数据库中断后重新创建归集器的恢复验证。

| 检查 | 实际结果 |
| ---- | -------- |
| 服务端 | 52 项 / 9 文件通过，真实 PostgreSQL、隔离 SQL Server TLS、受限 runtime；覆盖率 statements 95.57%、branches 90.48%、functions 95.60%、lines 97.18%，门禁通过 |
| 客户端 | 80 项 / 9 文件通过；覆盖率 statements 90.19%、branches 85.22%、functions 87.39%、lines 90.99%，门禁通过 |
| Rust 与静态 | Windows Rust 10 项通过，三个 release 读卡进程重建；TypeScript、Prettier、Rust fmt、图源一致性及客户端集成/正式构建通过。Linux 伪终端留给本次 CI 验证 |
| 真实 Electron | 常规 11 项通过；默认未启用的 Compose 用例随后在全新隔离栈单独执行，1 项通过，覆盖 HTTPS 登记、结束和只读历史 |
| Docker | API、PG、gateway 镜像构建通过，ID 前缀分别 `52ea096b0916`、`402e5ea593d5`、`e561d38e8d99`；隔离 Linux 文件系统、全新命名卷启动成功，init-volumes/migrate 正常退出，API/DB healthy，服务按 1000/999/101 非 root UID 运行，三类日志实际归集 |
| API 重建 | 在测试网络占用旧地址，API 前端 IP 从 `172.23.0.2` 变为 `172.23.0.4`；gateway 容器 ID 不变，实际 TLS readiness、重新登录与之前已结束历史查询通过 |
| 正式包 | NSIS 构建与解包正式版 2 项通过；`release/audit-merge/cyez-library-0.1.8-x64-setup.exe`，119669060 字节，SHA-256 `fc0413abac65310b8543765ccf747752c23f919f5131027e04f00cf896cee704`，未签名，未覆盖旧包 |

测试未使用学校数据库或实物读卡器；目标安装升级、实卡和学校数据源验收继续保留。Docker 使用唯一测试项目和卷，未改动现有集成部署；测试资源用后单独清理。原有根目录文档删除及未跟踪材料继续保留。远端构建、Linux 伪终端和发布结果以本次合并提交对应的 Actions 为准。
## 2026-11-10 全链路集成测试补充

新增 Docker 全链路集成测试（`tests/full-chain/`、`scripts/full-chain.ts` 与 `full-chain` CI 作业，场景矩阵见[测试设计](testing.md#全链路集成测试docker)）。测试只新增/替换测试文件，未修改产品代码：真实 Nginx gateway/API/PostgreSQL/log-ingest、真实 TLS 与叶证书 pin、真实 Electron 集成构建和测试 campus provider 一起运行；原手工启动 Compose 堆栈的 `tests/client/integration/compose.test.ts` 已由自动化全链路套件取代并删除。每次运行使用独立项目名、命名卷前缀、端口、镜像标签与 secrets，默认结束后删除。另提供不依赖 Docker 的本地预检（真实 PostgreSQL + 真实 nginx + 本地 API/log-ingest，容器网络与端口隔离用例显式跳过），用于没有 Docker Engine 的开发环境。

| 检查 | 实际结果 |
| --- | --- |
| 类型与格式 | `corepack yarn typecheck` 通过；新增文件 `prettier --check` 通过。当前工作区为 Windows CRLF 检出，仓库级 `format:check` 对既有文件报行尾差异；对 HEAD 内容复验 Prettier 通过 |
| harness 单元 | `corepack yarn test:unit:full-chain` 6 项通过：Compose JSON 两种格式、命令/项目名/env-file 参数、失败诊断、Docker/Compose 可用性提示、隔离 env/secrets/端口/镜像标签、连接文件校验与口令脱敏、等待器超时 |
| 本地全链路（无 Docker）服务端 | 真实 PostgreSQL 15 + 真实 `deploy/nginx.conf` + 真实 API/log-ingest：28 项通过、3 项容器隔离用例跳过（宿主机发布端口、网络成员、只读/cap/无 Docker socket，仅 Docker 模式执行）。覆盖空缓存首次刷卡、拒绝/故障、设备与标签、登记/结束/只读历史、双客户端并发、批量结束、API 重启幂等、共享改密、DB 停机恢复、down/up 持久性、api/gateway/db 日志归集去重、原始卡号不落库 |
| 本地全链路 Electron | 真实 Electron 44 → TLS gateway → API → PostgreSQL：4 项通过。覆盖空缓存首刷与只读历史、重复刷卡刷新后历史显示最新资料、未授权卡不建缓存、两个教师端共享账号跨端结束、API 重启后重新认证且历史保留 |
| 组合链路 | `--suite=all` 一次运行：Electron 4 项、服务端 28 项通过、3 项按模式跳过；结束后本地数据库与进程清理完成 |
| Compose 配置 | 使用独立 Compose v2.29.7 对 `compose.yaml + tests/full-chain/compose.full-chain.yaml` 执行 `config`：5 个服务、3 个独立镜像标签、secrets 绝对路径位于 `runtime/full-chain/<runId>/secrets`、测试 provider 只读挂载 `/full-chain-adapters`，解析通过 |
| 既有测试回归 | 服务端单元 19 项通过；客户端单元 61 项通过、3 项失败均为 Linux 上缺少 Windows `cyez-reader-mock.exe` 的读卡子进程用例（Windows 作业覆盖，非本次改动）；类型检查通过 |
| 本地模式复跑 | 合并运行共执行 3 次：2 次全部通过；1 次在 API 重启相关文件之后出现 1 次不可复现的 `editNotes` 503（读取到服务重启窗口）。随后加固本地 API 重启的端口释放/进程存活检查，复跑通过；Docker 模式的 `compose restart`/`--force-recreate` 另有容器生命周期语义，仍需实跑确认 |
| Docker 实跑 | **本机沙箱没有 Docker Engine，未执行镜像构建与 Compose 启动**。Docker 全链路需在 Windows Docker Desktop（或 WSL Docker Engine，设置 `CYEZ_DOCKER_WSL=1`）执行 `corepack yarn test:full-chain`，结果另行记录 |

已确认不涉及生产代码、生产 Compose、`.env.integration`、`secrets/` 或学校数据；测试 provider、自签证书和测试卡只存在于 `tests/full-chain/` 与一次性的 Compose overlay 中。Docker 模式的容器网络/端口/只读边界和失败诊断仍需目标机器实跑确认；在拿到结果前不把本地预检计为 Docker 验收通过。

## 2026-11-10 全部分支审查与合并

同步远端后，本地分支仅 `main`，远端分支为 `main` 与 `dev/ui`。`dev/ui` 唯一未合入的提交是 `260f6d7`，仅为 domain/client-sdk 构建配置增加协议声明文件映射。审查确认协议包先构建、两个包当前只导入协议主入口、映射不改变运行时导入；没有发现阻塞合并的业务问题。Windows 检出造成的两处 CRLF/Prettier 差异已本地规范化为 LF。保留主分支 `07a6f46` 的新版 UI 集成定位修正，并将此前校园配置权限修复单独提交为 `be2da4f`，随后合并 `dev/ui`。原有根目录文档删除及未跟踪材料不纳入本次提交。

| 检查 | 合并结果的本机实际结果 |
| ---- | -------------------- |
| 静态与构建 | Yarn immutable install、TypeScript、Prettier、图源一致性、共享包、服务端、客户端集成构建通过 |
| 服务端 | 真实 PostgreSQL 与隔离 SQL Server fixture，44 项通过；覆盖率 statements 96.24%、branches 90.59%、functions 97.82%、lines 97.80%，门禁通过 |
| 客户端 | 64 项通过；覆盖率 statements 88.84%、branches 83.94%、functions 86.20%、lines 89.70%，门禁通过 |
| 真实 Electron | 11 项通过，Compose 专用 1 项未启用；真实 TLS/SQLite/PG、校园配置使用真实 SQL Server，涵盖 UI 交互、读卡配置、自动登录、滚动/焦点保留及权限故障恢复 |

本机测试未连接学校数据库，未改动现场部署；目标硬件、学校资料与安装部署验收边界继续保留。远端 CI、Docker 和正式 Windows 打包结果以本次合并提交对应的 Actions 为准，不将旧分支失败或此前发布包结果计为本次通过。

合并提交 `7e4f606` 的 [CI 42755603984](https://github.com/lmyzzzz/cyez-library-management/actions/runs/42755603984) 服务端与 Windows 均成功，包含 Docker 构建/GHCR 发布、Electron 和正式包检查。本机同时构建了 `release/merged-7e4f606/cyez-library-0.1.8-x64-setup.exe`（119670254 字节，SHA-256 `1798d80c8bb47aded4fdf1bd736cd29d13b5f07ab0e783a58a56fcc2bbadaa0f`，未签名）。

本机首次正式包测试 1 项通过、1 项失败：操作系统将 `listen(0)` 分配到 6000，真实 exe 诊断确认 `net::ERR_UNSAFE_PORT`；本机动态 TCP 端口从 1024 起。随后只调整测试设施，让所有 Electron HTTPS fixture 在 49152–65535 内直接绑定并有限次处理占用。同一个 exe 的正式包测试 2 项通过。与正式包检查重叠运行的一次集成检查出现登记门控失败（10 通过、1 失败、1 跳过），原因未单独定论；按套件顺序单独重跑后 11 项全部通过、Compose 专用 1 项仍未启用。未启用自动测试重试，未放宽证书校验或改动产品代码；TypeScript、Prettier 复验通过。后续测试设施提交的远端结果应另查其 Actions。

## 2026-11-09 校园数据源配置保存权限修复

在正式 schema/role 迁移创建的受限 PostgreSQL runtime 账号下，修复前实际复现：SQL Server TLS 登录和固定三列 `TOP (0)` 探测成功，但配置请求经 HTTPS 返回 503；Sequelize 审计 `INSERT … RETURNING` 触发 PostgreSQL `42501`。审计插入增加 `returning: false` 后成功，保持 `audit_events` 仅 INSERT 权限，不增加审计读取权限或业务迁移。保存失败返回 `PROVIDER_CONFIGURATION_SAVE_FAILED`，与探测失败的 `PROVIDER_CONFIGURATION_INVALID` 分开；日志仅记录固定阶段码。

| 检查 | 本次实际结果 |
| ---- | ------------ |
| 真实权限回归 | 定向 7 项通过；生产模式 HTTPS → Fastify → 真实 SQL Server TLS → 受限 PostgreSQL，覆盖首次/重复覆盖、刷卡、重启、实际撤销配置 UPDATE/审计 INSERT 后回滚与旧配置继续有效 |
| 服务端覆盖率 | 44 项 / 9 文件通过；statements 96.24%、branches 90.59%、functions 97.82%、lines 97.80% |
| 客户端覆盖率 | 64 项 / 9 文件通过；statements 88.84%、branches 83.94%、functions 86.20%、lines 89.70% |
| 真实 Electron | 11 项通过，Compose 专用 1 项未启用；校园配置使用真实 SQL Server 和受限 PG，验证具体失败提示、输入清空、刷新无回填/重发、权限恢复后成功及客户端文件无配置账号/密码 |
| 静态与构建 | Yarn immutable install、TypeScript、Prettier、shared/server、客户端集成及生产构建通过；Docker API 镜像 `cyez-record-only:provider-runtime-fix` 构建成功，ID 前缀 `607e3d698f6e` |
| Windows 发布 | 0.1.8 NSIS 构建与解包正式版测试 2 项通过；`release/0.1.8/cyez-library-0.1.8-x64-setup.exe`，SHA-256 `ab49e5553ba2f1ccd91da0bc49258cfe373452161500ce9c543f41ce29496561`，未签名 |

HTTPS 回归使用 Node HTTPS 代理，不是 Nginx。SQL Server 是隔离合成资料 fixture；未连接或修改学校数据库和现场部署。Nginx access 日志不记录请求路径，不能据此认定现场所有 422/503 均属于本问题。现场仍需升级 `api` 和 `log-ingest` 后重新提交完整配置并刷实卡确认，步骤见 [校园数据源接入](campus-sqlserver.md)。真实学校资料、硬件和目标安装部署的未完成验收继续保留。

## 2026-11-08 dev/ui 合并验证

将 `dev/ui` 的 5 个 UI 提交（截至 `0156713`）快进合入 `main`。集成测试更新为新版登记标题、带设备编号的选择按钮、设备操作菜单和读卡进程标题；通知按可访问的 alert 定位，仍验证成功刷卡清除旧通知、新通知不改变全屏边界。产品代码沿用分支实现。

| 检查 | 本次实际结果 |
| ---- | ------------ |
| 静态检查 | Yarn immutable install、TypeScript、Prettier、共享包与客户端集成/生产构建通过 |
| 客户端单元/覆盖率 | 64 项通过；statements 88.84%、branches 83.94%、functions 86.20%、lines 89.70%，门禁通过 |
| 真实 Electron | 使用真实 PostgreSQL、TLS、SQLite 的完整套件 11 项通过；包含全屏登记/结束、800×650 窄窗口、自动更新保留滚动/焦点/草稿、自动登录及读卡配置；Compose 专用 1 项未启用，更新了操作定位但本轮未执行 |
| 正式包 | Windows NSIS 构建及解包正式版检查 2 项通过；构建产物在 `release/ui-merge/cyez-library-0.1.7-x64-setup.exe`，SHA-256 `4998d67092755207ce53a06227a52e33173ae4ba917528d1030d350d55a3e86d`，未签名；分支版本号保持 0.1.7，旧版归档未覆盖 |

本轮没有改动服务端或读卡进程实现，未在本机重跑服务端/Docker 或实卡验收；此前尚需外部输入的验收项继续保留。

## 2026-11-06 教师端 0.1.4 手动输入发布

正式包加入可选“手动输入”读卡进程，窗口标题和设置项均使用该名称；内部 `kind:"mock"` 保持配置兼容。正式环境只对显式选择的内置进程接受 mock 握手，UID 作为普通读卡来源提交，仍须由服务端查询校园数据源确认。测试卡按钮、注入刷卡 IPC、诊断面板和 DevTools 保持禁用。手动输入不构成实物读卡器验收。

| 检查             | 本次实际结果                                                                                                                                                     |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 依赖、静态与格式 | `yarn install --immutable --mode=skip-build`、TypeScript、Prettier、`cargo fmt --check` 通过                                                                     |
| 客户端单元/组件  | 60 项通过；覆盖率 statements 88.96%、branches 84.54%、functions 87.31%、lines 89.76%                                                                             |
| Rust 手动进程    | 3 项测试通过，release 可执行文件已重新构建                                                                                                                       |
| Electron 集成    | 11 项通过，Compose 专用 1 项按默认配置跳过；生产配置下设置页启动手动进程成功，新增重启恢复用例单独复测通过                                                       |
| 正式 exe         | 2 项通过：实际 asar/资源包含三个读卡进程，无测试刷卡入口；实际 `win-unpacked` exe 完成首次配置、TLS 登录、设备管理并启动手动进程                                 |
| Windows 安装包   | `release/cyez-library-0.1.4-x64-setup.exe`，119649986 字节，SHA-256 `b7dad05005003e6d0530705290a2ce303af0036d44142f4b79937377fc7fe67f`，Authenticode `NotSigned` |

本次没有在目标机器执行 NSIS 安装或实物读卡器测试；学校正式 SQL Server 与卡号对照验收仍待完成。发布测试验证进程可启动，`--test-uid` 进程测试验证正式来源标记；原生窗口按钮的端到端点击未自动化。

## 2026-11-05 教师端 0.1.3 发布清理

正式构建在编译阶段移除开发提示、测试卡按钮/IPC、手动 UID 选项和诊断面板；NSIS 资源只包含串口与 ACR1552U 进程。禁用 DevTools 和默认 Electron 菜单，拒绝非 production 客户端配置，运行环境变量不能打开测试功能。保留必要的连接、读卡、容量、断线与待确认提交提示以及持久化脱敏日志。开发使用 `yarn dev` 或显式 `build:client:integration`。

| 检查              | 本次实际结果                                                                                                                                                                                                                                                                       |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 依赖与静态检查    | `yarn install --immutable --mode=skip-build`、TypeScript、Prettier 通过；标准打包随后完成 SQLite 原生依赖重建                                                                                                                                                                      |
| 客户端单元/组件   | 60 项通过；覆盖率 statements 88.96%、branches 84.45%、functions 87.31%、lines 89.77%，门禁通过                                                                                                                                                                                     |
| Electron 集成构建 | 11 项通过；Compose 专用用例在默认套件显式跳过。使用真实 Electron、PostgreSQL、SQLite 和 TLS；本次 SQL 配置用例使用显式替身，未重跑真实 SQL Server fixture                                                                                                                          |
| Compose 专用回归  | 改为启动显式集成构建后单独执行 1 项通过：Electron → HTTPS gateway → API → PostgreSQL 的登记、结束、只读历史；使用现有隔离集成服务及测试资料                                                                                                                                        |
| 正式 exe 验收     | 2 项通过：读取实际 asar/资源清单，无 mock exe、测试动作/文案或应用源码映射；启动实际 `release/win-unpacked/图书馆使用登记.exe`，完成首次配置、TLS 登录与设备显示，验证设置页无诊断/mock、测试 IPC 被拒绝，强行调用 `openDevTools` 仍未打开，默认菜单为空；检查主界面与校园设置截图 |
| Windows 发布构建  | 标准 `corepack yarn package:win` 成功；`release/cyez-library-0.1.3-x64-setup.exe`，SHA-256 `e3e196585f20dd608bc593d8e5c1ff0ecc789583109b17ccc7acfa9a57310f9a`，Authenticode `NotSigned`                                                                                            |

CI 已拆分集成构建业务回归与正式包验收；发布检查入口为 `yarn test:release:client`，输出 `test-results/client-release.xml` 和界面截图。首次 CI 服务端检查通过；Windows 暴露原有集成用例写死 Electron 下载路径的问题，已改用 Playwright 的官方 Electron 解析并在 CI 显式执行 `install-electron`，适配全新机器的按需下载行为。本次未修改服务端业务逻辑，未在本机重跑 Docker 镜像构建或学校 SQL Server/真实读卡器验收。学校连接资料、实卡对照、Windows 签名与目标机器安装升级等待验收项继续保留；以上实际 exe 验证不等于已在另一台机器执行 NSIS 安装或升级。

## 历次验证记录

2026-10-29，Windows 11 / WSL Linux Docker Engine，Node 22、Yarn 4.10.3、PostgreSQL 17。测试仅使用随机凭证、测试证书和集成学生，无生产资料。此报告区分真实基础设施联调与受控替身；不代表目标学校的实机验收。

| 项目                   | 实际结果                                                                                                                                                                                                                                                                |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 不可变依赖、类型、格式 | `yarn install --immutable` 已在 Docker 构建中通过；`yarn typecheck`、`yarn format:check` 通过                                                                                                                                                                           |
| 服务端单元/集成        | 32 项通过；真实 PostgreSQL 随机测试库、Sequelize 事务、迁移、条件唯一约束、并发、幂等、seed、容量状态和日志去重                                                                                                                                                         |
| 服务端覆盖率门禁       | statements 93.43%、branches 89.68%、functions 97.43%、lines 94.84%；`service.ts` 分支 91.11%，通过                                                                                                                                                                      |
| 客户端单元/组件        | 39 项通过；读卡哈希/计时、设置/登记/批量/历史交互、SQLite 重启及边界、协调器恢复、固定目标传输                                                                                                                                                                          |
| 客户端覆盖率门禁       | statements 87.24%、branches 83.24%、functions 85.55%、lines 88.24%；pin/reader/timers 关键分支门禁通过                                                                                                                                                                  |
| 真实 Electron 集成     | 6 项通过、1 项专用 Compose 用例单独通过；Windows main/preload/renderer、cyez-ui、真实 SQLite、OS 加密、实际 TLS 握手，错误 pin/过期/SAN/重定向/HTTP 拒绝，业务闭环和只读历史；另验证 IPC 白名单/schema、实际新窗口拒绝及导航处理器。默认套件中 Compose 专用用例显式跳过 |
| Compose 集成           | 五服务镜像构建、迁移、受控 seed、网关 HTTPS 入口、打包 Electron → gateway → API → PG 的登记/结束/历史闭环通过；DB/API/gateway 重建后 3 名学生和记录保留                                                                                                                 |
| 网络与日志             | 仅 gateway 发布宿主 `127.0.0.1:8443`，API/PG/log-ingest 不发布；gateway、DB、API 来源均实际归集至 `app_logs`；DB 停机 readiness 为 503，恢复为 200                                                                                                                      |
| 受控 seed              | 首次 `inserted:3`，重跑 `inserted:0, unchanged:3`；运行角色不能 seed，迁移角色可 seed                                                                                                                                                                                   |
| 日志归集恢复           | 新增真实 PostgreSQL 测试：连接关闭时 API spool 和 gateway 原文件保留；重连后 240 行分两批接收，游标回退重放不重复入库，未完成的末行不提前 ACK                                                                                                                           |
| Windows 发布构建       | Electron x64 NSIS 包生成于 `release/cyez-library-0.1.0-x64-setup.exe`，本次 SHA-256 为 `3c4bd1bdf6fe75433a94d2665f0b561e9e706475d6f523e92dcfa6b5214615e9`；Authenticode 为 `NotSigned`                                                                                  |

同源 SQLite 待确认命令跨 Electron 重启后按原键查询/重试、异源意图不重放，已在完整 6 项真实 Electron 套件复测通过。GitHub Actions [run 40903786625](https://github.com/lmyzzzz/cyez-library-management/actions/runs/40903786625) 的 Linux 服务端和 Windows 客户端 job 均通过；远端 Windows 用解包发布应用完成 39 项单元/组件测试、6 项 Electron 集成测试及 NSIS 构建，专用 Compose 用例按设计跳过，本机已单独执行。远端上传 `server-coverage`（含镜像内容 ID、提交号和工具链版本）与 `windows-client-results`（含安装包）制品。测试中 fake campus provider、集成测试卡和测试证书明确只允许开发/集成配置；不能据此判定真实校园系统已接通。

未完成的真实验收：TBD-01 校方最终字段/显示白名单；TBD-02 真实校园 API 协议、凭证、限额及 HTTPS 联调；TBD-03 真实读卡器型号、驱动/设备传输、发行方、规范 UID 对照样本和实机扫描（Wiegand-34 中间 4 字节 UID 及 IPC v1 已确定）；TBD-04 目标 Linux/网络/IP SAN 证书与指纹发放、目标磁盘容量标定；TBD-05 保留期和产品外清理规则；TBD-06 Windows 签名材料、安装/卸载/升级与目标 DPI/无障碍；TBD-07 真实合法学生来源及受控预置。NEXT-01 跨卡/换盐身份迁移继续延期。

测试矩阵中仍未完成的高风险实测包括真实校园 provider 故障与限额、真实读卡器输入、目标环境磁盘写满/长时间日志积压及追赶时间、目标 Windows 安装升级与目标 Linux 部署。当前构建可供集成验证，不可称为生产验收完成。

## 2026-10-30 独立读卡进程增量验证

此增量以用户新增要求为准，移除 JavaScript 硬件模块加载，交付[进程协议 v1](reader-process.md)、Electron 管道适配器、Rust Windows UID 输入窗口及打包资源。未连接真实硬件，未修改校园 API 适配边界。

| 项目               | 实际结果                                                                                                                                                                                                             |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rust               | Rust 1.94.0 / Cargo.lock；fmt、3 项单元测试及 Windows release 构建通过；Wiegand-34 奇偶位、32 位 UID、shutdown/EOF 校验                                                                                              |
| 实际子进程         | 8 项客户端进程测试通过：真实 Rust 握手/scan/前导零/生产拒绝 mock/正常关闭重启；独立故障进程验证分帧/多行/CRLF、错误协议/长度/顺序、重复握手、缺少 exe、超时、强制退出和 UID buffer 清理                              |
| 原生窗口手测       | Node 以隐藏控制台方式启动，Rust 窗口可见；输入 `00AbCd01` 后点击 Send scan，Node 实际收到 `{"type":"scan","uidHex":"00abcd01"}`，窗口显示 Scan sent 并清空输入。修复了初始隐藏窗口问题后复验通过                     |
| 客户端覆盖率       | 47 项单元/组件测试通过；statements 88.22%、branches 83.51%、functions 86.31%、lines 89.24%；门禁通过                                                                                                                 |
| 服务端回归         | 32 项通过，真实 PostgreSQL；statements 93.43%、branches 89.68%、functions 97.43%、lines 94.84%；门禁通过                                                                                                             |
| Electron           | 未打包入口的 Rust 自动启动检查通过；随后打包 exe 的完整 6 项 Electron/TLS/SQLite/IPC 测试通过，确认资源目录 mock 握手。Compose 专用用例默认显式跳过，已另行启用并通过登记/结束/历史闭环                              |
| 锁定依赖及静态检查 | Yarn immutable install、TypeScript、Prettier、Rust fmt、SVG/draw.io 生成一致性通过；更新图已渲染检查                                                                                                                 |
| Docker 重建        | 首次直连下载 Yarn 超时；使用本机既有代理重试后成功，镜像 `cyez-record-only:reader-ipc`，ID 前缀 `f4626aa9d87e`；构建上下文 1.403 MB，未包含 Rust target                                                              |
| Windows 制品       | `release/cyez-library-0.1.0-x64-setup.exe`，119453763 字节；SHA-256 `29dae3f58ea85e5de65956c3628c386ba928703c33ae2f1dc58116725dc9e7e1`；仍为 NotSigned。包内 `resources/readers/cyez-reader-mock.exe` 为 228864 字节 |

CI 已新增 Rust fmt/test/release 构建步骤；客户端自动化需先构建 Rust exe。真实 Electron 业务操作仍使用显式测试卡，Rust 手动窗口到管道另行实际验证；未将两种验证合称真实硬件端到端验收。上述旧报告的已验证容器重建、日志积压和容量行为未因本轮新增读卡代码重新扩大声明。其余 TBD 与 NEXT-01 继续保留。

## 2026-10-31 学生资料缓存修订验证

校园 API 成功即允许登记；本地学生行仅用于设备列表与历史查询。每次新刷卡先查询 provider，再事务性新增或覆盖缓存。重复提交同一个 scanId 是幂等重试，不重复查询。API 明确拒绝、故障或资料字段无效时不使用旧缓存生成可提交预览。旧 `isEnabled`/`seedDigest` 字段不再参与授权；原 TBD-07 生产预置要求已撤回。

| 项目             | 本轮实际结果                                                                                                                                                                                                                                                                                                                                                 |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 无 seed 实库验证 | 新建独立 PostgreSQL 库，依次执行 `001`、`002` 迁移；确认旧列从非空改为可空。未写入固定盐指纹时 API 拒绝启动，迁移初始化后重复执行不改变指纹，换盐被拒绝；学生表为空时 API 成功刷卡插入缓存并登记，第二次刷卡覆盖所有字段，原旧库 `isEnabled=false` 不阻止成功查询；拒绝、故障和字段不完整都不覆盖缓存，设备列表与历史读取不调用 provider，故障期间可手动结束 |
| 服务端           | 真实 PostgreSQL 33 项通过；statements 92.99%、branches 89.83%、functions 96.87%、lines 94.44%；`service.ts` 分支 91.89%，覆盖率门禁通过                                                                                                                                                                                                                      |
| 客户端           | 47 项单元/组件测试通过；statements 88.22%、branches 83.51%、functions 86.31%、lines 89.11%；真实 Electron 集成 6 项通过，测试库不执行学生 seed，首次刷卡从空缓存开始；显式 Compose 用例另行通过                                                                                                                                                              |
| 集成部署         | Docker API 镜像重建并通过迁移；DB、API、gateway 与 log-ingest 正常，API/DB healthy，现有命名卷保留。打包 Electron 经 HTTPS gateway → API → PostgreSQL 的登记/结束/只读历史用例通过；另以受信任测试证书和运行账号经真实 HTTPS 网关刷随机未缓存 UID，首次返回版本 1，再次刷卡返回版本 2，验证运行账号首次插入权限                                              |
| Rust 与发布      | Rust mock 3 项测试通过；Windows x64 NSIS 安装包重新生成，SHA-256 `cb94ce8c7740527feb73d50ec6fd572525469628981d2cb591832242e7ee2291`，Authenticode `NotSigned`                                                                                                                                                                                                |
| 静态校验         | TypeScript、Prettier、图源/SVG 一致性通过；Docker 构建中的 Yarn `--immutable` 通过                                                                                                                                                                                                                                                                           |

测试仍使用开发/集成 FakeProvider、测试证书与测试 UID。TBD-01/02 的真实学生字段、校园 API 协议、拒绝语义和 HTTPS 联调，TBD-03 真实读卡器，TBD-04 目标部署与容量，TBD-05 保留期，TBD-06 签名/目标 Windows 验收尚待外部输入；真实校园 API 故障/限额、目标磁盘写满与长时间日志积压仍未实测。NEXT-01 跨卡/换盐身份迁移继续延期。此前报告的 TBD-07 行仅保留历史记录，不再构成未完成验收项。

首次推送的 [CI run 41149731844](https://github.com/lmyzzzz/cyez-library-management/actions/runs/41149731844) 中服务端通过，Windows 普通单元测试通过，但覆盖率阶段有 3 项 SQLite/协调器测试触发 Vitest 默认 5 秒超时，后续打包步骤被跳过。随后将客户端测试文件改为串行执行、单项超时设为 20 秒；不启用重试或调低覆盖率阈值。本机重新运行 47 项覆盖率测试全部通过；远端后续运行结果应独立查看，不把首次失败计为成功。

## 2026-11-03 自动局部更新与橙色主题验证

沿用每 3 秒轮询与 React 稳定行 ID 更新数据，自动轮询及回到前台不再进入主动刷新加载态；每秒计时更新限制在时长单元格。连接表单不再因状态中的证书指纹变化重新挂载。主题采用 `#FFA924` 主色、`#FFA647` 悬停色，搭配暖白和浅橙背景及深色按钮文字。

| 项目                    | 本轮实际结果                                                                                                                                                                                                                               |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 客户端单元/组件与覆盖率 | 50 项通过；statements 88.75%、branches 83.4%、functions 87.06%、lines 89.45%；门禁通过。新增多次轮询保留行节点、滚动、勾选、焦点、草稿、选区与文本框尺寸，以及连接表单状态更新、空态无骨架闪烁回归测试；空态回归在旧实现下失败、修复后通过 |
| 真实 Electron 集成      | 完整套件 7 项通过，1 项 Compose 专用用例显式跳过。新增实际 PostgreSQL 两次更新设备资料后自动显示最新值，同时保留真实滚动位置、搜索焦点和未保存设备备注的测试；现有 TLS、SQLite 重启、IPC 与业务闭环测试通过                                |
| Windows 发布验证        | NSIS 安装包重新生成，SHA-256 `b001a3a0611d06c0406a8b5d49f035c527c59e7cf29d6537849d2c52951749eb`；使用本次解包 exe 单独重跑自动局部更新用例，1 项通过。未进行目标 Windows 安装/升级验收                                                     |
| 静态与视觉检查          | TypeScript、Prettier、客户端构建通过；已检查真实 Electron 的新主题截图 `test-results/electron/amber-devices.png`，按钮、导航、表格及状态文字可读                                                                                           |

本轮仅修改教师端和对应文档、测试；未重新执行本机服务端套件、Compose 专用业务用例或 Docker 构建，其既有结果保留在前述报告中。真实校园 API、读卡器、目标部署、签名及其他外部验收边界未改变。

## 2026-11-03 串口读卡与自动登录增量验证

新增独立 Rust `cyez-reader-serial` 进程，内置串口和外部读卡进程可在设置页整份覆盖选择。串口按 LF/CRLF 每行读取一个 8 位十六进制 UID，严格保留前导零；端口、比特率、数据位、校验位、停止位和流控由教师界面提交。生产禁用 mock，允许以“读卡进程未配置”状态启动设置页。连接和读卡配置不回填到设置表单；临时登录输入提交后清空。自动登录仅在显式保存密码且 OS 加密可用时启用，并核对原服务器来源。

| 项目               | 本轮实际结果                                                                                                                                                                                                                                                                                                               |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rust 串口进程      | Windows Rust 1.94 `cargo test --locked` 的 3 项参数、UID、控制消息测试通过，release exe 已构建。WSL/Linux `serialport::TTYPort::pair()` 伪终端 2 项实际进程测试通过：分片字节流、连续两行、CRLF、前导零、正常关闭与格式错误拒绝                                                                                            |
| 客户端单元与覆盖率 | 54 项通过；statements 89.02%、branches 84.12%、functions 86.73%、lines 89.76%，覆盖率门禁通过；含自动登录限制、启动恢复、退出禁用、读卡参数验证与设置表单无回填                                                                                                                                                            |
| 真实 Electron 集成 | Windows 打包应用 9 项通过，Compose 专用 1 项按默认设置跳过；使用随机测试 PostgreSQL、TLS、SQLite 与实际 Electron，新增自动登录跨重启、串口枚举、无效端口切换失败恢复原 mock 进程、本地读卡配置覆盖及生产客户端不预设读卡进程时可打开设置且禁止 mock 的验证                                                                 |
| 构建与静态校验     | Yarn immutable install、TypeScript、Prettier、Cargo fmt、共享包及客户端构建通过；NSIS 安装包含 `resources/readers/cyez-reader-serial.exe`（284672 字节），SHA-256 `900217b326c30440ae2f6c34d393884c3df656d0f0b2b1fabb17c1b6ab8d26e9`；仍未签名。已检查真实 Electron 设置页截图 `test-results/electron/serial-settings.png` |

本轮没有真实 Windows 串口读卡器与校园系统，因此实物端口、具体设备串口参数、卡号行编码对照及校园 API 联调仍需 TBD-02/03 输入；Linux 伪终端和开发 mock 不构成目标硬件验收。服务端业务代码、Docker 镜像与 Compose 专用用例本轮未改或重跑；其既有结果见上文。

## 2026-11-03 串口卡号进制配置增量验证

设置页新增固定 8 位十六进制、可变宽度十六进制、十进制、八进制和二进制选项；Rust 串口进程将每行无符号 32 位数转换为统一的 8 位小写十六进制 UID。旧配置缺少 `format` 字段时默认固定 8 位十六进制。接口约束和配置示例见[读卡进程协议](reader-process.md)。

| 项目                | 本轮实际结果                                                                                                                                                                                                      |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rust 单元与串口集成 | Windows Rust 1.94.0 单元 3 项通过；WSL Linux 单元 3 项和实际伪终端 3 项通过。覆盖前导零、各进制最大 32 位值、溢出、非法字符、CRLF、多行输入、错误帧退出与正常关闭                                                 |
| 客户端              | TypeScript、Prettier、Cargo fmt 通过；单元/组件 54 项通过，覆盖率 statements 89.04%、branches 84.12%、functions 86.77%、lines 89.78%，门禁通过；格式参数从界面到配置校验、进程启动参数的测试通过                  |
| 发布与真实 Electron | Windows release 串口 exe、教师端构建和 NSIS 包生成；解包发布版 Electron 集成 9 项通过，Compose 专用 1 项按默认设置跳过。安装包 SHA-256 `83ef97351ffacebd9d8134944bc832246d958825a01d9f4e3a057c0fd8336ad6`，未签名 |

本轮仍未取得真实串口读卡器及其卡号对照样本，因此各进制对实际硬件输出的匹配、Windows 实体串口和校园 API 查询未完成验收。服务端与 Docker 代码未变，本轮未重跑服务端和 Compose 测试。

## 2026-11-04 刷卡流程全屏界面验证

刷卡登记与刷卡结束改为占满教师端窗口内容区的聚焦页面，保留窗口控制，隐藏侧栏与普通页面头部；手动结束和批量结束仍使用原有对话框。登记页采用备注和设备选择并排布局，窄窗口纵向排列，操作栏保持可见。

| 项目            | 本轮实际结果                                                                                                                                                                                                                                                                    |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 客户端单元/组件 | 54 项通过；覆盖率 statements 88.78%、branches 84.02%、functions 86.77%、lines 89.50%，门禁通过                                                                                                                                                                                  |
| 真实 Electron   | 开发构建和解包发布版各 9 项通过，Compose 专用 1 项按默认设置跳过；真实 PostgreSQL、TLS、SQLite 流程中检查两种刷卡页全宽、取消后侧栏恢复，800×650 窄窗口无横向溢出                                                                                                               |
| 构建与视觉      | TypeScript、Prettier、客户端构建和 Windows NSIS 打包通过；已检查 `test-results/electron/scan-registration-fullscreen.png`、`scan-registration-narrow.png`、`scan-end-fullscreen.png`。安装包 SHA-256 `fc11cb6a28d3f611ed7fd1c6206aca6cfd1ea034b8e82c22614acd7e50482a54`，未签名 |

本轮仅修改教师端界面及对应测试和文档；服务端、Docker 与 Compose 专用业务用例未改或重跑。真实读卡器、校园 API 和目标发布环境验收仍需前述外部输入。

## 2026-11-04 ACR1552U-M1 PC/SC 读卡进程验证

新增独立 Rust `cyez-reader-acr1552`，通过 Windows PC/SC 枚举 ACR1552 系列非 SAM/接触式接口，按状态变化每次贴卡读取一次 `FF CA 00 00 00` 响应。只有恰好 4 字节 UID 与 `90 00` 成功状态才进入现有 JSON Lines v1；不读扇区、不截断较长 UID。教师设置页可精确选择枚举设备并配置 100–2000 ms 状态检查间隔，配置仍整份覆盖且不回填。生产打包资源包含该进程。

| 项目          | 本轮实际结果                                                                                                                                                                                           |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Rust          | Windows `cargo test --locked -p cyez-reader-acr1552` 4 项通过；参数白名单、APDU 响应长度与状态字、一次贴卡一次扫描及控制消息均有测试；release exe 构建通过，打包资源 243200 字节                       |
| 客户端        | TypeScript、Prettier、Cargo fmt 通过；单元/组件 56 项通过；覆盖率 statements 88.84%、branches 84.18%、functions 87.02%、lines 89.63%，门禁通过                                                         |
| 真实 Electron | 本机 PostgreSQL、TLS、SQLite 和解包发布版 Electron 集成 9 项通过，Compose 专用 1 项按条件跳过；设置页验证 ACR1552U 选项、空设备禁用提交、默认间隔，并检查 `test-results/electron/acr1552-settings.png` |
| Windows 发布  | NSIS 安装包生成，包含 `resources/readers/cyez-reader-acr1552.exe`；SHA-256 `001fa270c47e7a07dc912f81536847224188534b5db3ed9f0041997af2efef71`；未签名                                                  |

本机未连接 ACR1552U-M1，Windows Smart Card 服务无设备时停止，`--list-readers` 返回失败且不伪造设备。**未完成真实验收**：目标机器驱动/WinSCard 枚举、实卡连续贴卡及移卡行为、4 字节 PC/SC UID 与 Wiegand-34 中间数据位及校园 API 接受的原卡号逐卡对照。7/10 字节卡按协议拒绝，若目标卡属于这类需提供业务确认的新规则。服务端与 Docker 本轮未修改或重跑。

## 2026-11-05 Windows 空白安装首次配置验证

教师端 `0.1.1` 在默认用户数据目录缺少 `client-config.json` 时进入软件内的首次配置页。身份版本、固定盐及发卡方由部署方提供，UID 长度固定为 4 字节；提交后仅在文件不存在时创建生产配置并进入连接设置。配置前业务动作和刷卡被拒绝，已有配置不可由此入口读取或覆盖。显式 `CYEZ_CLIENT_CONFIG` 缺失仍按配置错误处理。原有读取正常配置、TLS/登录、读卡进程、SQLite 待确认操作的流程保持不变。

| 项目          | 本轮实际结果                                                                                                                                                                                                                                                        |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 客户端测试    | TypeScript、Prettier、Yarn `--immutable` 通过；单元/组件 58 项通过；覆盖率 statements 88.73%、branches 84.31%、functions 87.07%、lines 89.48%，门禁通过                                                                                                             |
| 真实 Electron | 使用真实 PostgreSQL、TLS、SQLite 和 `0.1.1` 解包版运行 10 项通过，Compose 专用 1 项按条件跳过。新增用例从空白用户数据目录启动，验证配置前 IPC 拒绝、UI 提交后创建配置、进入设置、重复配置拒绝及重启后不再显示首次配置。已检查 `test-results/electron/first-run.png` |
| Windows 发布  | NSIS 安装包 `release/cyez-library-0.1.1-x64-setup.exe` 构建通过，SHA-256 `1bcc54a0c4f57f702a48cf1df9205cec4a286ee7c87083f3e13c1c6baf1f6e0a`；Authenticode 状态 `NotSigned`                                                                                          |

本轮没有在用户报错的另一台机器执行安装、升级或真实读卡测试；该机器仍须提供与服务器一致的正式身份参数，并手动配置服务器地址、证书指纹和读卡器。服务端与 Docker 本轮未修改或重跑。

## 2026-11-05 Concard 接入与校园配置单向覆盖

教师端 `0.1.2` 新增“校园数据源”设置页；SQL Server 适配器只读取固定视图的卡号、姓名、班级，不读取账号、证件号、身份证号、卡状态或身份。原固定盐哈希 ID 不变。输入发送后清空，不进入本机持久层；服务端验证新连接后加密保存，同事务记录无配置值的审计，后续查询切换。完整契约、迁移及启动说明见 [Concard 接入](campus-sqlserver.md)。

| 项目                  | 本轮实际结果                                                                                                                                                                                                                                                                                           |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 服务端单元/集成及门禁 | 41 项通过，含真实 PostgreSQL 和 TLS SQL Server。覆盖率 statements 92.35%、branches 88.74%、functions 95.62%、lines 93.81%，门禁通过                                                                                                                                                                    |
| SQL Server 真实行为   | 独立 SQL Server 2022 Docker fixture，固定镜像 digest；仅授权三列的 SQL 登录成功读取中文 varchar 姓名/班级；十进制与十六进制查询、零行拒绝、多行和空姓名拒绝、不受信任证书拒绝均实测。无校园真实学生资料                                                                                                |
| 配置故障与持久层      | 真实 PG 验证无配置拒绝、未认证拒绝、未知字段拒绝、GET/PATCH/PUT/DELETE 不存在、密文持久化、失败保留旧配置、重启恢复、完整覆盖后切换；审计写失败事务回滚、错误密钥不能重置旧数据                                                                                                                        |
| 客户端单元/组件       | 60 项通过；覆盖率 statements 88.96%、branches 84.23%、functions 87.31%、lines 89.76%，门禁通过。发送后立即清空，网络失败不进入本机设置/队列/日志；不请求已有校园配置                                                                                                                                   |
| 真实发布版 Electron   | `0.1.2` 解包版完整套件 11 项通过，Compose 专用 1 项显式跳过。本次新增用例走真实 Electron → HTTPS → Fastify/PG → TLS SQL Server，验证覆盖、清空、页面重载不回填、刷卡取得资料及本机文件无 SQL 用户名/密码（UTF-8/UTF-16）；已有 pin、持久队列、首次配置等回归通过                                       |
| 构建/静态             | Yarn immutable（本机 skip-build）、TypeScript、Prettier、server/client 构建通过；Docker API 镜像 `cyez-record-only:sqlserver-check` 构建成功，image ID 前缀 `afe1ab06c3ac`；图册生成源/产物同步                                                                                                        |
| Windows 安装包        | `release/cyez-library-0.1.2-x64-setup.exe`，SHA-256 `7cb0bf7d78755965508799fae5926f7cd873ce8ee7aaa3095af0b486ad2b9fff`，未签名。本机已有进程锁住 sqlite3 原生模块，因此本次以 `--config.npmRebuild=false` 打包已通过实际 Electron 验证的原生模块；仓库/CI 标准打包仍重建原生依赖。发布版随后已完整验证 |

Linux CI 新增独立 SQL Server fixture，服务端覆盖率显式启用真实 SQL 测试。Windows CI 未提供 SQL 实例时，新 Electron 用例使用明确 SQL 替身；本机上述发布版用例设置了 `TEST_SQLSERVER_CONFIG`，实际使用 SQL 驱动。已检查截图 `test-results/electron/provider-settings.png`。

未完成：学校正式 SQL Server 的地址/认证/TLS 信任链和网络联通；真实卡 UID 与视图卡号文本的进制、大小写、前导零和字节序对照；目标读卡器、另一台 Windows 的安装升级与签名。三列已确定，不再等待可配置字段映射；校园表账号不稳定，绝不替换既有标识。目标输入只能在设置页本次输入，不能用开发 fixture 冒充正式联通。NEXT 项仍延期。

## 2026-11-06 校园 SQL Server 证书校验选项

教师端“校园数据源”新增证书校验模式。默认及旧配置继续验证证书，可提供 PEM CA；显式选择“跳过证书校验”时服务端仍启用 TLS，但不验证 SQL Server 的证书链或主机名。该模式不接受 CA，教师端切换模式和提交后清空 CA 与其余输入，不回填服务端配置。它不是证书指纹绑定。

| 项目                   | 本轮实际结果                                                                                                                                                                                                                                                      |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 构建与静态             | 服务端、客户端构建及 TypeScript 检查通过；`git diff --check` 通过                                                                                                                                                                                                 |
| 单元与 PostgreSQL 集成 | 服务端 19 项单元测试通过；客户端 61 项单元/组件测试通过；真实 PostgreSQL 集成 21 项通过                                                                                                                                                                           |
| SQL Server TLS         | 本机隔离 SQL Server 2022 fixture：默认模式在未提供 CA 时拒绝自签名证书；显式跳过模式仍以 TLS 连接并完成固定三列查询，真实驱动用例通过                                                                                                                             |
| Electron 全链路        | 真实 Electron → HTTPS → Fastify/PostgreSQL → TLS SQL Server 用例通过；切换模式后不带旧 CA，覆盖成功后输入和模式恢复默认、重载后不回填，刷卡取得资料，本机文件无 SQL 登录凭据                                                                                      |
| 覆盖率门禁与镜像       | 服务端 41 项通过，statements 92.36%、branches 88.78%、functions 95.65%、lines 93.82%；客户端 61 项通过，statements 89.03%、branches 84.57%、functions 87.34%、lines 89.83%；Docker API 镜像 `cyez-record-only:tls-option` 构建成功（image ID `51cf75951d18`）     |
| Windows 发布           | `release/0.1.5/cyez-library-0.1.5-x64-setup.exe`，119650370 字节，SHA-256 `22de7ed7406c6324252aa5264c329b150ff25ad87b74a1de66430b7eda4afb0b`，Authenticode `NotSigned`；独立目录解包版发布检查 2 项通过。旧 `release/win-unpacked` 被现有进程占用，因此未覆盖旧包 |

尚未在学校正式 SQL Server 上验证网络、认证、证书及实卡数据；也未实现精确证书 SHA-256 指纹绑定。跳过校验只应在已确认数据库地址及可信网络的环境中使用。上一版发布检查没有覆盖手动输入按钮端到端故障；该问题已在下节修复并验证。

## 2026-11-07 正式包未连接刷卡提示修复

此前手动输入窗口显示“已发送”但教师端无提示的问题已定位：`OFFLINE_NO_WRITE` 已经从读卡子进程经过 Electron IPC 送到 renderer，原故障在通知 toast 的可见性。现在保留 toast，同时在主页面显示可关闭的错误横幅，未连接刷卡会明确显示“连接已中断，禁止新业务写入。请恢复连接。”。

| 项目     | 本轮实际结果                                                                                                                                                                                                                            |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 回归测试 | 客户端 App 单元/组件测试 12 项通过，新增未连接刷卡通知横幅测试；客户端完整测试与覆盖率门禁通过                                                                                                                                          |
| 行为验证 | 隔离正式包手动输入提交 UID 后，观察到 renderer 收到 `OFFLINE_NO_WRITE`；修复后页面横幅直接由该事件驱动，不依赖 toast 生命周期                                                                                                           |
| 发布     | 版本升至 `0.1.6`，`release/0.1.6/cyez-library-0.1.6-x64-setup.exe`，119650250 字节，SHA-256 `d228d2148a30a742c82fabc8aa4bcf09448b24687c233cbdb26cb3076345518d`，Authenticode `NotSigned`；独立解包版发布检查 2 项通过，旧解包目录未覆盖 |

## 2026-11-07 全屏刷卡通知与 Windows CI 回归修复

设置页刷卡留下的通知曾在随后进入全屏登记页时占用文档流高度，使登记页底边超出窗口。现在成功刷卡清除旧通知；流程中再次刷卡产生的新通知作为可关闭的浮层显示，不改变登记或结束页面的尺寸。客户端版本升至 `0.1.7`。

| 项目 | 本次实际结果 |
| ---- | ------------ |
| 客户端单元与覆盖率 | 62 项通过；statements 89.15%、branches 84.87%、functions 87.38%、lines 89.88%，覆盖率门禁通过 |
| 真实 Electron 集成 | 本机真实 PostgreSQL、TLS、SQLite 和 Electron 套件 11 项通过，Compose 专用 1 项按现有条件跳过；新增设置页旧通知清除及全屏期间新通知可见、边界不变的断言 |
| 静态与正式包 | Yarn immutable install、TypeScript、Prettier、客户端集成/生产构建和标准 `yarn package:win` 通过；解包正式版发布检查 2 项通过 |
| Windows 安装包 | `release/0.1.7/cyez-library-0.1.7-x64-setup.exe`，119650838 字节，SHA-256 `6a276ab6f9c660f4effbae7585098ae0eecf87333ce2ed85ee5aa0ce56302b91`，Authenticode `NotSigned` |

本次没有修改服务端或读卡进程，未重跑服务端/Docker 套件或学校正式校园数据源与实卡验收；其余外部验收边界仍按前述报告执行。

## 2026-11-16 Issue #1：设备快捷禁用、手动/自动模式与内置加载项

本轮按 Issue #1 及其补充细则完成实现。教师主窗口和状态悬浮窗均显示登记模式与设备快捷停用/恢复；服务端以 `expectedVersion` 和活动记录锁最终校验，使用中的设备拒绝禁用。刷卡登记和刷卡结束始终进入全屏流程。手动模式只由教师确认按钮提交，重复硬件帧静默去重；自动模式对每个有效预览等待 3 秒并最多尝试一次，编辑备注、换设备、刷新、断线、隐藏窗口或取消会停止该次自动提交。班级映射按用户要求另立 Issue #2，没有混入本轮。

定时清空实现为服务端独立的内置加载项目录、模型、触发器和执行器，不向教师端加入客户端特判。当前仅有两个固定任务：北京时间每天 12:40 结束高一/高二，13:30 结束高三；支持启用/禁用、教师手动执行、持久 requestId 幂等、当天有界补执行、容量失败事务回滚与恢复、重启/并发竞争。班级匹配使用独立年级 token，兼容 ASCII/全角罗马数字及中文高一/高二/高三，不把 III 误判为 I。

| 本轮检查 | 实际结果 |
| --- | --- |
| TypeScript / 格式 / diff 检查 | `corepack yarn typecheck`、Prettier、`git diff --check` 通过 |
| 客户端单元/组件与覆盖率 | 11 个文件、122 项通过；statements 90.18%、branches 84.87%、functions 85.86%、lines 91.53%，门禁通过；覆盖手动按钮确认、自动一次提交、重复帧静默、自动提交取消、加载项设置和设备快捷操作 |
| 服务端单元与覆盖率 | 单元 4 个文件、43 项通过；服务端覆盖率套件 72 项通过、4 项明确跳过，statements 92.37%、branches 88.23%、functions 92.74%、lines 94.35%，门禁通过 |
| 真实 PostgreSQL 集成 | 7 个加载项/设备用例通过；与既有套件合计 29 项通过、4 项明确跳过（需真实 SQL Server） |
| 真实 Electron | 14 项通过，含真实 TLS、SQLite、三窗口、手动模式和自动模式一刷登记/结束；此前复现的重复 toast 覆盖确认按钮问题已修复 |
| 构建 | `build:shared`、`build:server`、`build:client:integration`、Rust 三读卡进程测试和 `package:win` 通过；安装包 [cyez-library-0.1.8-x64-setup.exe](../release/cyez-library-0.1.8-x64-setup.exe)，119696780 字节，SHA-256 `D7C2B80DB8426EA96550DF074C6D3BD34F704A229E707EEFC56DBD302545493C`，Authenticode `NotSigned`；正式包资源含 mock/serial/ACR1552U 三个读卡进程，发布套件 2/2 通过 |

Docker 全链路本轮构建了真实 Nginx/TLS/API/PostgreSQL/log-ingest 镜像并运行隔离 Compose 项目：真实 Electron 客户端 5/5、服务端 31/31 通过，覆盖网关白名单、并发、日志去重、API/数据库重启和卷持久化；测试后已清理本轮容器和卷。

审查中还发现定时任务的固定内部 clientId 可能被共享账号登录请求声明，从而抢占可预测的定时幂等键。现将内部 clientId 设为登录保留值；真实 PostgreSQL/Fastify 集成验证使用此 ID 登录返回 401，定时触发与重启幂等场景继续通过。

未完成的外部验收仍是学校正式 SQL Server、现场卡/读卡器 UID 对照、目标 Windows 安装升级和代码签名；测试替身和集成 provider 不计作这些验收。班级映射见独立 Issue #2。

## 2026-11-16 Issue #3：CI 自动发布 Windows 安装包

新增门禁后的 Release 作业，复用本次 Windows 正式包验收后的独立制品，校验版本、提交和 SHA-256，再以草稿上传并公开 `v<版本>`。已发布同版本跳过；未公开草稿可在同一提交重试；不同提交的标签/草稿冲突拒绝覆盖。正式发布只接受 `main` 的 push 或手动 CI 运行，依赖服务端、全链路和 Windows 三个作业成功。构建工具本身使用 `--publish never`，避免绕过最终门禁。

本地实际验证：发布脚本 10 项回归通过（使用临时文件与 GitHub API 替身，覆盖上传和公开失败重试、重复版本、损坏制品、标签冲突、权限错误与来源限制）；真实的 119696780 字节 `0.1.8` 安装包完成制品准备，SHA-256 与原包一致；Node 语法、TypeScript、Prettier、`git diff --check` 和 actionlint 1.7.12 均通过。API 替身不代表 GitHub 已发布成功；对应提交的四个 CI 作业和真实 Release 附件是线上验收依据，可从仓库 Actions/Releases 查询。此改动不涉及业务代码，学校数据源、实卡、目标机器和签名的外部验收边界不变。

## 2026-11-17 交互修订：同卡二刷确认、自动模式即时提交与前端结构整理

本轮按用户反馈修订 Issue #1 的交互并整理教师端前端结构：手动模式恢复“同卡再次刷卡确认”，main 只发送确认信号、不重复查询校园资料，1.2 秒内的重复硬件帧仍由 CardReader 去重，教师也可继续点击右下角确认按钮；自动模式删除 3 秒倒计时，预览就绪后立即提交一次，失败只显示错误并保留按钮重试；登记模式在管理后台与状态悬浮窗改为 `@record/ui` 的 `Switch` 开关；设备快捷停用/恢复改为 `Ban`/`RotateCcw` 无文字图标按钮，使用中设备不可停用。

前端结构同步整理：`device-controls.tsx` 按职责拆为 `scan-mode.tsx` 与 `device-toggle.tsx`；`auto-submit.ts` 改为 `submit-triggers.ts`，只保留“立即自动提交一次”和“确认信号提交”两个单次钩子；`flows.tsx` 删除散落在输入/刷新/选择事件里的 `stopAutoSubmit` 调用，把布局参数 `automatic` 更名为 `fullscreen`；`common.tsx` 的图标导入归位；`addons.tsx` 不再按加载项 ID 硬编码计划时间，改为从 cron 派生，启用/禁用改为开关；`style.css` 新增样式全部使用主题 token；状态悬浮窗把停用/恢复并入行操作，修复新增按钮造成的三列网格换行。`LocalStatus.scanMode` 由可选改为必填，确认事件重新加入受限的 `TeacherEvent`，仍只经 main 发送给刷卡窗口。

| 本轮检查 | 实际结果 |
| --- | --- |
| TypeScript / 格式 | `yarn typecheck`、`yarn format:check`、`git diff --check` 通过 |
| 客户端单元/组件与覆盖率 | 11 个文件、134 项通过；statements 91.68%、branches 86.20%、functions 87.28%、lines 92.98%，覆盖率门禁通过。新增/更新覆盖同卡二刷确认、确认信号只提交一次、非当前预览确认无效、自动模式立即提交与失败不自动重试、模式开关成功/失败行为、设备图标按钮与占用禁用、加载项 cron 展示/开关/失败路径、悬浮窗 3 秒轮询与隐藏暂停 |
| 前端构建 | `yarn build:shared`、`yarn build:client:integration` 通过 |
| UI 走查 | 本地 Vite + Playwright（mock bridge，不启动 Electron）走查主窗口手动/自动模式开关、设置-加载项、刷卡窗口手动等待页/登记/结束/自动模式直接登记结果页、状态悬浮窗行操作与布局；截图输出在容器目录 `runtime/ui-screens/controls/`（`runtime/` 不入库） |

本机为 Linux 容器：客户端单元套件中依赖 Rust GUI 进程的 reader-process 用例，临时用等价的 ready/scan/shutdown 脚本替代 Windows GUI mock 进程后运行（`target/` 为不入库构建产物，测试后已恢复原 Windows 可执行文件）；真实 Rust GUI 进程、Windows 安装包、真实 Electron/TLS/SQLite 集成和 Docker 全链路仍由 Windows/Linux CI 作业执行，本轮未在容器内重跑服务端、Electron 集成和全链路套件，外部验收边界（学校校园库、实卡、签名、目标机器）不变。
