# 证据分级表：哪些是确认的，哪些必须抓包

分级定义：

| 级别 | 含义 | 判定标准 |
|---|---|---|
| `confirmed` | 仓库代码 + APK 静态字面量双向印证，可在本机复现抽取 | 能指出文件/行/字符串位置 |
| `probed` | 本次真发请求得到的响应 | 有可复现命令与响应 |
| `inferred` | 字符串/类名/命名约定存在，但语义未实证 | 只有单侧证据 |
| `unverified` | 静态证据无法判定 | 必须抓包/实测 |
| `local` | 本项目自己定的规则，与云运动无关 | 不得对外宣称等价 |

---

## A. 协议与鉴权

| # | 条目 | 级别 | 证据 | 本项目处置 |
|---|---|---|---|---|
| A1 | `sign = MD5("platform=&utc=&uuid=&appsecret=")` | confirmed | 仓库 `yun_http.md5_sign`；APK 字符串 `&appsecret=` | `client.md5_sign` 同实现，单测固定向量 |
| A2 | appsecret = `REDACTED_APP_SECRET_AUTH_KEY1`（`AUTH_KEY1`） | confirmed（3.6.9 实测） | 模拟器内 3.6.9 App 的 OkHttp 日志：`sign` 用该值复核通过、用 `AUTH_KEY` 不通过；`libcrs-sdk.so` 同串 | 默认配置已改用该值 |
| A3 | `AUTH_KEY` = `REDACTED_APP_SECRET_OLD` 是旧值（仓库 3.6.6 基线/3.4.x） | confirmed | 仓库 config 与 `libcrs-sdk.so`；3.6.9 App 实发 sign 与它不符 | 保留记录，不再默认使用 |
| A4 | SM2 公钥 `REDACTED_PUBLIC_KEY` | confirmed | `libcrs-sdk.so` `PUBLIC_KEY`；仓库 config | 默认配置值 |
| A5 | SM2 密文 wire = `base64(04‖C1‖C3‖C2)` | confirmed | 仓库 `SM2Box.encrypt_b64`；本项目 65 字节点长单测 | `crypto_sm.sm2_encrypt_b64` |
| A6 | `cipherKey` 封装的是 **SM4 key 的 base64 文本** | confirmed | 仓库 `default_post`: `encrypt_sm2(sm4_key)`，`sm4_key` 本身是 base64 串 | `client.post` 按此实现（曾因包裸字节导致 mock 解密失败，已由 e2e 抓住） |
| A7 | SM4 = ECB + PKCS7 | confirmed | 仓库 `CryptSM4.crypt_ecb`（gmssl 内建 PKCS7）；3.6.9 含 hutool `SM4` 类 | `crypto_sm.sm4_encrypt/decrypt` + 标准向量单测 |
| A8 | 请求头 11 项及顺序 | confirmed | 仓库 `RequestContext.headers`；APK 字符串 `sysVersion/deviceName/isApp/utc/uuid/sign` | `client.headers` |
| A9 | `uuid` 每请求随机大写 | confirmed | 仓库注释（3.6.6 客户端行为）；本项目 `uuid4().upper()` | 默认 `device.uuid_mode=per_request` |
| A10 | `Content-Type: application/json` 无 charset | confirmed | 仓库注释 + 抓包审查记录 | 同 |
| A11 | split 的 content 先 gzip 再 SM4 | confirmed | 仓库 `gzip_apk` + 抓包验证（合工大） | `client.post(gzip_content=True)` |
| A12 | gzip 容器头 `1f8b0800|MTIME=0|XFL=0|OS=ff` | confirmed | 仓库 `_GZIP_APK_HEADER` | `payload.GZIP_APK_HEADER` + 字节单测 |
| A13 | 响应三形态（明文 / SM4 / SM4+gzip） | confirmed | 仓库 `decode_response` | 同，含单测 |

## B. 接口与字段

