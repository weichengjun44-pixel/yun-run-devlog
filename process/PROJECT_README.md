# yunrun —— 池州学院校园跑模拟器 + 可调用 API

一套**零第三方依赖**（纯 Python 标准库）的实现：把"云运动"客户端在校园跑链路上的行为
（信封加密、签名头、分批上传、人脸窗口、结束链）按反编译证据复刻一遍，并提供
**自定义路线 / 距离 / 时长 / 步频 / 配速**的模拟跑与 REST API。

同时自带一个**本地模拟服务端**（真 SM3/SM4/SM2 加解密、真字段校验、可注入失败），
所以整套流程可以在不碰任何真实服务器的情况下端到端跑完并验证。

```
python run_cli.py doctor -f config.json            # 自检：配置/密钥/路线/遥测/字段序
python run_cli.py plan   -f config.json --seed 7   # 只看计划，不发请求
python run_cli.py run    -f config.json --mock --time-scale 0   # 跑一次（本地 fixture）
python run_cli.py api    -f config.json --port 8787            # 起 REST API
```

**可视化桌面版（PySide6）**：`yunrun_gui.py`，单文件 exe 在 `dist\云运动控制台.exe`，安装器在
`dist\installer\YunRunConsole-Setup-1.0.0.exe`。首次使用见 [README_GUI.md](README_GUI.md)。

```powershell
.\.venv-gui\Scripts\python.exe yunrun_gui.py
```

---

## 1. 这套东西做了什么

| 能力 | 实现位置 | 状态 |
|---|---|---|
| SM3 / SM4(ECB+PKCS7) / SM2（04‖C1‖C3‖C2） | `yunrun/crypto_sm.py` | ✅ 标准向量自测通过 |
| 请求信封、签名头、三形态响应解码 | `yunrun/client.py` | ✅ e2e 用本地服务端往返验证 |
| 轨迹：GeoJSON / 服务端打卡点 / 内置环线 + 形变 | `yunrun/route.py` | ✅ 同 seed 可复现、偏移有界 |
| 逐点遥测：里程/时间/步数/配速（**配速与步频起伏**） | `yunrun/telemetry.py` | ✅ 严格单调 + 自洽单测 |
| 线上载荷投影（split/finish/start/face 的字段与顺序） | `yunrun/payload.py` | ✅ 字段序断言 |
| 会话编排：取任务 → start → 分批上传 → isStandard → finish | `yunrun/engine.py` | ✅ 含尾批与停止分支 |
| 人脸窗口：里程触发、预算、重试、失败即停 | `yunrun/engine.py` | ✅ 通过/拒绝/超时三条路径有测 |
| 本地模拟服务端（fixture） | `yunrun/mock_server.py` | ✅ 真加密、真校验、失败注入 |
| REST API + 异步 run 登记表 | `yunrun/api_server.py` | ✅ 生命周期/取消/错误码有测 |
| 命令行（doctor/probe/plan/run/api/mock/login/selftest） | `run_cli.py` | ✅ |
| HTML 路线预览（源 vs 形变 + 配速/步频曲线） | `tools/preview_html.py` | ✅ `work/preview.html` |
| 断点续跑（`splitPointBreakpoint`）、暂停/继续 | — | ❌ 未实现（3.6.9 语义未验证） |
| 本地人脸检测/比对（3.6.9 的 onnx 模型） | — | ❌ 未移植；只做上传链路 |

### 跑步模拟怎么做到"不机械"

1. **主路线固定**：来源几何决定主干（默认内置闭合环，或你给的 GeoJSON / 打卡点）；
2. **偏移按弧长推进**（不是逐点独立噪声）：法向 OU 游走（跨道摆动）+ 二维漂移（GPS 噪声）
   + 稀疏偶发跳点（约 1 次/km，指数衰减），全部由 seed 决定，可复现；
3. **配速起伏**：`base × (1 + 0.08·sin(2πk·i/n+φ) + 0.5·0.08·OU)`，夹在 `pace_floor~ceiling`；
4. **步频起伏**：与配速**反相关**（更快→步频更高）+ 独立相位/周期 + OU 噪声；
5. **数值自洽**：里程按段累加后整体归一化到目标里程，`runMileage/runTime/runStep` 严格单调，
   每段 `speed` = `Δt/60/(Δm/1000)`（两点小数），所以服务端抽查任何一批都算得通。

