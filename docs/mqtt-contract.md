🇪🇸 Español | 🇬🇧 [English](mqtt-contract.en.md)

# Contrato MQTT

> Estado: borrador v0.1
> Responsables: Hardware (Matias y Aldo), Software (David y Ari)
> Reglas: Cualquier cambio a este documento debe ser por un PR aprobado por ambos equipos.

Este contrato define cómo se comunicarán la pulsera y el backend a través del broker MQTT (Mosquitto): topics, formatos de mensaje, garantías de entrega, reglas de comportamiento y seguridad.

## 1. Alcance

No cubre la API REST (ver `docs/api.md`) ni cómo se guardan los datos (ver `docs/data-model.md`).

## 2. Convenciones

| Tema | Regla |
|---|---|
| Codificación | JSON (UTF-8) |
| Nombres de campos | snake_case |
| Fechas y horas | ISO 8601 en UTC con Z, por ejemplo `2026-11-28T06:15:00Z`. Si la pulsera no tiene un reloj confiable, `ts` es `null` y el backend usa la hora de recepción |
| Identificador de la pulsera | `device_code`: 12 caracteres hexadecimales en minúsculas, derivados de la dirección MAC de la placa, por ejemplo `a1b2c3d4e5f6` |
| Versión | Todo mensaje lleva `"v": 1`. Un cambio que rompe compatibilidad aumenta la versión |
| Identificador de mensaje | `msg_id`: único por mensaje enviado por un emisor. La pulsera usa la forma `"<device_code>-<contador>"` y el backend usa `"srv-<contador>"` en los comandos. El contador debe sobrevivir a los reinicios (memoria no volátil en la pulsera, base de datos en el backend) |
| Datos personales | Nunca en los mensajes: ni nombres, ni teléfonos, ni direcciones. El backend relaciona el `device_code` con una persona |
| Unidades | Grados para coordenadas, metros para distancias, porcentaje para la batería, dBm para la señal |

## 3. Mapa de topics

Patrón: `wristband/{device_code}/{channel}`

| Topic | Dirección | QoS | Retained | Para qué |
|---|---|---|---|---|
| `wristband/{device_code}/events` | pulsera → backend | 1 | No | Caídas, SOS, batería baja |
| `wristband/{device_code}/location` | pulsera → backend | 0 | No | Puntos GPS |
| `wristband/{device_code}/status` | pulsera → backend | 1 | **Sí** | Conexión, batería, firmware |
| `wristband/{device_code}/commands` | backend → pulsera | 1 | No | Recordatorios, configuración |
| `wristband/{device_code}/responses` | pulsera → backend | 1 | No | Confirmación de un comando |

Suscripciones:

- **Backend:** `wristband/+/events`, `wristband/+/location`, `wristband/+/status`, `wristband/+/responses`
- **Pulsera:** solo su propio `wristband/{device_code}/commands`

## 4. Mensajes

### 4.1 Eventos: `wristband/{device_code}/events`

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

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `v` | entero | sí | Versión del contrato |
| `msg_id` | texto | sí | Identificador único del mensaje (se usa para descartar duplicados) |
| `type` | texto | sí | Ver los tipos de evento más abajo |
| `ts` | texto o `null` | sí | Momento en que ocurrió el evento |
| `data` | objeto | sí | Datos propios de cada tipo; `{}` si no hay |

**Tipos de evento**

| `type` | Cuándo se envía | `data` |
|---|---|---|
| `fall_detected` | Se detecta una posible caída y empieza la ventana de 20 s para cancelar | `{ "cancel_window_s": 20 }` |
| `fall_confirmed` | La ventana terminó sin cancelación: la alerta debe salir | `{ "ref_msg_id": "<msg_id de fall_detected>" }` |
| `fall_cancelled` | La persona canceló durante la ventana | `{ "ref_msg_id": "<msg_id de fall_detected>" }` |
| `sos` | Se mantuvo el botón SOS durante 3 s | `{}` |
| `low_battery` | La batería bajó del umbral | `{ "battery_pct": 15 }` |

El backend solo crea una alerta para el cuidador con `fall_confirmed` y con `sos`. `fall_detected` se guarda para el historial.

### 4.2 Ubicación: `wristband/{device_code}/location`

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

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `lat`, `lon` | número o `null` | sí | Coordenadas. `null` cuando `fix` es `false` |
| `accuracy_m` | número o `null` | sí | Precisión estimada en metros |
| `fix` | booleano | sí | `true` si el GPS tiene una posición válida |

Los valores del ejemplo son ficticios. La frecuencia de envío está **por definir** (ver decisiones abiertas).

### 4.3 Estado: `wristband/{device_code}/status` (retained)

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

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `online` | booleano | sí | `true` cuando está conectada |
| `battery_pct` | entero | si `online` | De 0 a 100 |
| `wifi_rssi_dbm` | entero | si `online` | Intensidad de la señal Wi-Fi (RSSI) en dBm. Valor negativo, normalmente entre -100 y -30 |
| `firmware` | texto | si `online` | Versión semántica |

**Last Will (se registra al conectarse):**

- Topic: `wristband/{device_code}/status`
- Mensaje: `{ "v": 1, "online": false }`
- QoS 1, retained: sí

El broker lo publica si la pulsera se desconecta sin avisar. Al reconectarse, la pulsera publica su estado con `online: true`, que reemplaza el mensaje retenido.

### 4.4 Comandos: `wristband/{device_code}/commands`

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

