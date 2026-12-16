# 上真机（live）操作手册

本文件只讲"怎么把 mock 变成真实跑"，以及为什么有些路走不通。证据分级见
[EVIDENCE_TABLE.md](EVIDENCE_TABLE.md)。

---

## 0. 结论先行

| 路径 | 状态 | 说明 |
|---|---|---|
| 抓包拿 token → 跑 | ✅ 可用 | 只需 4 个请求头：`token` / `deviceId` / `deviceName` / `sysVersion` |
| 账号密码登录 | ✅ 可用（fixed 信封） | 路由 `POST /login/appLogin`，`schoolId=168`，appsecret=`AUTH_KEY1=REDACTED_APP_SECRET_AUTH_KEY1`，`crypto.cipher_mode=fixed`；2026-12-15 实测 code=200 拿到 token |

---

## 1. 抓 token

### 1.0 先纠正一个事实：本校接口是 **HTTPS**

- 学校目录给的 `schoolUrl` 是 `https://sports.aiyyd.com:8000/`，实测该端口 **TLS 握手成功**
  （`ssl` 取到 1593 字节证书）；用明文 HTTP 打过去，nginx 直接回
  `400 The plain HTTP request was sent to HTTPS port`。
- 所以"普通 HTTP 代理就能看明文"只适用于**别的学校**（如合工大 `http://210.45.246.53:8080`），
  对池州学院**不成立**——普通代理只能做 CONNECT 隧道，看不到 token。

抓 token 必须让 TLS 被解开，三条路：

| 路线 | 前提 | 工作量 |
|---|---|---|
| A. PCAPdroid + 内置 TLS 解密 | App 信任用户安装的 CA（取决于 targetSdk 与 networkSecurityConfig） | 装 1 个 APK，5 分钟 |
| B. Root 手机 + 系统级 CA / 直接读 `shared_prefs` | 手机已 root | 10 分钟 |
| C. Root 模拟器里登一次 | 有带 ARM 转译的模拟器（本 APK 只有 `arm64-v8a`/`armeabi-v7a`，无 x86_64） | 1 小时+ |

### 1A. PCAPdroid（先试这条，不用 root）

1. 手机装 PCAPdroid，开启抓包 → 在设置里打开 **TLS 解密 / Decrypt HTTPS**（会提示安装它自带的 CA）；
2. 打开云运动 App，进首页翻一下；
3. 找到 `sports.aiyyd.com:8000` 的 POST：
   - 能看到明文 → 直接抄 4 个请求头（见 1B 的字段表）；
   - 导出 **PCAP 文件** → 丢给我，或用 `analysis/extract_token.py --pcap` 自动提取。
4. 若解密后看到的仍是乱码/只有 TLS 记录 → App 不信任用户 CA，转 B/C。

### 1B. 手工抄 4 个头（任何能看到明文的工具都适用）

```
token:       <很长的一串>
deviceId:    64 位小写 hex
deviceName:  Xiaomi(M2011K2C)      ← 你手机的真实值
sysVersion:  14                     ← 你手机的 Android 版本号
```

> **不要**改 `deviceName`——服务端会拿它做多机检测。`deviceId` 只有 16 位数字也能用
> （说明该账号当初是脚本登录的）。

### 1C. 接收端（已就绪）

```powershell
# 从导出的 pcap 自动提取（需已解密）
python analysis/extract_token.py --pcap 抓包.pcap

# 从粘贴的请求头文本提取
python analysis/extract_token.py --text headers.txt

# 或者直接把头交给 run_cli
python run_cli.py token --token "<token>" --device-id "<hex>" --device-name "Xiaomi(M2011K2C)" --sys-version 14
```

`analysis/extract_token.py` 已用合成 pcap 自测通过（能抽出 token/deviceId/deviceName/sysVersion/version 并写 `config.live.json`）。

> `tools/capture_proxy.py` 仍然保留，但它的适用范围是**明文 HTTP 的学校**（及 HTTPS 隧道透传）；
> 对池州学院的 TLS 业务流量看不到 token。别在这上面浪费时间。

## 2. 一条命令入库并验证

```powershell
python run_cli.py token --token "<token>" --device-id "<deviceId>" `
                        --device-name "Xiaomi(M2011K2C)" --sys-version 14
```

它会：
1. 写 `config.live.json`（`mode=live`，已填好 token 与设备身份）；
2. 立刻发一次 `/run/getHomeRunInfo` 验证；
3. 打印任务参数（里程区间、步频区间、`runFaceStatus`、`passPointNum`、打卡点数量）。

退出码：`0` 成功；`3` token 无效/过期（401）；`4` 其它协议错误。

## 3. 先干跑，再真跑

```powershell
# 只算不发，确认里程/配速/步频都在学校区间内
python run_cli.py plan -f config.live.json --distance-km 2.0 --seed 20

