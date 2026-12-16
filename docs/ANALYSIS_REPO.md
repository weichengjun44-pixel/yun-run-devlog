# 仓库逆向分析：Zirconium233/yunForNewVersion

- 仓库地址：<https://github.com/Zirconium233/yunForNewVersion>
- 本地副本：`analysis/yunForNewVersion`（master）、`analysis/dev`（develop worktree）
- 分析日期：2026-12-14
- master commit：`59e0e259d10b51e621ea2c92d561e4dcd52a6ada`
- develop commit：`15aed080b81d6ef8a41802e7fcbe9ffed2ea404e`
- develop 自述的反编译基线：**云运动 APK 3.6.6**（`work_dir/src`，不随仓库分发）

> master 分支只对 3.4.8 有效；README 明确写了"对 3.6.6 无效"。真正可用于 3.6.x 的是
> develop，本文以 develop 为准，master 仅作历史对照。

---

## 1. 目录结构与模块地图

```
README.md / docs/{USAGE,ARCHITECTURE,ROUTE_GENERATION,SCHOOL_DIRECTORY_20260913}.md
main.py          入口 + 会话（Yun_For_New）+ 线上载荷投影（_build_*_body）
yun_http.py      协议边界：信封/签名/头/解码/脱敏/异常分类/FakeTransport
yun_face.py      人脸管线：图像处理 + 质量门（APK K() 等价）+ 比对状态机 + 窗口调度
yun_route.py     deform 轨迹合成引擎（纯几何 + 上传任务表构造）
web.py           本地 Web 面板（预览轨迹、生成命令，HTTP 内部 API）
live_probe.py    只做登录 + 准入查询的探针
tools/Login.py   账号密码登录（学校目录探测 + 写回 config）
tools/getUrl_Id.py  学校目录查询（schoolUrl / schoolId）
tools/drift.py   旧轨迹漂移；tools/pace_changer.py 配速工具；tools/proxy.py 抓包辅助
tasks_fch|txl|xc/tasklist_*.json  抓包得到的任务表（打表模板）
examples/routes/deform_*.json     轨迹合成配置模板
tests/           99 项离线测试（无网络）
config.ini       设备/密钥/跑步参数
```

依赖方向：`main.py → yun_http.py`、`main.py → yun_face.py`、`tools/Login.py → yun_http`；
`yun_face` 不 import main。

---

## 2. 单请求生命周期（等价 APK 的 OkHttp 拦截器）

```
调用方
 └─ YunClient.post(router, json_text|raw_bytes)
      ├─ new_context(): uuid（默认每请求随机大写 UUID）+ utc(秒) + sign(MD5) + SM4 key
      ├─ content = SM4_ECB(b64key, json)；splitPointCheating 规则：先 gzip 再 SM4
      ├─ cipherKey = SM2( base64(sm4key) )
      │     gmssl 3.2.2 主路径，wire = base64(0x04 || C1||C3||C2)；异常时换 k 重试 3 次，
      │     仍失败退回仿射参考实现并计数 fallback_count
      ├─ headers = RequestContext.headers()（11 项，见 §4）
      └─ transport(url, data, headers, timeout)
           默认 requests.Session（清默认头，注入 okhttp UA / gzip，持久 CookieJar）
响应：decode_response() 三形态统一
     HTTP != 200 → HttpStatusException；传输异常 → TransportOutcomeUnknown（结果未知）
```

要点：

1. **通用 HTTP 层不自动重试**。状态改变类请求超时=结果未知，重放可能造成重复记录。
   唯一例外是人脸比对状态机（受窗口预算约束，终端结果不重试）。
2. **业务 code 即终端**：split/finish 解析 HTTP 200 里的 `code`，`code != 200` 立刻停止，
   后续 split/finish 一律不再发送，报告保留 recordId 与最后确认里程。
3. **结束链顺序**（二返修 S1）：`run/isStandard`（同一 finish 体）→ 必要时补发尾批 →
   `run/finish`。`isStandard != Y` 或 `isCheat == Y` 时尾批与 finish 都不发。
4. **时钟双轨**：`utc/sign` 用 epoch 秒（`client.now`）；人脸窗口与请求预算用单调时钟
   （`client.mono`），不允许互相顶替。

---

## 3. 签名与加解密

