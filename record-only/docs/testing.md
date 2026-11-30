# 服务端与客户端测试设计

2026-11-24 晚间任务：真实 PostgreSQL 验证从 `004-builtin-addons` 升级至 `005-evening-addon`、保留旧任务启用状态/历史、重复迁移不重置；新任务覆盖 18:15 前后边界、所有年级/未知/冲突班级、容量失败回滚与恢复、截止后提交的旧预览不误结束、并发/重启幂等、手动执行和禁用。真实 Electron 验证新 ID 通过 renderer → IPC → HTTPS → PG、显示时间和全部范围、启停与确认执行。Docker 全链路检查新 schema 迁移完成。

2026-11-17 交互修订验收：手动模式验证同一张卡再次刷卡触发确认且只提交一次、确认信号携带当前预览键、非当前预览/提交中/离线不提交；自动模式验证预览就绪后立即提交一次、无倒计时、失败不自动重试；登记模式开关验证成功即时反映、失败保留原模式；设备快捷停用/恢复验证为无文字图标按钮且占用设备不可停用；加载项验证 cron 派生计划时间、启用开关与显式确认执行。原有 10 秒空闲取消、异卡重预览、一次提交门闩和窗口权限用例保持。

2026-11-16 Issue #1 验收修订：手动模式要求教师点击确认，重复读卡帧不提交；自动模式对每个预览只尝试一次 3 秒提交，编辑、换设备、刷新、断线或隐藏窗口后停止。登记和结束均验证全屏流程、10 秒空闲取消和一次提交门闩。新增服务端真实 PostgreSQL 场景覆盖快捷禁用、占用竞争、两个内置加载项的 12:40/13:30 年级筛选、重启补执行、容量失败恢复、手动结束竞争和持久幂等；新增真实 Electron 场景覆盖手动按钮确认、重复帧静默和自动模式一刷登记/结束。

2026-11-09 生产权限回归：校园配置测试必须通过正式 schema/role 迁移创建受限 PostgreSQL runtime 账号运行应用；owner 仅用于建库、迁移、故障注入及结果检查。`provider-runtime.test.ts` 在 `environment=production`、真实 HTTPS 和 SQL Server TLS 下覆盖 `probe → upsert → audit → commit → 切换`，验证审计 SELECT/default RETURNING 拒绝、无回读 INSERT 成功、首次/重复覆盖与重启恢复。实际撤销配置 UPDATE/审计 INSERT 时须失败并回滚，旧配置仍可刷卡；422 探测失败和 503 保存失败返回不同固定码，日志无配置值。Electron 校园配置用例也使用受限账号验证失败提示、输入清空、无重发及成功恢复。Linux CI 启用真实 SQL Server；Windows 未提供 SQL fixture 时仅 SQL 层使用显式替身，权限链路仍为真实 PG。测试 owner 的创建角色权限通过独立 `TEST_RUNTIME_ADMIN_URL` 配置。

2026-11-16 自动发布：服务端 CI 运行 `node --test ../.github/scripts/release.test.cjs`，覆盖制品版本/提交/校验和错误、PR/非 main 拒绝、已发布版本不覆盖、草稿上传/公开中断重试、标签冲突与 API 权限错误。Windows 只在正式 exe 测试通过后生成独立的 `windows-installer` 制品；最终 `release` 作业依赖全部三个验证作业成功，下载同一次运行的制品并校验后发布。脚本测试的 API 替身只验证发布流程控制，真实发布验收必须核对 GitHub Release 的标签提交、附件及下载后的 SHA-256。

2026-11-05 发布检查：客户端 CI 先用 `build:client:integration` 运行原业务回归，再用 `package:win` 重建正式安装包，最后执行 `test:release:client`。正式包验收须实际读取 asar/资源清单确认无测试进程、测试入口和应用 source map，启动真实 exe 验证首次配置、TLS 登录、设备管理、校园设置，以及 DevTools/测试 IPC/运行环境变量无法开启调试入口。开发测试用例不得算作正式包通过。

