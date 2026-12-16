# API 文档（yunrun REST API）

- 默认监听：`http://127.0.0.1:8787`
- 协议：JSON in / JSON out，`Content-Type: application/json`
- 启动：`python run_cli.py api -f config.json --port 8787`
- `mode=mock` 时，服务内部会自起一个**真实加密**的本地 fixture 服务端（`/api/mock/status` 可见其地址）；
  `mode=live` 时所有请求打到 `config.server.base_url`。

## 0. 通用

### 成功响应

```json
{"ok": true, ...}
```

### 失败响应（HTTP 状态码同时置位）

```json
{"ok": false, "error": {"type": "bad_request", "message": "..."}}
```

| HTTP | `error.type` | 触发条件 |
|---|---|---|
| 400 | `bad_request` | 参数越界/JSON 非法/配置错（如 `distance_m=-5`） |
| 401 | `auth` | 服务端 `code=401`（token 或 sign 不通过） |
| 409 | `FaceRequired` / `FaceFailed` / `RunStopped` | 业务性停止（见 §4） |
| 502 | `protocol` | HTTP 非 200、解码失败、传输结果未知 |
| 500 | 异常类名 | 未预期错误（附 `trace` 前 3 帧） |

---

## 1. `GET /api/health`

```json
{"ok": true, "mode": "mock", "version": 1, "time": "2026-12-14T11:52:03"}
```

## 2. `GET /api/config`

返回脱敏后的运行配置（`crypto` 段只回 `<set>`/空）。

## 3. `GET /api/evidence`

返回证据分级表（与 `docs/EVIDENCE_TABLE.md` 同结论），`level ∈ confirmed|probed|observed|inferred|unverified`。

```json
{"ok": true, "evidence": [{"item": "sign = MD5(...)", "level": "confirmed", "source": "..."}]}
```

## 4. `GET /api/plan` / `POST /api/plan` — 只算不发

预览路线与遥测，**不建记录、不发任何业务请求**。

| 参数 | 类型 | 说明 |
|---|---|---|
| `distance_m` | number | 目标里程（米），10~50000 |
| `pace_min_km` | number | 配速基准（min/km），需在 `run.pace_floor~pace_ceiling` |
| `cadence_spm` | number | 步频基准 |
| `seed` | int | 随机种子（同种子可复现） |
| `source` | string | `loop` / `geojson` / `points` |
| `path` | string | `source=geojson` 时的文件路径 |
| `points` | string/array | `source=points` 时的坐标串 |
| `deform` | object | 形变参数覆盖（见 CONFIG §route.deform） |

响应：

```json
{"ok": true, "plan": {
  "route": {"points": 550, "length_m": 2808.07, "coordinate_system": "GCJ-02",
            "source": "campus-loop×3圈", "seed": 141620747},
  "summary": {"points": 737, "duration": 736, "recordMileage": 2.116,
              "recordMileage_m": 2115.921, "recodePace": 5.797,
              "recodeCadence": 175.27, "pace_min_seen": 5.18,
              "pace_max_seen": 6.59, "interval_s": 1, "strides_m": 0.9841},
  "geometry": {"type": "FeatureCollection", "features": ["..."]},
  "points": [{"point": "117.49097915,30.65807356", "runMileage": 0.0,
              "runTime": 0, "runStep": 0, "speed": "0.0", "runStatus": "1",
              "isFence": "Y", "isMock": false, "ts": "0"}]
}}
```

## 5. `POST /api/runs` — 起一次模拟跑（异步）

```json
{
  "distance_m": 2100,
  "pace_min_km": 5.8,
  "cadence_spm": 168,
  "seed": 20261214,
  "source": "loop",
  "time_scale": 0,
  "face_photo_path": "C:/path/me.jpg"
}
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `distance_m` | 否 | 不给则按 `run.min/max_distance_km` 抽签 |
| `pace_min_km` / `cadence_spm` | 否 | 逐段起伏的**基准值** |
| `seed` | 否 | 路线与遥测的随机种子 |
| `source` / `path` / `points` / `deform` | 否 | 覆盖配置里的路线来源与形变 |
| `ra_run_area` / `ra_type` / `ra_id` | 否 | 覆盖服务端任务字段（默认用 `getHomeRunInfo` 下发值） |
| `task` | 否 | 直接注入任务 dict（离线调试用，跳过 `getHomeRunInfo`） |
| `time_scale` | 否 | 时间倍率：`1`=真实节奏，`0`=不等待（自测） |
| `face_photo_path` | 否 | 人脸照片路径（任务 `runFaceStatus=Y` 时必需） |
| `face_photo_b64` | 否 | 同上，base64 内联（落地到 `work/face_<id>.jpg`） |
| `face_enabled` | 否 | `false` 时不带人脸源（用于验证 `FaceRequired` 分支） |

响应 `202`：

```json
{"ok": true, "run": {"id": "5bdfbb268463", "state": "running", "stage": "home",
                     "progress": 0.0, "created": 1797219785.34, "log": []}}