| 环节 | 算法/形态 | 代码位置 |
|---|---|---|
| 签名 | `sign = MD5("platform={p}&utc={utc}&uuid={uuid}&appsecret={md5key}")`，字段序固定（TreeMap 序） | `yun_http.md5_sign` |
| 传输加密 | 随机 16 字节 SM4 key（base64）→ SM4-ECB + PKCS7 | `yun_http.encrypt_sm4` |
| 密钥封装 | SM2 加密 **SM4 key 的 base64 文本**；wire = `base64(04‖C1x‖C1y‖C3‖C2)` | `yun_http.SM2Box.encrypt_b64` |
| 请求体 | `{"cipherKey": <sm2>, "content": <sm4>}` | `build_envelope` |
| 白名单 gzip | 仅 `run/splitPointCheating` 的 content 先 gzip（容器头 `1f 8b 08 00 | MTIME=0 | XFL=0 | OS=ff`） | `yun_http.gzip_apk` |
| 响应解码 | 明文 JSON / SM4 / SM4+gzip 三形态 | `decode_response` |
| 固定信封路线 | 登录、学校目录用配置里的固定 `cipherKey`/`cipherkeyencrypted` | `post(fixed_envelope=True)` |

关键细节：`cipherKey` 里包的是 **base64 字符串本身**，不是裸 16 字节——这一条决定了
服务端解出的明文必须再过一次 base64 才是 SM4 key。本项目 `yunrun/client.py` 按此实现，
并用本地 fixture 服务端反向验证（`tests/test_e2e.py`）。

`README` 记录的 SM2 公钥变更史：3.4.7 换过公钥；GMSSL/hutool 验签需要补 `04` 头才能被
后端正确解密（PR #75）。仓库 config 里的私钥标注"失效"（公私不配对），生产只需要公钥。

---

## 4. 请求头（11 项，顺序=APK 拦截器）

```
Content-Type: application/json        ← 无 charset 后缀
token                                  ← 用户令牌
isApp: app
deviceId                               ← 真机为 android_id 的 SHA-256（64 位小写 hex）
deviceName                             ← 真机格式 "厂商(型号)"，如 Xiaomi(M2011K2C)
version                                ← app_edition（3.6.x）
sysVersion                             ← 3.6.6 新增，裸版本名如 "14"
platform: android
uuid                                   ← 每请求随机大写 UUID（3.6.6 客户端行为）
utc                                    ← 秒级 epoch
sign                                   ← 见 §3
```

`User-Agent: okhttp/4.9.1`、`Accept-Encoding: gzip` 属 OkHttp 网络层默认头；
App 不发 `Accept`、HTTP/1.1 不发 `Connection`。

---

## 5. 接口与字段（develop 已确认部分）

| 接口 | 作用 | 请求体 | 关键响应字段 |
|---|---|---|---|
| `run/getHomeRunInfo` | 取可跑任务 | 空（`""`） | `data.cralist[0]`: `id/raType/raId/schoolId/raRunArea/raDislikes/raSingleMileageMin/Max/raCadenceMin/Max/runFaceStatus/passPointNum/points` |
| `run/start` | 建记录 | `{raRunArea, raType, raId}` 全字符串 | `data.id/recordStartTime/studentId/canSport/warnContent/faceTime/randomList` |
| `run/splitPointCheating` | 分批上传轨迹 | §5.1 | `code/msg` |
| `run/isStandard` | 结束前状态检查 | 同 finish 体 | `data.isStandard/isCheat/msg/url/list` |
| `run/finish` | 结束 | §5.2 | `code/msg` |
| `run/appFace/runFaceInfoComparison` | 人脸比对 | `{faceBaseData, recordId}` | `code` + `data.status`（`"Y"` 才算通过） |
| `run/appFace/runFaceInfo` | 人脸登记 | 同上形态 | 仓库中**无调用点**（仅存在） |
| `run/crsReocordInfo(List)` | 历史记录 | — | 响应为 SM4+gzip |
| `run/listXnYearXqByStudentId` | 学期列表 | 空 | — |
| `login/<school_route>` | 账号密码登录 | `{password, schoolId, userName, type:"1"}` | `data.token` |
| `app/lisshtcool` | 学校目录 | 空 | 学校数组（`schoolName/schoolUrl/schoolId`） |

### 5.1 splitPointCheating 体（15 键，Gson 声明序）