| `cmd` | Para qué | `data` |
|---|---|---|
| `reminder_set` | Crear o actualizar un recordatorio | `reminder_id`, `time` (`HH:MM`, hora local), `text`, `repeat` (`once`, `daily`, `weekly`) |
| `reminder_delete` | Eliminar un recordatorio | `reminder_id` |
| `config_set` | Cambiar parámetros | por ejemplo `location_interval_s` |
| `ping` | Comprobar que la pulsera responde | `{}` |

La geocerca la evalúa el **backend**, así que por ahora no hay un comando de geocerca hacia la pulsera.

### 4.5 Respuestas: `wristband/{device_code}/responses`

```json
{
  "v": 1,
  "ref_msg_id": "srv-000001",
  "ok": true
}
```

Si falla:

```json
{
  "v": 1,
  "ref_msg_id": "srv-000001",
  "ok": false,
  "error": { "code": "invalid_data", "message": "time must be HH:MM" }
}
```

| `error.code` | Significado |
|---|---|
| `unknown_command` | El `cmd` no está soportado |
| `invalid_data` | Faltan campos o están mal formados |
| `storage_full` | La pulsera no puede guardar más recordatorios |
| `busy` | No puede procesarlo ahora; reintentar más tarde |

## 5. Comportamiento de la entrega

| Regla | Detalle |
|---|---|
| Duplicados | Con QoS 1 un mensaje puede llegar dos veces. El backend guarda `msg_id` (único) e ignora los repetidos |
| Sin conexión | Sin red, la pulsera guarda los eventos y los publica en orden al reconectarse. Máximo de eventos guardados: **por definir**. Los puntos de `location` viejos pueden descartarse |
| Orden | No está garantizado entre topics. El backend ordena por `ts` |
| Sesión persistente | La pulsera se conecta con `clean_session = false`, para que el broker conserve los comandos pendientes mientras está desconectada |
| Vencimiento de comandos | Un comando sin confirmación en un plazo **por definir** se marca como fallido en el backend |
| Keep-alive | **Por definir** (afecta la batería y qué tan rápido se dispara el Last Will) |
| Reintentos | La pulsera vuelve a publicar un evento sin confirmar en la siguiente conexión (QoS 1 lo resuelve a nivel de protocolo) |

## 6. Seguridad

| Tema | Regla |
|---|---|
| Transporte | TLS entre pulsera, backend y broker (puerto 8883). El puerto 1883 sin cifrado solo en desarrollo local |
| Autenticación | Un usuario del broker por pulsera: usuario = `device_code`, con su propia clave. El backend tiene su usuario |
| Autorización (ACL) | Una pulsera solo puede publicar en sus propios `events`, `location`, `status` y `responses`, y leer su propio `commands`. El backend puede leer todos los topics de pulseras y publicar en `commands` |
| Privacidad | Sin datos personales en los mensajes. Periodo de retención de la ubicación: **por definir** |

Ejemplo de ACL de Mosquitto (usuario = `device_code`):

```
# Backend
user backend
topic read  wristband/+/events
topic read  wristband/+/location
topic read  wristband/+/status
topic read  wristband/+/responses
topic write wristband/+/commands

# Pulseras (el patrón %u es el usuario, que es el device_code)
pattern write wristband/%u/events
pattern write wristband/%u/location
pattern write wristband/%u/status
pattern write wristband/%u/responses
pattern read  wristband/%u/commands
```

## 7. Versionado y proceso de cambios

1. Los cambios que solo agregan (un campo opcional, un tipo de evento nuevo) mantienen `v: 1`. Quien recibe debe ignorar los campos que no conoce.
2. Los cambios que rompen compatibilidad (renombrar o quitar un campo, cambiar su significado) aumentan `v`. El backend soporta la versión anterior hasta que todas las pulseras se actualicen.
3. Todo cambio pasa por un pull request que actualiza este archivo, los ejemplos de `docs/mqtt-examples/` y, cuando exista, los tipos compartidos de `packages/contract/`.
4. Ambos equipos aprueban antes de mezclar.

## 8. Ejemplos de prueba

Cada tipo de mensaje tiene un JSON de muestra en `docs/mqtt-examples/` (por ejemplo `event-sos.json`, `location-fix.json`, `status-online.json`). El simulador de pulsera en `simulator/` los publica, y las pruebas del backend los usan como datos de entrada.

Prueba manual rápida con el broker local:

```bash
# Terminal 1: escuchar todo lo que mandan todas las pulseras
docker compose exec mosquitto mosquitto_sub -t "wristband/#" -v

# Terminal 2: publicar un SOS
docker compose exec mosquitto mosquitto_pub \
  -t "wristband/a1b2c3d4e5f6/events" -q 1 \
  -m '{"v":1,"msg_id":"a1b2c3d4e5f6-000001","type":"sos","ts":"2026-11-28T06:15:00Z","data":{}}'
```

## 9. Decisiones abiertas

| # | Decisión | Propuesta | Responsable |
|---|---|---|---|
| 1 | Prefijo de los topics y nombre del proyecto | `wristband/` por ahora | Equipo |
| 2 | Intervalo de envío de la ubicación | Medir primero la batería | Hardware |
| 3 | Máximo de eventos guardados sin conexión | Depende de la memoria de la pulsera | Hardware |
| 4 | Keep-alive y vencimiento de comandos | Definir tras las primeras pruebas | Ambos |
| 5 | Periodo de retención de la ubicación | Definir junto con la política de privacidad | Software |
| 6 | Geocerca evaluada en el backend o en la pulsera | Backend (más simple) | Ambos |
| 7 | Cómo se vincula una pulsera nueva con una persona | `device_code` impreso o en QR, ingresado en la app | Ambos |