# Contrato MQTT
> Estado: borrador v0.1
> Responsables: Hardware (Matias y Aldo), Software (David y Ari)
> Reglas: Cualquier cambio a este documento debe ser por un PR aprobado por ambos equipos.

Este contrato define cómo se comunicará la pulsera y el backend a través del broker MQTT (Mosquitto): topics, formatos de mensaje, garantías de entrega, reglas de comportamiento y seguridad.

## 1. Alcance
No cubre la API rest, para ello revisar `docs/api.md`, ni como se guardarán los datos, para ello revisar `docs/data-model.md`

## 2.- Convenciones
| Tema | Regla |
|---|---|
Codificación | JSON (UTF-8) 
Nombres de campos | snake_case 
Fechas y horas | 	ISO 8601 en UTC con Z, por ejemplo 2026-11-28T06:15:00Z. Si la pulsera no tiene un reloj confiable, ts es null y el backend usa la hora de recepción
Identificador de la pulsera | `device_code`: 12 caractares hexadecimales en minúsculas, derivados de la dirección MAC de la placa, por ejemplo a1b2c3d4e5f6
| Versión | Todo mensaje lleva `"v": 1`. Un cambio que rompe compatibilidad aumenta la versión |
Identificador de mensaje | `msg_id`: único por mensaje enviado por un dispositivo, con la forma `"<device_code>-<contador>"`. El contador debe sobrevivir a los reinicios (memoria no volátil)
Datos personales | Nunca en los mensaje: ni nombres, ni teléfonos, ni direcciones. El back-end lo relaciona con el `device_code` con una persona.
Unidades | Grados para coordenadas, metros para distancias, porcentaje para bateria, dBm para una señal.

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
  "data": {}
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