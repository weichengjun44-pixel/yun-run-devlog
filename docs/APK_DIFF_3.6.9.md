# APK 3.6.9 逆向与 3.6.6（仓库基线）差异分析

- 样本：`C:\Users\user\Downloads\云运动_3.6.9.apk`（182,554,719 字节，包名 `com.yunzhi.tiyu`）
- 对照基线：仓库 develop 分支（自称反编译基线 **云运动 3.6.6**）
- 分析日期：2026-12-14
- 产出证据：`analysis/evidence.json`、`analysis/apk369/*.strings.txt`、`analysis/apk369/apk_scan.json`

## 0. 方法与边界（先看这一段）

本机没有 `java` / `jadx` / `apktool`，也没有脱壳环境。因此本次**不是**全量反编译，而是
对 APK 做**静态可验证抽取**：

| 手段 | 脚本 | 覆盖什么 |
|---|---|---|
| DEX 字符串表解析（自写 MUTF-8 parser，不解码字节码） | `analysis/dexstrings.py` | 7 个 dex 的全部字符串常量：路由、字段名、类名、日志文案 |
| `.so` ASCII 字符串抽取 | `analysis/so_strings.py` | `libcrs-sdk.so` 的密钥/常量/JNI 入口 |
| 二进制 `AndroidManifest.xml` 可读串 | `analysis/scan_apk.py` | versionName、组件名、权限 |
| 未认证 HTTP 探针 | `analysis/probe_route.py`、`analysis/school_probe.py` | 基址存在性、路由前缀、学校目录 |
| 公钥/常量正则扫描（base64 88 字符 / 128 hex） | `analysis/scan_apk.py` | SM2 公钥候选 |

**结论强度分级**（全文统一）：
`确认` = 静态可复现抽取到的字面量；`实测` = 本次真发请求得到；`推断` = 字符串/类名存在但语义需实证；
`未验证` = 无法从静态证据确定，必须抓包/实测。

---

## 1. 版本与包信息（确认）

- `AndroidManifest.xml` 中 `versionName = 3.6.9`；
- 包名 `com.yunzhi.tiyu`；7 个 dex（`classes.dex` ~ `classes7.dex`，合计约 102k 条字符串常量）；
- 关键组件（manifest 字符串）：`module.running.StepService`（计步服务）、
  `module.face.JTFaceAddActivity`（人脸登记）、`module.face.JTFaceTestActivity`、
  `facelandmarker.MyUCropActivity`、`module.ai.AiSportsActivity`；
- 依赖面：高德地图 SDK（`libAMapSDK_MAP_v10_0_600.so`）、ONNX Runtime
  （`libonnxruntime.so`）、MediaPipe tasks-vision 与 `face_landmarker.task` /
  `pose_landmarker_full.task`、`retinaface_mv1_0.25.onnx`、`w600k_mbf.onnx`。

---

## 2. 加密常量与签名（确认，全在 `libcrs-sdk.so` arm64）

`libcrs-sdk.so` 的 `.rodata` 里直接存放了平台级常量，JNI 入口为
`Java_com_yunzhi_tiyu_utils_JNI_get{PublicKey,PrivateKey,MD5Key}`：

| 常量 | 值 | 与仓库基线比对 |
|---|---|---|
| `PUBLIC_KEY` | `REDACTED_PUBLIC_KEY` | **与仓库 config `publickey` 完全一致** → 3.4.7 之后的公钥在 3.6.9 未更换 |
| `PUBLIC_KEY1` | `REDACTED_OLD_PUBLIC_KEY` | 旧公钥（仓库里被注释为"旧公钥"） |
| `AUTH_KEY` | `REDACTED_APP_SECRET_OLD`（24 字符） | **与仓库 config `md5key` 完全一致** → appsecret 未更换 |
| `AUTH_KEY1` | `REDACTED_APP_SECRET_AUTH_KEY1` | 仓库未记录；字符集与 AUTH_KEY 同源（疑为混淆/备用值），用途未验证 |
| `PRIVATE_KEY` | `REDACTED_PRIVATE_KEY` | 与仓库一致（仓库标注"失效"，公私不配对） |
| 另一条 EC 私钥（DER base64） | `MIGTAgEAMBMG...` | 3.6.9 新增可见；曲线 OID 指向 SM2，疑为设备自检/签名用途，**语义未验证** |
| `RELEASE_SIGN` | 存在（配合 `getPackageInfo(...).signatures` 做包签名校验） | 反调试/防改包逻辑仍在 |