# 真跑（真实节奏；把 time_scale 调 2 可两倍速）
python run_cli.py run -f config.live.json
```

`run` 的结束链会照客户端顺序走：`isStandard` → 尾批（若有）→ `finish`。
任何一步 `code != 200` 都会立刻停止并保留 `recordId` 与最后确认里程。

## 4. 人脸任务（`runFaceStatus=Y`）

```jsonc
{ "face": { "enabled": true, "photo": "C:/path/你自己的正脸照.jpg" } }
```

- 照片会按客户端图像链处理（EXIF 摆正 → 宽 >720 缩到 720 → >150KB 逐级降质到 20）；
- 窗口由 `start` 下发的 `randomList`（公里）触发，预算 `faceTime + 4s`；
- `data.status != "Y"` → 立即停止，**不发**后续 split、**不发** finish；
- 本项目的照片是你的真实人脸照片，服务端若判定不一致，说明照片与注册人脸不符——
  换成本人注册时那张照片即可。

## 5. 密码登录排查记录（已解决）

> 最终结论：路由用 `login/appLogin`、appsecret 用 `AUTH_KEY1`、信封用 `crypto.cipher_mode=fixed`
> 即可登录成功（见 B17/B21/B25）。下面是之前的失败排查过程，保留作证据。

对 `https://sports.aiyyd.com:8000/login/appLoginCHZU` 试了 9 种形态（空体、固定信封、
随机信封、明文 JSON、表单、查询串、加 `schoolId` 头、`userCode` 字段变体、仓库原封信封）：

- 8 种在 `<300ms` 内返回 `{"code":500,"msg":"服务异常，请稍后重试！"}`——**连空体也是 500**，
  说明 handler 在业务判断前就抛异常；
- 唯独用仓库 `config.ini` 里原封的 `cipherkeyencrypted` 时：**nginx 等满 60s 返回 504
  Gateway Time-out**（两次复现）。即请求确实进了后端，卡在下游（大概率是学校的统一身份认证），
  不是我们密码错。

同主机对照：`/login/appLoginSLSD`、`/login/appLoginVenue` 返回标准 Spring `404 Not Found`
（路由不存在），而 `appLoginCHZU` 是应用层 500 —— 路由**存在且已注册**，只是不可用。

附带确认：配置里的 SM2 公钥在 sm2p256v1 曲线上且 `n·P = ∞`（`analysis/login_deep.py`），
所以"我们的封装格式不对"这个可能已排除；后端是按 `cipherKey` 字面值分流处理的。

结论（2026-12-14 17:10 实测更新）：上面那些 500 **是我们用错 appsecret 造成的**。
3.6.9 的 appsecret 是 libcrs-sdk.so 里的 **AUTH_KEY1 = REDACTED_APP_SECRET_AUTH_KEY1**（用 AUTH_KEY 复核 App 的 sign 不通过）。
换成它之后，服务和 App 的行为完全一致。App 在 MuMu 模拟器里成功登录（学号 REDACTED_STUDENT_ID，池州学院），
token 从 /data/data/com.yunzhi.tiyu/shared_prefs/Campus.xml 的 ACCESS_TOKEN 读出。

当前新的阻碍：学校 8000 业务接口对**本机网络出口**（家用宽带/移动）统一返回
{"code":500,"msg":"访问受限，请稍后重试！！！"} —— App 自己、我们的客户端都是同样结果，
而 9011 平台接口正常。属于服务端侧限制（疑似校内网白名单或风控），不是协议问题。

## 6. 常见问题

| 现象 | 原因 | 处置 |
|---|---|---|
| `AuthError 401` | token 过期 / 被手机端挤下线（同一账号新登录会使旧 token 失效） | 重新抓包；脚本不会自动重登 |
| `isStandard != Y` | 服务端判定本次不达标（里程/配速/步频/轨迹） | 看 `report.server_response.isStandard`；调 `run` 参数后重来 |
| `BusinessError code=500` | 服务端拒绝该批数据（非单调/位移异常/超区间） | 看 `errors` 里的 msg，检查 `route`/`run` 配置 |
| 轨迹看着像"绕圈" | `loop` 内置环线按圈扩展 | 换 `source=points`（用服务端打卡点）或自备 GeoJSON |
| 人脸一直 `N` | 照片与注册人脸不一致 | 用注册时的原照；或先去 App 里完成人脸登记 |