```
StepNumber(int) a(0) b(null) c(null) cardPointList[] crsRunRecordId(str) mileage(double,米)
orientationNum(0) runSteps(double) schoolId(str) simulateNum(0) speeds(double,min/km)
strides(double) times(long,秒) userName(str)
```

点项 `cardPointList[i]` 只有 9 个字段：`isFence(str) isMock(bool) point("lon,lat")
runMileage(double,米) runStatus(str) runStep(int,累计) runTime(long,秒) speed(str,min/km) ts(str)`。

派生关系（APK `Y1()`）：`mileage = 末点-首点`、`times = 末点-首点`、
`speeds = times/60 / (mileage/1000)`、`runSteps = StepNumber / (times/60)`、
`strides = mileage / StepNumber`。注意键名是 **`times`**，不是 `time`。

### 5.2 finish 体（全字符串，插入序）

```
[manageList] recordMileage recodeCadence recodePace deviceName sysEdition appEdition
raIsStartPoint(Y) raIsEndPoint(Y) raRunArea recodeDislikes raId raType id duration
recordStartTime remake
```

- `sysEdition = "Android_" + 版本名`；
- `remake = "0|{}"`（`BaseCheckUtil.detect` 的 `"score|evidence"`，干净设备形态）；
- `manageList` 为空时**不写该键**（APK 也不写）。

### 5.3 人脸窗口

- 开关是任务的 `runFaceStatus == "Y"`；`faceTime` 只是窗口参数，不是开关；
- `start` 下发 `randomList`（单位**公里**，客户端 `Float.parseFloat*1000` → 米）与 `faceTime`；
- 窗口 id = `recordId + 序号`；窗口总时长 = `faceTime + 4s`；`faceTime` 有 10s 下界；
- 比对成功判据：`code == 200 && data.status == "Y"`；`status != "Y"` 为终端失败，不重试；
- 外层 `code != 200` 走重试路径（最多 3 次立即重试 + 等待期每 3s 复用同一图重发）。

---

## 6. 上传调度（客户端规则）

- 批次大小来自 `passPointNum`：**< 10 回退 60**，缓存点数**严格大于**阈值时发送（→ 实际批次 `阈值+1`）；
  没有该字段时退回配置的 `split_count`（默认 10）。
- 里程上限：`raSingleMileageMax` 到达时在当段插值截断，避免 finish 里程与末点不一致。
- 踩点任务（`raDislikes > 0`）：仓库明确**不支持**自动生成，不虚构踩点列表。

---

## 7. 轨迹合成（yun_route，deform 引擎）

1. 按弧长把来源重采样成 5.5m 等间距折线；
2. 沿法线做 OU 低频游走（跨道摆动，`lane_sigma/tau/max_lane`）；
3. 叠加 x/y 二维相关漂移（定位噪声，`drift_sigma/tau`）；
4. 叠加稀疏、指数衰减的偶发大偏移（约 1.2 次/km，`jump_sigma/rate/decay`）；
5. 可选几何长度校准（`length_gain_pct`，默认 +3%）。

采样是"等时间间隔 + 等里程增量"：`n = round(target/(interval×速度))`、`Δm = target/n`、
`Δt = interval`，因此每点配速恒等于总体配速（仓库的选择）。

**本项目的差异**：按需求改成"配速与步频在合理范围内起伏"，因此用的是逐段速度序列
（正弦 + OU，夹在配速上下限内），里程按段累加后整体归一化到目标里程，仍保证
`runMileage/runTime/runStep` 严格单调且 `speed` 字段与本段严格自洽（见
`yunrun/telemetry.py` 与 `docs/EVIDENCE_TABLE.md` 的"自洽性"条目）。

---

## 8. 仓库自述的能力边界（照抄结论，别当 bug 修）

1. 人脸失败后**不自动提交**跑步数据（APK 会）——策略性偏差。
2. 人脸**注册/预登记**链路不支持（`run/getRlStatus` 与注册接口在脚本中无调用点）。
3. 断点续跑（窗口持久化）未实现；`recover_unfinished` 是纯函数、未接入运行时。
4. RetinaFace 检测模型未移植：没有检测结果时**不放行**（不默认通过质量门）。
5. 一切字段对齐只证明"与反编译证据一致"，**不证明服务端接受**。
6. 服务端还有行为层分析面（配速分布、请求节奏、TLS/HTTP 栈指纹等），不在控制范围内。
