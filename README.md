# 云运动控制台 · 开发过程记录（yun-run-devlog）

本仓库记录「云运动控制台」从协议逆向、真实链路验证到可视化桌面程序迭代的**开发过程**：分析文档、证据表、实验记录、进度存档、设计决策与脱敏后的界面截图。

> 本仓库**不包含**软件源码、可执行文件、安装包、APK、配置文件、账号 token、人脸照片与运行记录原始数据。文中涉及的账号、学号、密钥、记录 ID、本机路径与照片文件名均已脱敏（`REDACTED_*`）。文中的接口与协议细节仅用于复盘研究过程。

## 开发时间线

| 时间 | 里程碑 | 记录 |
|---|---|---|
| 2026-12-14 | 协议逆向：登录、请求信封（SM3/SM4/SM2）、签名头、分批上传、人脸窗口、`isStandard`/`finish` 链路梳理；本地真实加密 mock 服务端与 CLI 跑通 | [docs/ANALYSIS_REPO.md](docs/ANALYSIS_REPO.md)、[docs/CONFIG.md](docs/CONFIG.md) |
| 2026-12-15 上午 | 3.6.9 与旧版差异核对：固定信封、`AUTH_KEY1`、3.6.9 的 `face_window_id` 从 1 开始等 | [docs/APK_DIFF_3.6.9.md](docs/APK_DIFF_3.6.9.md) |
| 2026-12-15 下午 | 真实服务端全链路打通：轨迹上传、两个随机人脸窗口通过、`isStandard=Y`、`finish code=200`；同时确认 06:00–22:00 之外 `isQualified=2` | [docs/EVIDENCE_TABLE.md](docs/EVIDENCE_TABLE.md)、[docs/LIVE.md](docs/LIVE.md) |
| 2026-12-15 22:50 | GUI 1.0.0：PySide6 深色三栏控制台、首次设置向导、照片预检、后台线程与停止守卫、本地历史与只读记录查询；单文件 exe + Inno Setup 安装器 | [process/PROGRESS.md](process/PROGRESS.md)、[docs/GUI.md](docs/GUI.md) |
| 2026-12-16 00:07 | GUI 1.1.0：高德真实底图（GCJ-02，瓦片本机缓存，离线矢量回退）、「地图与路线编辑器」——自定义路径航点、编辑跑区围栏、随机偏移开关、一键插入未覆盖打卡点、校验拦截；自定义路线同时驱动预览与真实跑 | [design/DECISIONS.md](design/DECISIONS.md) |
| 2026-12-16 00:08 | GUI 1.1.1：读取服务端 `cralist` 全部跑区（大一男生 300 米 / 400 米跑区），路线预览上方新增「跑区」下拉切换；每个跑区独立保存自定义路线，`start` 使用所选跑区 | [docs/GUI.md](docs/GUI.md) |
| 2026-12-16 08:22–08:37 | 成绩时段内使用 400 米跑区完成一次真实跑：871 个轨迹点 / 16 批全部上传，两个窗口均一次通过，`isStandard=Y`，`finish code=200`（“恭喜你当前跑步成绩合格”），服务端记录 `isQualified=1` | [process/PROGRESS.md](process/PROGRESS.md) |

## 目录结构

```
docs/        协议分析、API 记录、配置字段、3.6.9 差异、证据表、真实环境记录、GUI 使用说明
process/     进度存档、转接说明、项目 README 历史快照
design/      设计与交互决策记录
screenshots/ 脱敏后的界面截图（真实底图 + 编辑器 + 400 米跑区）
```

## 文档索引

- [docs/ANALYSIS_REPO.md](docs/ANALYSIS_REPO.md) — 协议实现结构、加密信封、签名、请求头、关键路由与证据来源（含对参考开源项目的只读分析）
- [docs/API.md](docs/API.md) — 本地可调用 API 的命令与参数说明
- [docs/APK_DIFF_3.6.9.md](docs/APK_DIFF_3.6.9.md) — 3.6.9 版本与旧版差异核对（密钥、入口、路由、字段）
- [docs/CONFIG.md](docs/CONFIG.md) — 配置字段说明（密钥值已脱敏）
- [docs/EVIDENCE_TABLE.md](docs/EVIDENCE_TABLE.md) — 逐项证据分级表（confirmed / probed / observed / inferred / unverified）
- [docs/LIVE.md](docs/LIVE.md) — 真实服务端联调过程与登录/限流排查记录
- [docs/GUI.md](docs/GUI.md) — 桌面控制台使用说明、真实地图与自定义路线、构建与已知限制
- [process/PROGRESS.md](process/PROGRESS.md) — 最新进度存档（含多轮真实跑结论与 GUI 版本记录）
- [process/TRANSFER_TASK.md](process/TRANSFER_TASK.md) — 会话转接说明（如何继续研究的上下文快照）
- [process/PROJECT_README.md](process/PROJECT_README.md) — 项目早期 README 快照（引擎/API 设计说明）
- [design/DECISIONS.md](design/DECISIONS.md) — 1.0.0 / 1.1.0 / 1.1.1 的设计与交互取舍

## 截图

- 主界面（400 米跑区，使用合成测试素材与占位账号）：![主界面](screenshots/main-window-400m.png)
- 地图与路线编辑器（真实底图、航点、围栏、校验状态）：![编辑器](screenshots/map-editor.png)

## 脱敏与边界

- 所有 token、账号、学号、姓名、密钥、记录 ID、设备 ID、本机路径、照片文件名与目录名均已替换为 `REDACTED_*`。
- 不含可运行代码、测试脚本、构建产物、APK 样本、配置原始文件、运行历史原始 JSON 与日志原始文件。
- 截图里的账号为占位示例，人脸素材为程序生成的合成图块，记录 ID 与窗口 ID 为 `DEMO-*` 占位值。
- 参考开源项目（`Zirconium233/yunForNewVersion`）只作为外部参考在分析文档中提及与对比，本仓库不再分发其代码或文档。

## 版本

- **1.1.1** — 多跑区切换（300 米 / 400 米）、400 米跑区成绩时段真实跑通过（`isQualified=1`）
- **1.1.0** — 高德真实地图 + 地图/路线编辑器（自定义航点与跑区，校验拦截，真实跑生效）
- **1.0.0** — 桌面可视化控制台首发（单文件 exe + 安装器）