推论（确认级）：**签名算法与密钥材料在两版之间没有变化**——`sign` 仍是
`MD5("platform=..&utc=..&uuid=..&appsecret=..")`，SM2 仍用同一把公钥封装 SM4 key。
字符串 `&appsecret=`（classes6）证明拼接格式未变。

---

## 3. 主机与路由（分层结论）

| 项 | 结论 | 级别 |
|---|---|---|
| 平台中心服务 | `https://sports.aiyyd.com:9011/api/`（dex 字面量，`app/lisshtcool` 挂在其下） | 确认 |
| 学校服务基址 | 由学校目录接口下发 `schoolUrl`，池州学院 = `https://sports.aiyyd.com:8000/`（**带尾斜杠**） | 实测 |
| 池州学院 schoolId | `168`（`schoolCode` 同为 168） | 实测 |
| 路由相对形态 | dex 里是 `run/getHomeRunInfo` 这种**无前导斜杠**的相对路径（Retrofit `@POST("run/x")`），依赖 baseUrl 的尾斜杠 | 确认 |
| 是否需要 `/api` 前缀 | **不需要**。判定依据见下方矩阵：`/login/appLoginCHZU` 空体返回业务错 `500`（越过鉴权到达 handler），`/api/login/appLoginCHZU` 返回 `401`，`/login/appLoginSLSD` 返回 Spring `404 Not Found`（dispatcher 挂在根上） | 实测（已解决） |
| 中心服务 vs 学校服务 | 9011 必须带 `/api` 且仅 `api/app/lisshtcool` 公开（其余一律 403「访问受限」）；8000 是裸前缀的学校业务服务 | 实测 |
| 鉴权层 | 受保护路由与未知路径一律 `code=401`（path-blind），响应**明文不加密** | 实测 |

> **判定技巧（本次关键）**：`/login/*` 在网关白名单里，因此
> **`500` / `404` 证明路由存在**，而 `401` 只证明"被鉴权挡住"、不代表路由不存在。
> 两次矩阵探测的原始结果：`analysis/probe_matrix.json`、`analysis/probe_login_routes.json`。

| `POST /login/<route>`（8000，裸前缀） | 响应 | 含义 |
|---|---|---|
| `appLogin` / `appLoginCHZU` / `appLoginHGD` / `appLoginAHJD` / `appLoginZJGD` / `getVerCode` | `code=500`「服务异常，请稍后重试！」 | **已注册 + 白名单放行**（空体使 handler 内部抛错） |
| `appLoginSLSD` / `appLoginVenue` | Spring `404 Not Found`（带 timestamp/status/path） | 该校服务**未部署**（dex 里有串，服务端没挂） |
| `userCheck` / `signOut` / `__no_such_login__` | `code=401` | 已注册与不存在表现一致 → 不能据此判定存在性 |
| `/api/login/appLoginCHZU` | `code=401` | 带 `/api` 走不到 login 白名单 → 前缀是裸路径 |

### 3.1 路由清单（3.6.9 dex 全量，28 条 `run/*`）

```
run/start                       run/getHomeRunInfo           run/finish
run/splitPointCheating          run/splitPoints              run/splitPointBreakpoint
run/isStandard                  run/getIsPointBreakpoint     run/pauseOrGoon
run/goonAfterStandard           run/getRunStartRemake        run/refreshTime
run/getRlStatus                 run/appFace/runFaceInfo      run/appFace/runFaceInfoComparison
run/crsReocordInfo              run/crsReocordInfoList       run/crsReocordCpInfoList
run/myInfoCrsRunInfo            run/crsIsMoringReocordInfo   run/listXnYearXqByStudentId
run/deleteCrsRunRecordById      run/addRecordAppeal          run/recordAppealList
run/getRank                     run/getRankNameList          run/rank
run/saveImage
```