实测一次（`--seed 7`，2.1 km）：732 点 / 731 s / 配速 5.80（区间 5.14~6.44）/ 步频 165.9。

---

## 2. 目录结构

```
yun-run/
├─ run_cli.py               命令行入口
├─ config.json              mock 默认配置（2.0~2.6 km、配速 5.8、无人脸）
├─ config.face-demo.json    人脸演示配置（可用 examples/face_demo.jpg）
├─ yunrun/
│  ├─ crypto_sm.py          SM3/SM4/SM2
│  ├─ geo.py                距离/投影/重采样/围栏
│  ├─ route.py              路线来源 + 形变
│  ├─ telemetry.py          逐点遥测
│  ├─ payload.py            线上载荷投影
│  ├─ client.py             信封/签名/解码/异常
│  ├─ engine.py             会话编排（含人脸窗口）
│  ├─ mock_server.py        本地 fixture 服务端
│  ├─ api_server.py         REST API
│  └─ config.py             配置装载校验
├─ tools/preview_html.py    HTML 预览生成
├─ tests/                   test_core.py（21 项）+ test_e2e.py（14 项）
├─ docs/
│  ├─ ANALYSIS_REPO.md      仓库逆向：结构/模块/请求流程/签名/加密/字段
│  ├─ APK_DIFF_3.6.9.md     3.6.9 vs 3.6.6 差异与取证方法
│  ├─ EVIDENCE_TABLE.md     证据分级表（confirmed / probed / inferred / unverified / local）
│  ├─ API.md                REST API 文档
│  └─ CONFIG.md             配置说明
├─ analysis/                取证脚本与产物（dex 字符串、.so 字符串、学校目录、evidence.json）
└─ work/                    预览产物（preview.html / preview.geojson / preview.png）
```

---

## 3. 快速开始

```powershell
cd D:\yun-run

# 1) 自检（不联网）
python run_cli.py doctor -f config.json

# 2) 预览（不联网）：路线 + 遥测
python run_cli.py plan -f config.json --distance-km 2.1 --seed 7 --write-geojson work/p.geojson
python tools/preview_html.py -f config.json --distance-km 2.1 --seed 7 --out work/preview.html

# 3) 跑一次（mock：本地 fixture 服务端，真加密往返）
python run_cli.py run -f config.json --mock --time-scale 0

# 4) 带人脸流程
python run_cli.py run -f config.face-demo.json --mock

# 5) 起 API
python run_cli.py api -f config.json --port 8787
```

> 本机 `python` 不是内置运行时也能跑（零第三方依赖）；只有人脸图像处理用 Pillow
> （没有时会"原样上传"并在 `report.face_input` 标注）。

切到真实服务端有两种方式：

```powershell
# A) 推荐：抓包拿 token（详见 docs/LIVE.md）
python run_cli.py token --token "<抓包 token>" --device-id "<32/64 位 hex>" `
                        --device-name "Xiaomi(M2011K2C)" --sys-version 14

# B) 账号密码登录（路由 login/appLogin，appsecret 用 AUTH_KEY1）
python run_cli.py login -f config.live.json --user 学号 --password 口令

