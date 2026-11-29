# Camera trap ↔ backend contract (HTTP)

Status: **v1 draft**, implemented by `mosqai-backend` and `mosqai-device`.
For Phase A traps (ESP32-CAM only). Devices talk to the backend, never to the AI
service.

## Credentials

Each device has an id (`MSQ-001`) and a secret device key (`mqk_…`), issued when
an authority admin registers it. Every request sends both:

```
X-Device-Id: MSQ-001
X-Device-Key: mqk_...
```

The backend stores only a hash of the key. A new key can be issued at any time;
the old one stops working immediately.

## `GET /v1/ingest/ping`

Start-up check. `200 {"deviceId":"MSQ-001","ai":"up"}` (`ai`: `up`, `down` or
`not_configured`).

## `POST /v1/ingest/frames`

`multipart/form-data` with one field, `file`: a JPEG (PNG and WebP are also
accepted), at most 5 MB. Send about once an hour.

`201`:

```json
{ "deviceId": "MSQ-001", "detected": 2, "newMosquitoes": 1, "total": 2, "captureId": "…" }
```

- `detected`: mosquitoes visible in this picture.
- `newMosquitoes`: counted now. A mosquito is counted once, after most of the
  recent pictures show it.
- `total`: counted since the trap was last emptied.
- `captureId`: set when the picture was saved because it added a catch.

| Status | Meaning | The device should |
| --- | --- | --- |
| 400 | Not a picture, or no `file` field | send the next one as usual |
| 401 | Unknown device or wrong key | stop retrying quickly; the key needs fixing |
| 413 | Larger than 5 MB | lower the resolution |
| 422 | The picture could not be read | send the next one as usual |
| 429 | Sending too fast | wait |
| 503 | AI service unavailable | retry in a few minutes |

## Who receives the data

The device's owner sees it in the mobile app. Authority staff see every device in
the dashboard, by device id and area, without the owner's identity.