与仓库（3.6.6 基线，实际使用 6 条）相比，3.6.9 **新增可见**：

- `run/splitPointBreakpoint` + `run/getIsPointBreakpoint` → 断点续跑（分段上传的另一形态）；
- `run/pauseOrGoon` → 暂停/继续；
- `run/goonAfterStandard` → 达标后继续；
- `run/getRunStartRemake` → 起跑设备自检（对应 finish 体里的 `remake`）；
- `run/saveImage`、`run/getRank*`、`run/addRecordAppeal`、`run/recordAppealList`（申诉）、
  `run/deleteCrsRunRecordById`。

登录路由（23 条）里与学校相关的是：`login/appLogin`、`appLoginAHJD`、`appLoginCHZU`、
`appLoginHGD`、`appLoginSLSD`、`appLoginVenue`、`appLoginZJGD`。
其中 `appLoginCHZU` 是**唯一可能对应池州学院**的路由（CHZU ≈ ChiZhou University），
仓库里合工大用的是 `appLoginHGD`。**归属为推断级**，需登录抓包确认。

---

## 4. 字段与数据格式（确认）

以下字符串在 `classes6.dex` 中全部存在，且与仓库 3.6.6 的 bean 字段名一一对应：

- 请求头相关：`sysVersion` / `deviceId` / `deviceName` / `isApp` / `utc` / `uuid` / `sign`；
- 任务字段：`raSingleMileageMin` / `raSingleMileageMax` / `raCadenceMin` / `raCadenceMax` /
  `runFaceStatus` / `passPointNum` / `points` / `raRunArea` / `raDislikes`；
- 跑步字段：`runStep` / `runSteps` / `isMock` / `isFence` / `runMileage` / `runTime` /
  `speed` / `recodeCadence` / `recodePace` / `canSport` / `warnContent` / `isCheat`；
- 人脸：`faceBaseData`、`randomList`、`faceTime`、`FACE_RUN_WINDOW_MODEL`
  （sqlite 建表语句里 `IS_SHOW / UPLOAD_SUCCESS / COMPARE_SUCCESS / REASON` 与仓库窗口状态机同构）；
- 结束体相关：`run/isStandard` + `RunStateBean`（`isStandard`/`isCheat`）。

**没有发现**任何字段改名或结构变化的迹象（例如不存在 `time` 与 `times` 并存的新写法、
人脸体仍然是 `faceBaseData` + `recordId` 两个键）。

---

## 5. 人脸子系统：3.6.9 相对 3.6.6 的变化（部分未验证）

3.6.6 基线（仓库 `yun_face.py` 的移植对象）：取景质量门（俯仰/偏航/滚动 + 五点几何）由
**服务端模型之外**的规则决定，检测结果需外部注入；上传为 `{faceBaseData(base64 JPEG), recordId}`，
判据 `data.status == "Y"`。

3.6.9 静态可见的新增物：

| 证据 | 含义 | 级别 |
|---|---|---|
| `assets/retinaface_mv1_0.25.onnx` + `libonnxruntime.so` | 客户端本地做人脸**检测**（RetinaFace） | 确认（文件存在） |
| `assets/w600k_mbf.onnx` | 客户端本地做人脸**特征提取**（MobileFaceNet 类模型） | 确认（文件存在） |
| `assets/face_landmarker.task` + MediaPipe | 客户端本地做**关键点/取景**判定 | 确认（文件存在） |
| 日志串 `Embedding1 ok` / `Embedding2 ok` / `Embedding2 失败` / `embedding为空` | 存在"两路 embedding 比对"的本地环节 | 推断（字符串存在，调用链未见） |
| `assets/pose_landmarker_full.task` + `AiSportsActivity` | 新增 AI 运动（动作识别）模块，与校园跑人脸链路分开 | 推断 |
| 人脸体字符串 `faceBaseData`（classes6） | 上传字段名未变 | 确认 |

**因此本项目对 3.6.9 采取的实现口径**：

1. 上传形态按 `{faceBaseData, recordId}` 实现，判据按 `code=200 && data.status=="Y"`（沿用
   3.6.6 确认结论，3.6.9 字符串未出现相反的键名）；