```

## 6. `GET /api/runs` / `GET /api/runs/{id}` — 查询

```json
{"ok": true, "run": {
  "id": "5bdfbb268463", "state": "done", "stage": "done", "progress": 1.0,
  "log": [{"t": 0.1, "stage": "planned", "message": "路线与遥测已生成"}],
  "report": {
    "ok": true, "stage": "done", "record_id": 900001,
    "plan": {"route": {}, "summary": {}, "distance_m": 2115.9},
    "summary": {"recordMileage": 2.116, "recodePace": 5.797, "recodeCadence": 175.27},
    "faces": [{"id": "900001-0", "km": 0.25, "status": "Y", "attempts": 1}],
    "batches": 68, "uploaded_points": 748,
    "last_confirmed_mileage_m": 2115,
    "errors": [],
    "server_response": {"start": {}, "isStandard": {}, "finish": {}}
  }}}
```

`state ∈ running | done | failed`；`failed` 时 `report.errors` 里是
`异常类名: 消息`（例如 `FaceFailed: 人脸比对未通过（data.status='N'…）`）。

## 7. `POST /api/runs/{id}/cancel`

```json
{"ok": true, "cancelled": "5bdfbb268463"}
```

取消是**协作式**：停止后续上传与 sleep，但已发出的请求不回滚（与"结果未知"语义一致）。

## 8. mock 专用

### `GET /api/mock/status`

```json
{"ok": true, "mock": {"base_url": "http://127.0.0.1:58571", "calls": 141, "records": 1,
                      "warnings": [],
                      "records_detail": {"900001": {"mileage": 2115.9, "batches": 68,
                                                    "finished": true, "faces": [...]}}}}
```

### `POST /api/mock/fail` — 失败注入

```json
{"failures": {"/run/splitPointCheating": {"code": 500, "msg": "服务端拒绝"},
              "/run/isStandard": {"code": 200, "data": {"isStandard": "N", "isCheat": "Y"}}}}
```

`"*"` 作为通配路径。用于验证停止分支（本项目对"业务拒绝即停"有单测覆盖）。

---

## 9. 调用示例

PowerShell：

```powershell
# 预览
Invoke-RestMethod http://127.0.0.1:8787/api/plan?distance_m=2100`&seed=7

# 起跑（不等待，便于自测）
$run = Invoke-RestMethod -Method Post http://127.0.0.1:8787/api/runs `
  -ContentType 'application/json' `
  -Body '{"distance_m":2100,"seed":7,"time_scale":0,"face_photo_path":"D:/跑课/yun-run/examples/face_demo.jpg"}'
$run.run.id

# 查询
Invoke-RestMethod ("http://127.0.0.1:8787/api/runs/" + $run.run.id) | ConvertTo-Json -Depth 8
```

Python：

```python
import json, time, urllib.request

def post(path, body):
    req = urllib.request.Request("http://127.0.0.1:8787" + path, method="POST",
                                 data=json.dumps(body).encode(),
                                 headers={"Content-Type": "application/json"})
    return json.load(urllib.request.urlopen(req))

run = post("/api/runs", {"distance_m": 2100, "seed": 7, "time_scale": 0})
run_id = run["run"]["id"]
while True:
    info = json.load(urllib.request.urlopen("http://127.0.0.1:8787/api/runs/" + run_id))["run"]
    if info["state"] in ("done", "failed"):
        break
    time.sleep(1)
print(info["report"]["summary"])
```

---

## 10. 术语与字段单位

| 字段 | 单位 | 备注 |
|---|---|---|
| `runMileage` | 米（double） | 递增累计 |
| `runTime` | 秒（long） | 递增累计 |
| `runStep` | 步（int） | 递增累计 |
| `speed` | **min/km**（字符串，两位小数） | 名字叫 speed，实际是配速（APK 同） |
| `recordMileage` | 公里（finish 体，两位小数字符串） | 与 `summary.recordMileage_m/1000` 一致 |
| `randomList` | 公里 | ×1000 → 米用于窗口判定 |
| `faceTime` | 秒 | 窗口总时长 = `faceTime + 4` |
