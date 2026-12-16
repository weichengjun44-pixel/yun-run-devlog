# 配置说明（config.json）

所有键**未知即报错**（防止拼错键后静默走默认值）；`config_version` 可写可不写（会被忽略）。

```bash
python run_cli.py doctor -f config.json     # 校验并打印生效值
```

优先级：`命令行覆盖（--mock/--live/--time-scale） > 配置文件 > 内置默认值`。

---

## `mode`

| 值 | 行为 |
|---|---|
| `mock`（默认） | 进程内自起本地 fixture 服务端（真加密/真校验），**不碰真实学校服务器** |
| `live` | 所有请求打到 `server.base_url`，需要真实 `device.token` |

---

## `server`

| 键 | 默认 | 说明 |
|---|---|---|
| `base_url` | `https://sports.aiyyd.com:8000` | 池州学院学校服务基址（学校目录实测）。**前缀已实测为裸路径，不要加 `/api`**（EVIDENCE_TABLE B20） |
| `school_name` | `池州学院` | 仅展示/登录用 |
| `school_id` | `168` | 实测 schoolId |
| `login_route` | `appLoginCHZU` | 登录子路由。已实测在该主机注册且白名单放行（B17）；同主机 `appLoginSLSD`/`appLoginVenue` 未部署 |
| `directory_url` | `https://sports.aiyyd.com:9011/api/app/lisshtcool` | 学校目录（实测可用） |
| `timeout_connect` / `timeout_read` | `10` / `30` | 秒 |

---

## `device`（请求头身份）

| 键 | 默认 | 说明 |
|---|---|---|
| `token` | `""` | 用户令牌；`live` 模式必填（否则 401） |
| `device_id` | `""` | 头 `deviceId`。真机为 android_id 的 SHA-256（64 位小写 hex） |
| `device_name` | `Xiaomi(M2011K2C)` | 真机格式 `厂商(型号)` |
| `app_edition` | `3.6.9` | 头 `version` |
| `sys_version` | `14` | 头 `sysVersion`（裸版本号）；finish 体会自动加 `Android_` |
| `platform` | `android` | 固定 |
| `uuid_mode` | `per_request` | `per_request`=每请求随机大写 UUID（客户端行为）；`fixed`=用 `uuid` 固定值 |
| `uuid` | `""` | `uuid_mode=fixed` 时必填 |

---

## `crypto`

| 键 | 默认 | 说明 |
|---|---|---|
| `md5key` | `REDACTED_APP_SECRET_AUTH_KEY1` | appsecret（3.6.9 实测用 `AUTH_KEY1`；`pie0h…` 是旧值） |
| `public_key` | `REDACTED_PUBLIC_KEY` | SM2 公钥（base64，65 字节 04 前缀） |
| `private_key` | `REDACTED_PRIVATE_KEY` | 仅离线解密/自测用；仓库标注"失效"，生产只需公钥 |
| `cipherkey` | `REDACTED_CIPHER_KEY` | 固定 SM4 key（16 字节 base64） |
| `cipherkey_encrypted` | 见配置 | `cipherkey` 的 SM2 密文常量（来自仓库/LePao 客户端）。`cipher_mode=fixed` 时需要 |
| `cipher_mode` | `random` | `random`=每请求随机 SM4 key + SM2 封装（3.6.6 路线）；`fixed`=固定 `cipherKey` 信封（LePao/仓库常量路线，**真实服务端是否接受未验证**） |
| `empty_payload` | `sm4` | 空载荷时 `content` 的形态：`sm4`=`SM4("")`；`empty`=直接空串（LePao 客户端做法） |

---

## `run`（跑步行为）

| 键 | 默认 | 说明 |
|---|---|---|
| `distance_km` | `null` | 给了就固定里程，忽略 min/max |
| `min_distance_km` / `max_distance_km` | `2.0` / `3.0` | 未指定里程时的抽签区间 |
| `pace_min_km` | `5.6` | **配速基准**（min/km）。逐段围绕它起伏 |
| `pace_floor` / `pace_ceiling` | `3.2` / `8.5` | 配速硬边界（起伏不会越过） |
| `cadence_spm` | `168` | 步频基准 |
| `cadence_min` / `cadence_max` | `150` / `190` | 步频硬边界 |
| `pace_swing` | `0.08` | 配速起伏幅度（±8%） |
| `cadence_swing` | `0.06` | 步频起伏幅度（±6%） |
| `sample_seconds` | `1` | 采样间隔，必须 1~5（客户端按秒采样） |
| `split_count` | `10` | 无 `passPointNum` 时的批次点数 |
| `strides_m` | `0.95` | 步幅（点列无 `runStep` 时用于派生汇总） |
| `ra_type` / `ra_run_area` / `ra_id` / `school_id` | `""` | 覆盖服务端任务字段（空=用下发值） |
| `recode_dislikes` | `0` | finish 体 `recodeDislikes` |

