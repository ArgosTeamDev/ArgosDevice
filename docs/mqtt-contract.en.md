🇪🇸 [Español](mqtt-contract.md) | 🇬🇧 English

# MQTT Contract

> English translation of [mqtt-contract.md](mqtt-contract.md). If the two versions differ, the Spanish version prevails.

> Status: draft v0.1
> Owners: Hardware (Matias and Aldo), Software (David and Ari)
> Rules: Any change to this document must go through a pull request approved by both teams.

This contract defines how the wristband and the backend communicate through the MQTT broker (Mosquitto): topics, message formats, delivery guarantees, behavior rules and security.

## 1. Scope

It does not cover the REST API (see `docs/api.md`) or how data is stored (see `docs/data-model.md`).

## 2. Conventions

| Topic | Rule |
|---|---|
| Encoding | JSON (UTF-8) |
| Field names | snake_case |
| Dates and times | ISO 8601 in UTC with Z, for example `2026-11-28T06:15:00Z`. If the wristband has no reliable clock, `ts` is `null` and the backend uses the time of reception |
| Wristband identifier | `device_code`: 12 lowercase hexadecimal characters, derived from the board's MAC address, for example `a1b2c3d4e5f6` |
| Version | Every message carries `"v": 1`. A change that breaks compatibility increases the version |
| Message identifier | `msg_id`: unique per message sent by a sender. The wristband uses the form `"<device_code>-<counter>"` and the backend uses `"srv-<counter>"` in commands. The counter must survive restarts (non-volatile memory on the wristband, database on the backend) |
| Personal data | Never in messages: no names, phone numbers or addresses. The backend links the `device_code` to a person |
| Units | Degrees for coordinates, meters for distances, percent for battery, dBm for signal strength |

## 3. Topic map

Pattern: `wristband/{device_code}/{channel}`

| Topic | Direction | QoS | Retained | Purpose |
|---|---|---|---|---|
| `wristband/{device_code}/events` | wristband → backend | 1 | No | Falls, SOS, low battery |
| `wristband/{device_code}/location` | wristband → backend | 0 | No | GPS points |
| `wristband/{device_code}/status` | wristband → backend | 1 | **Yes** | Connection, battery, firmware |
| `wristband/{device_code}/commands` | backend → wristband | 1 | No | Reminders, configuration |
| `wristband/{device_code}/responses` | wristband → backend | 1 | No | Acknowledgement of a command |

Subscriptions:

- **Backend:** `wristband/+/events`, `wristband/+/location`, `wristband/+/status`, `wristband/+/responses`
- **Wristband:** only its own `wristband/{device_code}/commands`

## 4. Messages

### 4.1 Events: `wristband/{device_code}/events`