| # | 条目 | 级别 | 证据 | 本项目处置 |
|---|---|---|---|---|
| B1 | 路由相对路径无前导斜杠（`run/x`） | confirmed | 3.6.9 dex 字符串；仓库 `join_url` | `client.url_for` 补 `/` |
| B2 | split 体 15 键与声明序、`times` 键名、`b/c=null` | confirmed | 仓库 `ARCHITECTURE §3` + `_build_split_body`；3.6.9 dex 有 `run/splitPointCheating` | `payload.SPLIT_KEYS` + 顺序断言 |
| B3 | 点项 9 字段与类型 | confirmed | 仓库 `UpPointModel` 证据 | `payload.project_point` |
| B4 | finish 体全字符串 + `sysEdition="Android_"+v` + `remake="0|{}"` | confirmed | 仓库 `_build_finish_body`（P1 插入序） | `payload.build_finish_body` |
| B5 | finish 空 `manageList` 不写键 | confirmed | 仓库注释（P1:2560） | 同 |
| B6 | start 体三字段全字符串 | confirmed | 仓库 `start()`（HashMap<String,String>） | `payload.build_start_body` |
| B7 | 批次大小 = `passPointNum`（<10 回退 60，严格大于才发 → +1） | confirmed | 仓库 `upload_batch_size` 逻辑 | `engine` 同规则 |
| B8 | 结束链顺序 isStandard → 尾批 → finish | confirmed | 仓库 `_finish_state_check` / SportRunMapActivity 证据 | `engine._run` 同序 |
| B9 | `canSport=="N"` 是拒绝，且 recordId 已下发 | confirmed | 仓库 `RunNotPermittedError` | `client.start` 抛 `RunRejected` 并带 record_id |
| B10 | 人脸体 `{faceBaseData, recordId}` | confirmed | 仓库 `build_compare_body`；3.6.9 dex `faceBaseData` | `payload.build_face_body` |
| B11 | 人脸成功判据 `code=200 且 data.status=="Y"` | confirmed | 仓库 `compare_once` | `engine._do_face` |
| B12 | `randomList` 单位公里 ×1000 → 米，窗口 id = recordId+序号 | confirmed | 仓库 `windows_from_random_list` | `engine._make_windows` |
| B13 | `faceTime` 有 10s 下界、窗口总时长 `faceTime+4s` | confirmed | 仓库 `FACE_TIME_FLOOR` / `WINDOW_LEAD_SECONDS` | `engine._do_face`（+4s 语音引导） |
| B14 | 登录体 `{password, schoolId, userName, type:"1"}` | confirmed | 仓库 `tools/Login.py` | `payload.build_login_body` |
| B15 | 学校目录接口 `POST /api/app/lisshtcool`（空体+3 头） | confirmed | 仓库 `getUrl_Id.py`；本次实测 200 | `analysis/school_probe.py` |
| B16 | 池州学院 `schoolUrl=https://sports.aiyyd.com:8000/`、`schoolId=168` | probed | 本次目录接口实测 | 默认配置 |
| B17 | **池州学院实际登录路由是 `login/appLogin`**（不是 `appLoginCHZU`） | probed（模拟器实测） | 3.6.9 App 在选择池州学院后发出的登录请求是 `POST https://sports.aiyyd.com:8000/login/appLogin`（OkHttp 日志，301 字节体）；`appLoginCHZU` 虽已注册但 App 不使用 | 默认 `server.login_route=appLogin` |
| B18 | 3.6.9 新增 `splitPointBreakpoint` / `pauseOrGoon` / `goonAfterStandard` / `getRunStartRemake` / `saveImage` / 申诉类 | confirmed（存在性） | dex 路由清单 | 未实现；仅在文档登记 |
| B19 | 3.6.9 是否改用 `run/splitPoints` 作为上传口 | unverified | 该路由存在，但触发条件未知 | 本项目用 `splitPointCheating`（与 3.6.6 确认结论一致） |
| B20 | 路由前缀：池州学院服务为**裸路径**（无 `/api`） | probed（已解决） | `/login/appLoginCHZU` → `500 服务异常`（白名单内、路由存在）；`/api/login/appLoginCHZU` → `401`；`/login/appLoginSLSD` → Spring `404 Not Found`（证明 dispatcher 挂在根上，不在 `/api` 下） | 默认 `base_url=https://sports.aiyyd.com:8000` 不加前缀；`run_cli.py probe` 可复核 |
| B20b | 中心服务（9011）必须带 `/api`，且只有 `app/lisshtcool` 公开，其余 403「访问受限」 | probed | `/api/app/lisshtcool` 200；`/login/appLoginCHZU`、`/run/*`（两种前缀）均 403 | 仅用于学校目录查询 |
| B21 | 账号密码登录**可用**（路由 `login/appLogin` + appsecret `AUTH_KEY1`）；此前的 500/超时是我们用错了 appsecret 与路由 | probed（模拟器实测） | 2026-12-14 17:06 模拟器内 App 用该路由登录成功、拿到 token；此前用 `appLoginCHZU` + 旧 appsecret 的尝试全部失败 | `server.login_route=appLogin`、`crypto.md5key=AUTH_KEY1` |
| B22 | `LoginBean` 是**响应** bean（`token/isAuth/failCount/totalCount/type/schoolInfo`），请求体字段名与仓库 `{password,schoolId,userName,type}` 一致（`UserInfoBean`/`AppUserBean` 同名字段） | confirmed | `analysis/dex_class.py` 直接读 class_data：字段声明取自 `classes6.dex` | `payload.build_login_body` 保持四个字段 |
| B23 | 学校 8000 业务接口有频率限制：超限返回 `code=500 "访问受限，请稍后重试！！！"`，登录接口超限返回 HTTP 429 `{"code":429,"msg":"请求失败，请稍后重试"}` | probed | 模拟器内 App 与纯 Python 客户端在同一时段都收到同样响应；模拟器登录时 429 | 客户端应退避重试、控制并发 |
| B21b | 服务端真实里程/配速/步频/人脸阈值 | unverified | 无任何服务端侧证据 | 全部标 `local`，见 C 段 |
| B24 | 本部署登录路径不带 `/m-api` 前缀（`/m-api/login/appLogin` 未白名单） | probed | `/m-api/login/appLogin` → 网关 401；`/login/appLogin` → 业务 500（空体）；iOS 仓库 `ship-it-sign/yunyundong` 的 `/m-api` 是另一套部署 | 不使用 `/m-api` |
| B25 | 仓库/LePao 客户端使用**固定 cipherKey 常量**（`BGfbs…gqQ==`，SM4 key 固定 `JXhWGZjm…`） | observed（客户端代码） | 仓库 `yunyundong_full.py` 的 `CIPHER_KEY`/`SM4_KEY` 常量；Android App 日志里的 cipherKey 每次不同（随机 SM2 封装） | 新增 `crypto.cipher_mode=fixed|random` 与 `empty_payload`；2026-12-15 实测 fixed 登录 / 业务请求均 code=200 |
| B26 | `isStandard` 五项判据文案 | probed | 2026-12-15 实测 `data.list`：至少跑2.4公里 / 平均步频在60步/分钟和350步/分钟之间 / 配速应在3.0min/km和10.0min/km之间; / 踩点数至少3个点 / 人脸认证次数不足或未通过 | 引擎按 `isCheat` 优先、`isStandard != Y` 停止守卫 |
| B27 | **3.6.9 人脸比对体 `recordId` 是 face_window_id**：`"" + 基础记录 id + 窗口序号`，**窗口序号从 1 开始**（无分隔符，如 `...1`、`...2`），不是基础记录 id | confirmed（2026-12-15 修正） | APK 3.6.9 `classes6.dex`：`JTFaceCompareActivity.e0()` 取 intent `face_window_id` 放入 `HashMap["recordId"]`；`SportRunMapActivity.d2()` 在循环内先 `add-int/lit8 v0,v0,+1` 再 `StringBuilder.append(v0)` 后 `setIdStr`，`E2()` `putExtra("face_window_id", I1)`；`Z1()/t2()` 触发时 `I1 = getIdStr()`。此前把 22b 指令的解码操作数顺序看反，误判为 0-based | `_make_windows` 改为 `"%s%d" % (id, i+1)`；`tests/test_app369_alignment.py` 断言 `%s1`/`%s2` |
| B28 | 比对成功 ≠ isStandard 人脸项通过 | probed | 未结束记录 `REDACTED_RECORD`：基础 id 追加 3 次、窗口 idStr 各 1 次，均 `code=200` / `data.status=Y` /「匹配成功」，随后 `isStandard` 第五项仍 N | 判定不只是“成功次数累加”；事后补传无效，必须按 App 时序在窗口触发时带 idStr 比对（下一次实跑验证） |
| B29 | 点项 `ts` = 开始时刻秒级 epoch + 已跑秒数（不是恒定 `"0"`） | confirmed（仓库实现）+ probed（字段存在） | `analysis/dev/main.py:1050/1148` `str(epoch+elapsed)`；3.6.9 `UpPointModel` 含 `ts` 字段 | 引擎批量上传前逐点写 `point["ts"] = record_epoch + runTime`（`_record_epoch` 解析 `recordStartTime`，失败退回当前时间） |
| B30 | 批次阈值优先取 **start 响应** 的 `passPointNum`（`"60"` → 阈值 60 → 每批 61 点；`<10` 回退 60） | probed + confirmed | 2026-12-15 start 响应 `passPointNum="60"`；`SportRunMapActivity:4345/4351/4189` 与 `main.py:622-634` 规则 | 引擎改为 `start_data.passPointNum` 优先，缺失回退任务字段 / `run.split_count`；实测 871 点 → 14 整批 + 尾批（原 10 点/批为 87 批） |
| B31 | 3.6.9 finish 体在 17 键之后追加 `extra` / `appNoQualifiedReason` / `recordEndTime` | confirmed（存在性） | 3.6.9 `SportRunMapActivity.S1(DZ)`：`remake` 后 `put("extra", BaseCheckUtil$CheckResult.extra)`、`put("appNoQualifiedReason", N1)`、`put("recordEndTime", 当前时间)` | 引擎暂保持 17 键基线；实测不含这三键时 `isStandard` 其余四项仍 Y，非阻断 |
| B32 | 第 2–4 跑第 2 个窗口「人脸认证状态异常」的真因是 `face_window_id` 用了 0-based（`base0`/`base1`），不是里程余量不足；3.6.9 正确形态是 1-based（`base1`/`base2`） | confirmed（2026-12-15 修正） | 第 4 跑（`REDACTED_RECORD`，randomList=[0.7,1.7]）：第 1 窗发 `base0` → status=Y，第 2 窗发 `base1` → status=N「人脸认证状态异常」。事后探针：`base0` 配任意照片 → Y（通用匹配，不计窗口）；`base1`/`base2` → N（记录已异常）。第 5 跑改用 `base1`/`base2`，两个窗口均 attempts=1、status=Y | `_make_windows` 用 `i+1`；保留 `FACE_WINDOW_MARGIN_M=60m` 先 flush 再比对（第 5 跑验证可行） |
| B33 | `start` 下发的 `randomList` 每次随机 | probed | 同一任务 1155 三次 start：`[0.4,1.2]`、`[1.1,2.2]`、… | 窗口与 idStr 必须按当次 start 响应动态生成 |
| B34 | 2.4 km 全链路跑通：836 点全上传、两个窗口各 attempts=1 / status=Y、`isStandard="Y"`（“本次跑步已满足要求”）、`/run/finish` code=200 | probed | 记录 `REDACTED_RECORD`（randomList=[0.8,1.9]，recordStartTime=2026-12-15 22:21:47，recordEndTime=22:35:55，duration=835s，recodePace=5.8，recodeCadence=164，recodeDislikes=5）；face id `...21`/`...22` 均 Y；finish `code=200` | 1-based face_window_id + 60m flush 余量 + 5/5 打卡点 + 双照片（`3e886…jpg` 与 `bd696…jpg`） |
| B35 | 服务端每天 06:00–22:00 之外完赛成绩不合格；`finish` 仍 code=200 但 msg=“很抱歉你当前跑步成绩不合格，别灰心”，详情 `isQualified="2"`、`noQualifiedReason="跑步时间不在每天规定时间06:00到22:00内;"` | probed | 记录 `REDACTED_RECORD`：start 响应已带 `warnContent`；`crsReocordInfo` 详情确认 `isQualified="2"` | 需要在 06:00–22:00 内再跑一次才能计入成绩；协议/人脸问题已无阻塞 |