2026-11-05 增补：必须验证 SQL Server 真实三列权限/TLS/中文 varchar、无匹配/多行/空姓名拒绝；PostgreSQL 配置原子覆盖/密文/重启恢复；拒绝配置 GET/PATCH；Electron 表单、IPC 输入发送后清空，磁盘无配置正文。入口及真实 SQL 与显式替身的区别见[Concard 测试入口](campus-sqlserver.md#真实驱动测试入口)。外部固定 SQL 查询与独立 SQL Server fixture 是内部 PG ORM 约束之外的接入测试；不触及学校真实数据库。

2026-10-31 覆盖修订：S-I-06/07/12/18 与 E2E 改按“API 权威、本地仅缓存”验收。空学生表首次有效刷卡须调用 provider 并创建缓存；再次刷卡须调用 provider 并覆盖缓存；provider 拒绝或故障不得插入、覆盖或用旧缓存放行；错配 ID 仍不得查询 provider；历史/列表只读缓存；并发旧响应不得覆盖新资料。旧文中“预置合法学生、未知本地 ID/停用拒绝且不查询 provider”的断言已撤回。集成 seed 只用于旧数据兼容测试，不是生产前置。

2026-10-29 按 [opinions.md](../opinions.md) 及后续卡号临时查询/哈希学生 ID 确认修订。**两端各自必须具备单元测试和集成测试。** 下述矩阵是目标验收清单；当前已执行范围、环境与剩余缺口见[测试报告](verification-report.md)，不能把文档图表校验算作产品测试通过。

![测试与 CI](testing-pipeline.svg)

## 测试分层

| 层 | 对象及真实边界 | 工具与环境 |
| --- | --- | --- |
| S-U 服务端单元 | studentId 重算与卡号绑定、资料白名单、时间/备注/规则、共享认证、业务 DTO 白名单 | Vitest，假时钟/ID/provider；不用生产资料 |
| S-I 服务端集成 | Fastify 路由 → 服务 → Sequelize 模型/事务 → **真实 PostgreSQL**，migration/索引/行锁 | inject + 临时 PG；另起实际 gateway/TLS 进行网络测试 |
| C-U 客户端单元/组件 | CardReader 立即 hash、页面门控、空闲/自动确认计时、设备/历史/设置组件、pin 输入规范化 | Vitest + Testing Library，fake reader/clock/network |
| C-I 客户端集成 | **真实 Electron** main/preload/renderer，实际 SQLite、临时 userData、OS 保存、真实 HTTPS/pin | Windows + 固定 Playwright Electron（实验性），FakeCardReader，可控 HTTPS 服务和测试证书 |
| E2E | 打包教师应用 + Docker gateway/API/PG + FakeProvider，空学生缓存 | 真实请求/持久层；包含首次刷卡建缓存、API 明确拒绝、重复刷卡刷新、只读历史、改密与设备编辑 |
| F-E2E 全链路集成 | Docker Compose gateway/API/PostgreSQL/log-ingest + 真实 Electron 集成构建 + 测试校园 provider + 真实 TLS | Docker Engine + Compose v2；`corepack yarn test:full-chain`；Windows Docker Desktop、WSL Docker Engine 或 Linux CI |
| 实机 | USB、驱动、签名、安装升级、多 DPI/键盘/屏幕阅读器、Linux/TLS | TBD-02/03/04/06 闭合后验收，mock 不能代替 |

测试和种子工具也通过 ORM/迁移 API 操作数据库，不用手写 SQL 绕开应用约束。客户端 SQLite 使用 ORM/结构化库 API；服务端集成不能用 SQLite 代替 PG，客户端集成不能只用 jsdom。证书 pin 测试必须使用实际 TLS 握手，单纯 mock fetch 无法证明凭证发送前已校验证书。

## 服务端矩阵

| ID | 场景 | 关键断言 |
| --- | --- | --- |
| S-U-01 | studentId/hashVersion/发行方、原卡号与 schema | 共享向量重算得到同一 64 位 hex；错误 ID/版本拒绝且不调用 provider；StudentDTO 仅 id/白名单资料，无原卡号/盐/密码；校验错误不回显请求 |
| S-U-02 | 毫秒安全整数、结束 ≥ 开始、区间边界 | null/时区/负时长处理正确，等值边界可用 |
| S-U-03 | 活动/禁用/软删除、全系统范围 | 已删除不可分配，禁用不隐式结束；所有合法教师可操作任意设备，无 admin/机房条件 |
| S-U-04 | 批量备注、摘要、资料白名单 | 公共备注空保留，非空精确追加；同键异 payload 拒绝；额外资料不落库 |
| S-I-01 | 两客户端同学生/同设备并发登记 | ORM 真实连接+事务后仅一条活动记录；数据库条件唯一索引生效 |
| S-I-02 | 新增/修改/删除设备，与登记并发 | 设置对应接口可用；活动设备删除 409；软删除保留历史关联；无重复 code |
| S-I-03 | 响应丢失/重启/改密后同键查询 | 操作结果持久，重新认证后原 clientId/requestId 不重复执行；preview 失效不遮住已有结果 |
| S-I-04 | 结束/活动备注竞争，历史变更请求 | expectedVersion 防覆盖；结束后任何备注修改/更正/删除均拒绝，无新记录误结束 |
| S-I-05 | 批量固定集合/后来新增/单条冲突 | 后建记录排除，单批全回滚，跨批结果明确；全系统范围不受标签权限限制 |
| S-I-06 | 首次与重复刷卡，历史重复查询 | 空缓存首次刷卡调用 provider 并插入资料；再次刷卡调用 provider 并覆盖；历史展示最新 DB 值，查询 provider 调用计数不增加；取消预览不撤销缓存更新 |
| S-I-07 | API 拒绝、故障与字段校验 | API 明确拒绝不新增缓存；故障或无效资料不覆盖旧缓存、不允许旧数据刷卡提交；合法响应不必回传卡号；协议若有卡号引用则不符时报错；手动结束可继续 |
| S-I-08 | 共享账号、任意设备、业务外端点 | 合法同账号两端可用全设备；无 admin/学生注册/导出/运维/任意表接口；401/413/422/429 明确 |
| S-I-09 | 日志 ACK 丢失/DB 不可写/ORM 日志输出 | 稳定 ID 去重，提交后 ACK；参数/body/原 UID/studentId/密码不进入 app_logs；审计只保留必要 student_id FK/字段名；教师不能读取服务器日志 |
| S-I-10 | 空库 ORM migration、已有数据升级、失败迁移/重建 | 条件索引/FK/迁移版本正确，失败阻断 ready，卷数据不丢；生产不使用 sync force/alter，无备份导出要求 |
| S-I-11 | preview 换键/并发消费/重启/后来再次空闲 | intentId 只成功消费一次，同键返回原结果，批次单元分别幂等 |
| S-I-12 | 旧刷卡时间、资料刷新并发/乱序 | 重叠时间拒绝；同学生刷新串行，旧响应不能覆盖新资料；provider 查询中缓存版本变化则拒绝旧结果，preview 版本变化明确冲突 |
| S-I-13 | .env 改密与 API 重建 | 新密码生效、旧密码和旧 token 拒绝；无在线改密/admin；日志保留到重新认证后补传 |
| S-I-14 | 原卡号 → API、学生哈希 PK/FK、内存生命周期 | FakeProvider 实际收到无损原卡号（含前导零），不是哈希；错配 ID 不更新任何学生；PG/SQLite/spool/operations 无原卡号，预览无 card；成功/错误/超时/取消清理；真实 gateway 不产生 body 临时文件；PK/FK 同为 STRING(64)，拒绝孤儿关联 |
| S-I-15 | Compose 端口与网络隔离 | LAN 只通 gateway；API/PG/log-ingest 无宿主发布端口；网络成员仅项目服务，gateway 不入 DB 网络；无 Docker socket 挂载；provider 出口正常 TLS |
| S-I-16 | DB/spool 容量水位、停 ingest、只读/写满磁盘 | 按实施计划进入预警/受限/持久失败/恢复状态；限制新登记但保留可用查询/可持久结束；不全站误返回 503；无虚假 ACK、未 ACK 删除或重启循环；底层共盘容量合并监测 |
| S-I-17 | 日志长时间积压、轮转、恢复补传 | 各来源稳定 ID 去重、已生成日志不采样丢弃、未 ACK 段不轮转删除；归集不递归产生日志；报告峰值速率/最老年龄/追赶时间；测试规模不成为设备数上限 |
| S-I-18 | 集成 ORM seed 与旧库兼容 | 共用规范哈希规则；集成 seed 可重复执行，冲突报错并整批回滚；不覆盖刷卡资料；生产 CLI 拒绝 seed；原卡号不落盘/日志；空缓存首次刷卡可由 API 成功结果建立 |

## 客户端矩阵

| ID | 场景 | 关键断言 |
| --- | --- | --- |
| C-U-01 | 主列表/设置/历史/Modal/提交中刷卡 | 只有合格刷卡窗口请求 preview；手动模式当前流程同卡再刷只发确认且不重复查询 provider，自动模式忽略重复帧；异卡按新卡重预览，弹窗、提交中、离线、取消或过期均不得提交；按钮确认与同卡确认信号受同一提交门闩保护 |
| C-U-02 | reader 立即 hash、跨客户端/服务端/seed、前导零/长度/字节序 | 相同规范卡号得相同 studentId；不同盐/版本/发行方有明确隔离；CardScanInput 独立于 StudentDTO；原卡号仅在读卡继承管道及本次查询内存/HTTPS，不进 renderer IPC/日志/SQLite；重复 scan 合并 |
| C-U-03 | 10 秒无操作，9.9 秒输入，持续编辑，后台/唤醒 | 真实活动重置；轮询/合成事件不重置；后台返回先清过期；只取消不提交；提交后不触发空闲取消 |
| C-U-04 | 结束页 10 秒无操作取消、手动/自动模式、换卡重预览、按钮竞争 | 到期只取消；500 毫秒内重复帧不提交；手动模式同卡再刷或按钮确认，自动模式预览就绪后立即提交一次且失败不自动重试；异卡取消并按新卡查询；手动/批量 Modal 从不自动确认 |
| C-U-05 | 设置/设备/历史组件，pin 输入 | 两个一级入口正确；历史无编辑删除导出；pin 规范化长度正确，错误清晰；设备状态不可误选 |
| C-U-06 | 登记模式开关、设备快捷停用/恢复、内置加载项 | 开关切换调用 `setScanMode`，失败保留原模式；停用/恢复为无文字图标按钮并携带版本，占用设备不可停用；加载项计划时间由 cron 派生，启用开关与手动执行均显式确认 |
| C-I-01 | 真实 Electron/cyez-ui/窗口/路由 | 独立 userData、单份 React、沙箱与隔离开启，无旧仓库路径 |
| C-I-02 | 独立 Rust mock → main → preload → renderer | main 收到 UID 后立即计算 studentId；main 以临时 card 数据请求 HTTPS，renderer 仅收学生 DTO；刷卡窗口等待页门控生效（C-I-16 另验三窗口的启停、不可关闭与按窗口划分的 IPC 权限），拒绝事件释放卡号；订阅不泄漏 |
| C-I-03 | 断网/超时/会话失效/空闲边界 | 不显示虚假成功，原键恢复；后台过期登记不复活，结束页恢复不偷提交 |
| C-I-04 | 提交后 kill Electron、重启/换服务器 | SQLite 意图恢复，查询原结果；不存 UID/hash；旧服务器意图绝不发给新 origin |
| C-I-05 | 日志重启/断网/ACK 丢失/磁盘失败 | 全部日志持久补传和去重；未确认不删；记录不了就明确报错 |
| C-I-06 | IPC 越权/任意 URL/导航与窗口来源伪装 | sender/schema 拒绝；renderer 无原始凭证/任意网络或系统权限 |
| C-I-07 | 干净 tarball 消费与打包 Windows 应用 | 单份依赖、main/preload 分包、可执行文件运行；上游测试不计本项目通过 |
| C-I-08 | 设备 CRUD/删除占用/历史视觉交互 | 编辑冲突、删除确认和软删除；历史筛选/分页/固定表头/详情抽屉/空态/窄窗口/键盘可用，历史读取无 provider 调用；多次自动局部更新显示服务器最新资料，同时保留真实滚动位置、筛选、编辑草稿、焦点及文本框尺寸 |
| C-I-09 | 实际 HTTPS pin 正负例与证书更换 | 正确自签名 pin 无系统导入可用；错误 pin（包括系统信任证书）、过期、SAN 错、重定向/HTTP 都拒绝；服务端证实失败握手后未收到密码/原卡号/studentId/body |
| C-I-10 | 保存密码/自动登录/清除/不可用/改 IP 或 pin | 自动登录仅在显式加密保存后可选，启动或会话过期时按 origin 自动登录；启动断网退避重试，已提交但响应丢失时按原 ID 核对；拒绝旧密码后可手动登录，退出与清除禁用自动登录；OS 加密文件不含明文；加密不可用不回落明文；新 session 不复用旧校验缓存 |
| C-I-11 | 刷卡失败/取消/重启、普通提交重试边界 | 刷卡不进持久队列、不自动重放；重新刷卡才再次查 provider；main/renderer 错误、trace/日志无原卡号；内存请求引用释放后无应用级缓存，不宣称能证明 GC 物理擦除 |
| C-I-12 | 本地 outbox/提交意图空间不足与恢复 | 预警明确，持久失败不发送新业务或伪装保存成功；已发请求仍显示待确认；不删除未 ACK 日志；恢复空间后沿原键查结果并补传，不离线补记时间 |
| C-I-13 | 串口读卡进程与运行时进程选择 | Linux 伪终端向真实 Rust 串口进程分片写入多行 UID/CRLF，校验握手、前导零、错误与关闭；Windows Electron 验证串口枚举、配置失败回退、设置页和打包资源。真实 Windows 读卡器/串口参数仍须实机验收 |

## 读卡子进程验证

2026-11-06 增补：Rust `cargo test --locked` 校验 Wiegand-34 位/奇偶、8 位 UID 与 shutdown；客户端实际 spawn Rust release exe 校验握手、前导零、正式环境仅对显式选择的手动输入允许 mock 握手、提交来源、关闭和重启；用独立故障子进程验证分片/多帧/CRLF、超长/畸形消息、握手超时、缺少可执行文件、提前退出和强制关闭。真实 Electron 套件验证自动启动及打包资源路径；另用原生窗口手动输入验证 scan 输出。所有这些均不能替代 TBD-03 真实硬件。

2026-11-06 增补：内置 Rust 串口进程使用 `serialport` 打开所选端口，不由 Node 解析硬件输入。Linux `cargo test -p cyez-reader-serial --locked` 的伪终端测试执行实际进程读写；Windows Rust 单测和发布构建检查参数校验、打包资源。客户端组件/Electron 检查配置整份覆盖、生产手动输入、失败恢复、加密凭证自动登录与表单无回填。

## 全链路集成测试（Docker）

2026-11-10 新增。`record-only/tests/full-chain/` 与 `corepack yarn test:full-chain` 在 Docker Engine 上构建并运行一次性的完整链路：真实 Nginx 网关（`deploy/nginx.conf`、真实 TLS 与叶证书 pin）、真实 Fastify API、真实 PostgreSQL（ORM 迁移与受限运行角色）、真实 log-ingest 和真实 Electron 集成构建。每次运行生成独立的 Compose 项目名、命名卷前缀、宿主端口、镜像标签与 secrets，位于 `runtime/full-chain/<runId>/`，不读取或覆盖 `.env.integration`、`secrets/` 与既有集成卷；默认结束后 `docker compose down -v`。

测试校园 provider 只在 `tests/full-chain/fixtures/provider.mjs`，由 `tests/full-chain/compose.full-chain.yaml` 只读挂载进 API；生产 `compose.yaml` 不引用该 overlay，`.dockerignore` 排除 `tests/`。provider 按 UID 区分成功/明确拒绝/故障，成功时每次查询返回递增计数，用于验证“每次有效刷卡都查询并覆盖缓存”。测试服务端以 `APP_ENV=integration` 与 `PROVIDER_MODE=module` 运行，不能用于生产。

| ID | 场景 | 关键断言 |
| --- | --- | --- |
| F-E2E-01 | TLS、证书 pin 与就绪 | 真实 TLS 1.2/1.3；错误 pin/非本次证书在握手阶段拒绝；明文 HTTP 拒绝；`/health/live` 与 `/health/ready` 200 |
| F-E2E-02 | 网关白名单与限制 | 非白名单路径 404、未认证 401、超 64KB 登录正文 413；访问日志只含 status/elapsed，不含 URL、正文或口令 |
| F-E2E-03 | Compose 部署隔离 | 仅 gateway 发布宿主端口；db 仅 backend、gateway 仅 frontend、api frontend+backend+egress、log-ingest 仅 backend；只读根文件系统、cap_drop ALL、no-new-privileges、无 Docker socket、无 host 网络 |
| F-E2E-04 | 空缓存首次刷卡与刷新 | provider 成功查询建立学生缓存；同一 scanId 幂等；新刷卡再次查询并覆盖，版本递增；响应不含原始卡号 |
| F-E2E-05 | 拒绝与故障语义 | 明确拒绝 403 不建缓存；provider 故障 503 不覆盖旧缓存、不放行预览；活动记录仍可手动结束；恢复后重新查询成功 |
| F-E2E-06 | 设备、标签与占用 | 版本冲突、重复编号、TAG_NOT_FOUND、占用中删除 409、软删除保留历史快照 |
| F-E2E-07 | 登记到只读历史 | 扫描→登记→备注版本→结束（manual）→历史只读；结束后改备注或再次结束 409；不存在历史修改/删除端点 |
| F-E2E-08 | 双客户端并发 | 同一学生或同一设备并发 start 只产生一条活动记录，另一请求 409 |
| F-E2E-09 | 批量结束 | selected 固定集合、结束原因 batch、追加批量备注、重复确认按 requestId 幂等；混入已结束记录时预览整批拒绝且不改变活动记录 |
| F-E2E-10 | 幂等与 API 重启 | 重启后旧 token 401；同 clientId/requestId 查询原结果且不重复执行；同 requestId 不同载荷 409 REQUEST_ID_REUSED |
| F-E2E-11 | 共享口令变更 | 改 env 后仅重建 api，gateway 保持运行并重新解析服务地址；旧口令/旧 token 失效；新口令登录、历史与原操作结果保留；随后恢复原口令 |
| F-E2E-12 | DB 停机与恢复 | DB 停止时 `/health/ready` 503、live 200、内存服务状态可读；依赖数据库的查询和结束不能保证成功；恢复后数据/缓存保留、新写入可用、log-ingest 未崩溃 |
| F-E2E-13 | 日志归集与去重 | api、gateway、db 三类来源进入 `app_logs`；停止 ingest 时 spool 保留；重启或游标重放不重复；客户端日志按 logId 去重；拒绝伪服务端来源；原始卡号不落库、不落 spool 与日志 |
| F-E2E-14 | 卷持久性 | `down` 不删卷再 `up`：历史、学生缓存、日志保留，命名卷仍存在；旧 token 失效 |
| F-E2E-15 | Electron 全链路 | 真实 Electron → gateway → API → PG：空缓存首刷、登记/结束/只读历史；重复刷卡刷新后历史显示最新资料；未授权卡不建缓存；两教师端共享账号可跨端结束；API 重启后重新认证且历史保留；设置中 JSON 批量导入持久化并显示重复编号失败 |
| F-E2E-16 | 迁移与身份 | Sequelize 与角色迁移记录齐全；identity 指纹一致；运行角色无 audit SELECT、有 students INSERT 与 app_logs SELECT |

### 运行方式

Windows 使用 Docker Desktop，在 `record-only/` 的 PowerShell 中首次执行：

```powershell
corepack yarn install --immutable
corepack yarn build:shared
corepack yarn build:server
corepack yarn build:readers
corepack yarn build:client:integration
corepack yarn test:full-chain
```

- 服务端链路可单独运行：`corepack yarn test:full-chain:server`（不需要 Rust 或 Electron）。
- 仅运行 Electron 全链路：`corepack yarn test:full-chain:client`。
- 常用开关：`--skip-build` 仅在本次 run ID 的镜像已单独预建时使用；`--reuse` 复用 `runtime/full-chain/connection.json` 指向的正在运行的堆栈；`--keep` 在测试后保留堆栈便于排查；`--suite=none --keep` 只准备堆栈；`--down` 清理保留的堆栈与命名卷；`--port=<端口>` 指定 gateway 宿主端口。
- 失败时会把 `docker compose ps`、容器 inspect 与 `docker compose logs` 写入 `test-results/full-chain/<runId>/`；成功或失败默认都清理容器与命名卷，只有 `--keep` 保留。
- 只有 WSL 内的 Docker Engine 且没有 Docker Desktop CLI 时，设置 `CYEZ_DOCKER_WSL=1`；脚本以 `wsl.exe -u root --exec docker` 执行，并用 `wslpath` 转换 bind mount 路径。
- 另有不依赖 Docker 的本地预检（需要本机 PostgreSQL 管理员账号与 nginx）：`FULL_CHAIN_ADMIN_URL=... corepack yarn test:full-chain:local --suite=server`；仅对专用测试集群显式设置 `FULL_CHAIN_PG_CLUSTER=15/main` 才会运行 DB 停机用例，绝不自动识别或停止宿主共享数据库，无显示环境运行 Electron 需 `xvfb-run`。本地模式跳过容器网络/端口/只读边界用例，不能替代 Docker 全链路验收。

## 联调与门禁

Electron 测试的 HTTPS 服务器通过 `tests/helpers/electron-server.ts` 在 49152–65535 范围内随机绑定，端口占用时有限次重选。不能依赖 `listen(0)`：自定义 Windows 动态端口范围可能分配 Chromium 禁止的端口（如 6000），造成 `net::ERR_UNSAFE_PORT`，甚至使证书拒绝用例错误通过。正式包与开发版 Electron 套件应依次执行，避免多个桌面窗口争抢焦点；不放宽产品的网络或证书校验策略。

完整联调从**空学生缓存**开始：刷卡从 API 建缓存 → 选设备 → 开始 → 再刷卡覆盖缓存 → 结束 → 设置内查历史；另测 API 明确拒绝、外部故障转手动结束、标签跨区域设备、全系统批量、设备编辑/删除、10 秒空闲、共享改密、pin 错误、应用/DB 重启和日志补传。

CI 依次执行文档/图源校验、不可变 Yarn 安装、类型/格式、服务端与客户端独立单元报告，Linux 真实 PG 集成、harness 单元测试、Windows Rust fmt/test/release build、真实 Electron 集成，然后构建 Docker/客户端包；独立的 `full-chain` 作业在 ubuntu-latest 上用 Xvfb 运行 Docker 全链路两套测试并上传 `full-chain-results` 制品。临时项目/数据库/userData 名称唯一，不指向生产；产出 coverage、失败截图/trace、版本和镜像 digest，测试材料不得含真实个人资料。

根 Yarn 调度脚本 `test:unit:server/client` 与 `test:integration:server/client` 已创建并运行；实际结果见[测试报告](verification-report.md)。两端分别 lines/statements/functions ≥85%、branches ≥80%；身份/占用/幂等/pin/计时/资料刷新/备注关键模块 branches ≥90%。阈值为项目门禁；生成代码和第三方库明确排除，不能排除失败路径凑覆盖率。

实施优先级、阶段产物与容量/故障状态的具体语义见[实施计划](implementation-plan.md)。全部矩阵场景是完成标准。P0 包括 S-I-01～05、07～18、C-U-01～04、C-I-03～06、09～12 及完整联调；不能静默跳过标绿，flaky 重试也报告。TBD-02/03/04/06 的真实输入缺失用例标 blocked，模拟通过不等于硬件已验证。产品不验收备份、导出、历史编辑/删除或管理员功能；这些接口必须不存在或拒绝访问。

2026-11-12 合并审查：全链路数据库结果检查通过 Sequelize 模型/迁移 API 读取，业务写入仍经 HTTPS；新运行拒绝覆盖已有 run 目录/数据库，回读连接须匹配固定项目与目录边界。宿主集群控制仅显式启用，诊断不包含本地子进程环境口令。Docker 使用当前 init-volumes 和 0700 目录内的 0444 secrets；服务端文件按明确的数字顺序运行，Electron 先执行以验证空学生缓存。