```json
{
  "v": 1,
  "msg_id": "a1b2c3d4e5f6-000042",
  "type": "fall_detected",
  "ts": "2026-11-28T06:15:00Z",
  "data": {
    "cancel_window_s": 20
  }
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `v` | integer | yes | Contract version |
| `msg_id` | string | yes | Unique message identifier (used to discard duplicates) |
| `type` | string | yes | See the event types below |
| `ts` | string or `null` | yes | Moment the event occurred |
| `data` | object | yes | Data specific to each type; `{}` if there is none |

**Event types**

| `type` | When it is sent | `data` |
|---|---|---|
| `fall_detected` | A possible fall is detected and the 20 s cancellation window starts | `{ "cancel_window_s": 20 }` |
| `fall_confirmed` | The window ended without cancellation: the alert must go out | `{ "ref_msg_id": "<msg_id of fall_detected>" }` |
| `fall_cancelled` | The person cancelled during the window | `{ "ref_msg_id": "<msg_id of fall_detected>" }` |
| `sos` | The SOS button was held for 3 s | `{}` |
| `low_battery` | The battery dropped below the threshold | `{ "battery_pct": 15 }` |

The backend only creates a caregiver alert for `fall_confirmed` and `sos`. `fall_detected` is stored for the history.

### 4.2 Location: `wristband/{device_code}/location`

```json
{
  "v": 1,
  "msg_id": "a1b2c3d4e5f6-000043",
  "ts": "2026-11-28T06:15:30Z",
  "lat": 20.659698,
  "lon": -103.349609,
  "accuracy_m": 8,
  "fix": true
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `lat`, `lon` | number or `null` | yes | Coordinates. `null` when `fix` is `false` |
| `accuracy_m` | number or `null` | yes | Estimated accuracy in meters |
| `fix` | boolean | yes | `true` if the GPS has a valid position |

The example values are fictional. The sending frequency is **to be defined** (see open decisions).

### 4.3 Status: `wristband/{device_code}/status` (retained)

```json
{
  "v": 1,
  "ts": "2026-11-28T06:15:00Z",
  "online": true,
  "battery_pct": 87,
  "wifi_rssi_dbm": -60,
  "firmware": "0.1.0"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `online` | boolean | yes | `true` when connected |
| `battery_pct` | integer | if `online` | From 0 to 100 |
| `wifi_rssi_dbm` | integer | if `online` | Wi-Fi signal strength (RSSI) in dBm. Negative value, normally between -100 and -30 |
| `firmware` | string | if `online` | Semantic version |

**Last Will (registered on connect):**

- Topic: `wristband/{device_code}/status`
- Message: `{ "v": 1, "online": false }`
- QoS 1, retained: yes

The broker publishes it if the wristband disconnects without warning. When it reconnects, the wristband publishes its status with `online: true`, which replaces the retained message.

### 4.4 Commands: `wristband/{device_code}/commands`

```json
{
  "v": 1,
  "msg_id": "srv-000001",
  "cmd": "reminder_set",
  "data": {
    "reminder_id": "r-12",
    "time": "08:00",
    "text": "Medication",
    "repeat": "daily"
  }
}
```

| `cmd` | Purpose | `data` |
|---|---|---|
| `reminder_set` | Create or update a reminder | `reminder_id`, `time` (`HH:MM`, local time), `text`, `repeat` (`once`, `daily`, `weekly`) |
| `reminder_delete` | Delete a reminder | `reminder_id` |
| `config_set` | Change parameters | for example `location_interval_s` |
| `ping` | Check that the wristband responds | `{}` |

The geofence is evaluated by the **backend**, so for now there is no geofence command toward the wristband.

### 4.5 Responses: `wristband/{device_code}/responses`

```json
{
  "v": 1,
  "ref_msg_id": "srv-000001",
  "ok": true
}
```

On failure:

```json
{
  "v": 1,
  "ref_msg_id": "srv-000001",
  "ok": false,
  "error": { "code": "invalid_data", "message": "time must be HH:MM" }
}
```

| `error.code` | Meaning |
|---|---|
| `unknown_command` | The `cmd` is not supported |
| `invalid_data` | Fields are missing or malformed |
| `storage_full` | The wristband cannot store more reminders |
| `busy` | It cannot process it now; retry later |

## 5. Delivery behavior

| Rule | Detail |
|---|---|
| Duplicates | With QoS 1 a message may arrive twice. The backend stores `msg_id` (unique) and ignores repeats |
| Offline | Without a network, the wristband stores events and publishes them in order on reconnect. Maximum stored events: **to be defined**. Old `location` points may be discarded |
| Ordering | Not guaranteed across topics. The backend orders by `ts` |
| Persistent session | The wristband connects with `clean_session = false`, so the broker keeps pending commands while it is disconnected |
| Command expiry | A command with no acknowledgement within a period **to be defined** is marked as failed in the backend |
| Keep-alive | **To be defined** (affects battery and how fast the Last Will fires) |
| Retries | The wristband republishes an unacknowledged event on the next connection (QoS 1 handles this at the protocol level) |

## 6. Security

| Topic | Rule |
|---|---|
| Transport | TLS between wristband, backend and broker (port 8883). Unencrypted port 1883 only in local development |
| Authentication | One broker user per wristband: user = `device_code`, with its own password. The backend has its own user |
| Authorization (ACL) | A wristband can only publish to its own `events`, `location`, `status` and `responses`, and read its own `commands`. The backend can read all wristband topics and publish to `commands` |
| Privacy | No personal data in messages. Location retention period: **to be defined** |

Mosquitto ACL example (user = `device_code`):

```
# Backend
user backend
topic read  wristband/+/events
topic read  wristband/+/location
topic read  wristband/+/status
topic read  wristband/+/responses
topic write wristband/+/commands

# Wristbands (the %u pattern is the user, which is the device_code)
pattern write wristband/%u/events
pattern write wristband/%u/location
pattern write wristband/%u/status
pattern write wristband/%u/responses
pattern read  wristband/%u/commands
```

## 7. Versioning and change process

1. Changes that only add something (an optional field, a new event type) keep `v: 1`. Receivers must ignore fields they do not know.
2. Changes that break compatibility (renaming or removing a field, changing its meaning) increase `v`. The backend supports the previous version until all wristbands are updated.
3. Every change goes through a pull request that updates this file, the examples in `docs/mqtt-examples/` and, when it exists, the shared types in `packages/contract/`.
4. Both teams approve before merging.

## 8. Test examples

Each message type has a sample JSON in `docs/mqtt-examples/` (for example `event-sos.json`, `location-fix.json`, `status-online.json`). The wristband simulator in `simulator/` publishes them, and the backend tests use them as input data.

Quick manual test with the local broker:

```bash
# Terminal 1: listen to everything all wristbands send
docker compose exec mosquitto mosquitto_sub -t "wristband/#" -v

# Terminal 2: publish an SOS
docker compose exec mosquitto mosquitto_pub \
  -t "wristband/a1b2c3d4e5f6/events" -q 1 \
  -m '{"v":1,"msg_id":"a1b2c3d4e5f6-000001","type":"sos","ts":"2026-11-28T06:15:00Z","data":{}}'
```

## 9. Open decisions

| # | Decision | Proposal | Owner |
|---|---|---|---|
| 1 | Topic prefix and project name | `wristband/` for now | Team |
| 2 | Location sending interval | Measure battery first | Hardware |
| 3 | Maximum events stored offline | Depends on the wristband's memory | Hardware |
| 4 | Keep-alive and command expiry | Define after the first tests | Both |
| 5 | Location retention period | Define together with the privacy policy | Software |
| 6 | Geofence evaluated in the backend or on the wristband | Backend (simpler) | Both |
| 7 | How a new wristband is linked to a person | `device_code` printed or as a QR code, entered in the app | Both |