2. 图像预处理按 APK 图像链复刻（EXIF 摆正 → 宽 >720 缩到 720/q90 → >150KB 逐级降质 80→20）；
3. **不做本地 embedding 比对**——它是 3.6.9 客户端为了在弱网/隐私下先自检；服务端是否仍
   独立判定 `status` 需要抓包，本项目不臆造"本地特征通过即可放行"的语义；
4. 若实测发现服务端要求别的字段（如客户端 embedding），`yunrun/payload.py:build_face_body`
   是唯一改动点。

---

## 6. 与本项目实现的差异对照

| 环节 | 仓库 develop | 本项目（yunrun） | 原因 |
|---|---|---|---|
| 轨迹来源 | 抓包任务表 / 高德骑行规划 / deform 形变 | GeoJSON / 服务端打卡点 / 内置闭合环 + deform 形变 | 面向池州学院，没有现成任务表；内置环可无账号预览 |
| 配速/步频 | 全程恒定（等时间+等里程增量） | **逐段起伏**（正弦+OU，夹在上下限），总量仍归一化到目标里程 | 需求要求"配速与步频在合理范围内高低变化" |
| 偏移 | 法向 OU + 2D 漂移 + 偶发跳点 | 同思路自实现（参数可配、按弧长推进、seed 可复现） | 需求要求"主路线不变 + 可控随机偏移" |
| 加密 | 依赖 `gmssl` + `pycryptodome` | **零依赖**自实现 SM3/SM4/SM2（含标准向量自测） | 目标机只有标准库也能跑 |
| 人脸 | 依赖 Pillow + 人工检测标注 + 严格预检 | Pillow 可选；无标注也能跑（走"上传即判"路径） | 只做上传链路复刻，不做检测模型移植 |
| 服务端 | 无 | **自带 mock 服务端**（真加密、真校验、可注入失败） | 让全部逻辑可离线端到端验证 |
| 结束链 | isStandard → 尾批 → finish | 同序，同"非 Y 不发" | 与客户端一致 |
| 断点续跑 | 未实现 | 未实现（`splitPointBreakpoint` 仅记录在案） | 3.6.9 语义未验证，宁缺勿造 |

---

## 7. 仍需抓包/实测确认的清单（不要凭猜测补代码）

已由本次探针解决的：~~路由前缀~~（=裸路径，§3）、~~登录路由是否注册~~（`appLoginCHZU` 已注册且在白名单）。
仍未解决：

1. **登录体形态**：`{password, schoolId, userName, type}` 是否足够；口令是否加盐/需要
   `getVerCode` 验证码；`type` 的取值集合（需真实账号 + 抓包）。
2. **鉴权后响应形态**：`getHomeRunInfo` 是否加密（3.6.6 是加密的）、是否下发 Cookie、
   `sysVersion` 头是否被校验。
3. **3.6.9 是否改用 `run/splitPoints`**（而非 `splitPointCheating`）作为主上传口；
   若两者并存，触发条件是什么（`passPointNum` 或断点开关）。
4. **人脸**：服务端是否仍只看 `faceBaseData`；`data.status` 的取值集合；`randomList`
   的单位与是否含 0；3.6.9 客户端本地 embedding 是否会影响上传内容。
5. **`isStandard` / `isCheat` 的真实判定规则**（配速上下限、步频分布、轨迹重复度）。
6. **`remake` 的真实取值形态**（当前发 `0|{}` 是"干净设备"近似）。
7. **`AUTH_KEY1`** 是否在特定版本/渠道作为 appsecret 使用。
8. **`appLoginHGD/AHJD/ZJGD` 在池州学院主机上也是 500** —— 说明这些是平台共用注册的
   路由（不是本校专属），本校实际走哪条要抓包定（当前默认 `appLoginCHZU`）。

复核手段：`python analysis/probe_matrix.py`、`python analysis/probe_login_routes.py`
（都是空体、无凭证）、`python run_cli.py probe`、以及一次真机抓包对照
`docs/EVIDENCE_TABLE.md` 的字段表。