# C) 一次跑完：登录 → 取任务 → 跑（固定信封/随机信封自动切换，限流会停）
python tools/live_run.py -f config.live.json --user 学号 --password 口令
```

---

## 4. 本地测试

```powershell
python -m unittest discover -s tests -t . -v
```

当前结果：**35 项全部通过**（21 核心 + 14 端到端，约 50 秒）。

覆盖点：

- 国密三件套标准向量（SM3 `abc`/`abcd*16`、SM4 单块向量）、SM2 往返与密文布局；
- 轨迹形变的可复现性、`不同 seed 形状不同`、偏移有界（逐点离源 < 60 m）；
- 遥测自洽：总里程/总时长/配速/步频、逐点 `speed` 与里程时间一致、起伏落在上下限内；
- 载荷：split 15 键顺序、点项 9 字段、finish 全字符串 + `remake`、gzip 容器头字节、
  非单调输入必须报错；
- 协议：签名向量、11 个头、三形态解码；
- 端到端：完整跑完（含 isStandard → 尾批 → finish 顺序）、服务端字段校验、
  人脸通过、人脸拒绝即停、缺照片 `FaceRequired`、split 业务拒绝、`isCheat=Y` 不发 finish、
  token 错/签名错 → 401、REST API 生命周期与参数校验。

---

## 5. 异常处理

| 异常（Python 类） | 触发 | 行为 |
|---|---|---|
| `TransportUnknown` | 连接失败/读写超时 | **不自动重发**，报告"结果未知"（可能已入账） |
| `HttpStatusError` | HTTP 非 200 | 同上；带脱敏片段 |
| `AuthError(401)` | token 或 sign 不通过 | 立即终止 |
| `BusinessError` | HTTP 200 但 `code != 200` | 立即终止，保留 recordId 与最后确认里程 |
| `RunRejected` | `start` 返回 `canSport=N` | 带出已下发的 recordId，不发 split |
| `FaceRequired` | `runFaceStatus=Y` 且无照片源 / 缺 `randomList`/`faceTime` | 在 `start` 前或 start 后立即停止 |
| `FaceFailed` | 比对 `status != Y` / 预算耗尽 / 传输失败 | 停止：**不发**后续 split，**不发** finish |
| `RunStopped` | `isStandard != Y` 或 `isCheat=Y` | 不发尾批、不发 finish |
| `PayloadError` | 字段缺失/非单调/类型错 | `start` 之前就拒绝构造请求 |

日志与 API 输出都会**脱敏** `token / sign / content / cipherKey / faceBaseData`。

---

## 6. 边界：哪些是确认的，哪些还得抓包

必须先看 `docs/EVIDENCE_TABLE.md`。一句话版本：

- **确认（静态可复现）**：签名算法与 appsecret、SM2 公钥、信封结构、11 个头、
  split/finish/start/face 的字段集合与顺序、gzip 容器头、结束链顺序、批次规则、
  人脸判据 `data.status == "Y"`、`randomList` 单位与窗口时长规则。
- **实测（本次）**：学校目录接口可用；池州学院 `schoolUrl=https://sports.aiyyd.com:8000/`、
  `schoolId=168`；无 token 时网关返回明文 `code=401`；**路由前缀是裸路径（无 `/api`）**
  —— 依据 `/login/appLoginCHZU` 空体得业务错 `500`（越过鉴权）、`/api/login/appLoginCHZU`
  得 `401`、`/login/appLoginSLSD` 得 Spring `404`；`appLoginCHZU` 因此确认已注册并白名单放行；
  中心服务 9011 必须带 `/api` 且仅 `app/lisshtcool` 公开。
- **推断**：3.6.9 的本地 ONNX 人脸模型参与取景/特征比对（服务端是否仍独立判定未证）。
- **未验证（别当结论）**：3.6.9 是否改用 `run/splitPoints`；登录体是否需要验证码/加盐；
  服务端真实里程/配速/步频/人脸阈值；`remake` 合法取值；`isStandard/isCheat` 判定规则。

因此：

1. 本项目**没有**实现任何"绕过服务端判定"的黑科技——它只复刻客户端的**报文构造**；
2. 服务端接受度、成绩有效性一律未验证，代码里所有相关文案都写成"未验证"；
3. `mock` 模式的所有判据（aHash 人脸距离、瞬移校验、里程区间）都是**本项目自定规则**，
   只用于自测，不是云运动的规则。

---

## 7. 取证产物（可复核）

```powershell
python analysis/school_probe.py 池州              # 学校目录（未认证，实测）
python analysis/probe_matrix.py                   # 路由前缀矩阵（8000 vs 9011）
python analysis/probe_login_routes.py             # 登录路由注册情况（500/404/401 三分法）
python analysis/probe_route.py https://sports.aiyyd.com:8000
python analysis/dexstrings.py "C:\Users\user\Downloads\云运动_3.6.9.apk" analysis/apk369
python analysis/so_strings.py "C:\Users\user\Downloads\云运动_3.6.9.apk" lib/arm64-v8a/libcrs-sdk.so analysis/apk369/libcrs-sdk.arm64.strings.txt
python analysis/make_evidence.py                  # 汇总成 analysis/evidence.json
```
