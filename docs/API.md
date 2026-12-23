# API 契约

## `GET /health`

返回部署实例的健康状态。

```json
{ "status": "ok", "service": "aurora-piano-studio", "version": "2026.12" }
```

## `POST /api/v1/score/parse`

接收 `multipart/form-data` 的 `file` 字段，支持 `.musicxml`、`.xml`、`.mxl` 和 `.mid`。服务端只负责解析与校验，不保存用户上传文件。

成功响应：

```json
{
  "format": "musicxml",
  "duration": 92.4,
  "tracks": 2,
  "events": [
    { "track": 0, "pitch": 60, "velocity": 0.8, "start": 0, "duration": 0.5 }
  ]
}
```

错误响应统一为：

```json
{ "error": { "code": "UNSUPPORTED_FORMAT", "message": "Only MusicXML and MIDI are accepted" } }
```

## `GET /api/v1/score/:id/events`

按时间范围返回事件。`from` 和 `to` 是秒，`track` 可重复传递以筛选声部。

```text
/api/v1/score/demo/events?from=12&to=24&track=0&track=1
```

响应中的事件字段与 README 的标准化模型一致。服务端不返回私有音色、前端预设或用户身份信息。

## 播放器内部事件

前端模块之间使用 `score:loaded`、`transport:changed`、`note:on` 和 `note:off` 四类事件。事件载荷必须带 `source` 字段，便于定位解析器、音频调度器和渲染器之间的错误。