## C. 本项目自定义（`local`，不得对外宣称等价于云运动）

| # | 条目 | 说明 |
|---|---|---|
| C1 | 池州学院默认环线中心 `[117.4893, 30.6574]`、半径 140m | 演示占位坐标，与真实校园可跑区无关；正式使用请给 GeoJSON 或围栏 |
| C2 | 配速起伏幅度 `pace_swing=0.08`、步频 `cadence_swing=0.06` | 本项目参数，服务端是否接受未验证 |
| C3 | mock 服务端的里程/配速/步频/瞬移校验 | 自定规则，用于自测，不是云运动规则 |
| C4 | mock 人脸判据 = 8×8 aHash 汉明距离 ≤10 | 占位实现，**不是**人脸识别 |
| C5 | 内置 `loop` 路线形状（椭圆 + 两级谐波） | 为使"无账号也能预览"，不代表真实跑道 |
| C6 | **YG 规则（2026-12-15）**：目标距离 2.4 km；全部打卡点必须命中；两个随机人脸窗口在 2.4 km 前触发；每窗口必须用不同照片素材，同一照片比对会被判失败 | 引擎：`distance_km=2.4`；`_dislike_hits == len(manage_list)` 才允许 start；`face.photos` 按窗口 index 取图、不足 `min_photos=2` 或素材内容重复时在 start 前拒绝；等待 YG 提供足量素材后重跑 |
| C7 | **YG 规则（2026-12-15）**：配速限制在 3~10 min/km；跑步时配速要有随机变量；路线要加随机变量，不能直线跑完 | 引擎：配速上下限取 `run.pace_floor/ceiling` ∩ 任务 `raPaceMin/raPaceMax`（当前 3.5~8.0 ⊂ 3.0~10.0）；telemetry 配速 = 正弦 + OU 噪声 + 逐秒白噪声，逐点夹回区间；每次实跑 `seed=auto` 时随机生成 seed 用于路径形变 + 配速/步频；离线 3 次随机 seed 抽查：打卡点 5/5，配速 4.80~6.82 min/km，步频 163.8~166.1 |

## D. 自洽性（本项目内部必须成立，已由单测锁定）

| # | 约束 | 测试 |
|---|---|---|
| D1 | 点列 `runMileage`/`runTime`/`runStep` 严格非递减 | `test_distance_time_consistency` |
| D2 | 每段 `speed` 字段 = `Δt/60/(Δm/1000)`（两位小数） | 同上 |
| D3 | 总里程 == 目标里程（±0.5%）；总时长 == 里程×配速 | 同上 |
| D4 | 配速/步频确有起伏且落在配置上下限内 | `test_pace_and_cadence_vary_within_reason` |
| D5 | 同 seed 轨迹完全一致；不同 seed 形状不同 | `test_deform_is_deterministic_and_bounded` |
| D6 | 形变偏移有界（逐点离源折线 < 60m） | 同上 |
| D7 | split 体字段集合/顺序/类型固定 | `test_split_body_order_and_types` |
| D8 | 结束链顺序、非 Y 不发尾批/finish | `test_is_cheat_stops_before_finish`、`test_run_lifecycle` |
| D9 | 人脸失败/超时后不发 finish | `test_face_window_reject_stops_run` |