> 起伏形态：`pace_i = clamp(base × (1 + swing·sin(2πk·i/n + φ) + 0.5·swing·OU_i))`，
> 步频与配速反相关（配速数字小=更快 → 步频更高）。两路都用不同相位与周期。

---

## `route`（路线与形变）

| 键 | 默认 | 说明 |
|---|---|---|
| `source` | `loop` | `loop`（内置闭合环）/ `geojson`（文件）/ `points`（坐标串或服务端打卡点） |
| `path` | `""` | `source=geojson` 时的 GeoJSON LineString 路径 |
| `points` | `""` | `source=points` 时的 `"lon,lat|lon,lat"` 或数组 |
| `center` | `[117.4893, 30.6574]` | `loop` 中心（**演示占位坐标**，见 EVIDENCE_TABLE C1） |
| `radius_m` | `140.0` | `loop` 平均半径（米） |
| `wobble` | `0.22` | `loop` 形状扰动（越大越不规则） |
| `rotation_deg` | `25.0` | `loop` 旋转角 |
| `vertices` | `240` | `loop` 顶点数（可选） |
| `coordinate_system` | `GCJ-02` | `GCJ-02` / `WGS84`；**不做坐标转换** |
| `seed` | `auto` | 整数或 `auto`；同 seed 结果完全一致 |
| `allowed_polygon` | `""` | 可选围栏 GeoJSON Polygon 文件；给了就逐段校验，越界直接报错 |
| `deform` | `null` | 形变参数覆盖（见下表），`null`=用引擎默认 |

### `route.deform`（偏移强度）

| 参数 | 默认 | 范围 | 含义 |
|---|---|---|---|
| `spacing_m` | 5.0 | 1–50 | 等弧长重采样间距 |
| `lane_sigma_m` / `lane_tau_m` / `max_lane_m` | 2.6 / 260 / 5.0 | 0–20 / 10–5000 / 0–20 | 法向（跨道）OU 游走强度/相关长度/硬限幅 |
| `drift_sigma_m` / `drift_tau_m` | 3.8 / 180 | 0–20 / 10–5000 | 二维定位漂移强度/相关长度 |
| `jump_sigma_m` / `jump_rate_per_km` / `jump_decay` | 12 / 1.0 / 0.90 | 0–60 / 0–20 / 0.5–1.0 | 偶发大偏移幅值/频次/逐点衰减 |
| `length_gain_pct` | 0.02 | 0–0.5 | 几何长度校准（相对来源） |

把 `lane_sigma_m`/`drift_sigma_m`/`jump_rate_per_km` 设 0 = 完全贴原路线；
调大则偏移更"像手机 GPS 抖动"，但离原路越远。所有偏移按**弧长**推进（换采样密度形状不变）。

---

## `face`

| 键 | 默认 | 说明 |
|---|---|---|
| `enabled` | `false` | 是否提供人脸源。关掉时任务 `runFaceStatus=Y` → 直接 `FaceRequired` |
| `photo` | `""` | 照片路径（JPEG/PNG） |
| `status_override` | `""` | `"Y"`/`"N"` 强制覆盖服务端开关（调试用） |
| `window_seconds` | `24` | 窗口预算（秒）；实际预算 = `faceTime + 4`（服务端给了 `faceTime` 时） |
| `retries` | `3` | 传输失败重试次数 |
| `retry_delay_s` | `1.0` | 重试间隔 |
| `resend_every_s` | `3.0` | 预留：等待期重发间隔 |

图像处理链（与客户端一致）：EXIF 摆正 → 宽 >720 缩到 720 → JPEG q90 → >150KB 时
按 80→20 逐级降质，直到 ≤150KB。`report.face_input` 会列出实际步骤。

---

## `sim`

| 键 | 默认 | 说明 |
|---|---|---|
| `time_scale` | `1.0` | `1`=真实节奏；`2`=两倍速；`0`=不等待（离线自测/压测） |

---

## 示例：两套现成配置

- `config.json`：mock 模式、2.0~2.6 km、配速 5.8、无人脸 —— `doctor`/`plan`/`run` 直接可用；
- `config.face-demo.json`：mock 模式 + `examples/face_demo.jpg` + `time_scale=0` ——
  演示人脸窗口通过与完整结束链。

切到真实服务端：

```jsonc
{
  "mode": "live",
  "device": {"token": "<抓包得到的 token>",
             "device_id": "<64 位 hex>",
             "device_name": "Xiaomi(M2011K2C)"},
  "run": {"distance_km": 2.0},
  "sim": {"time_scale": 1.0}
}
```
