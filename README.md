# Argos Device

Pulsera de monitoreo para adultos mayores que detecta caídas, permite pedir ayuda con un botón SOS y avisa a sus cuidadores a través de una app.

> Estado: prototipo en desarrollo (proyecto académico).

## Qué hace

- Detecta caídas y abre una ventana de 20 s para cancelar la alerta.
- Botón SOS (mantener 3 s) para pedir ayuda.
- Envía la ubicación y notifica al cuidador en su teléfono.
- Recordatorios de medicamento, geocerca y reporte semanal en PDF.
- App móvil para el cuidador, con el estado, la ubicación y el historial de alertas.

## Arquitectura

Pulsera (ESP32-C3) ↔ Broker MQTT (Mosquitto) ↔ Back-End (NestJS) ↔ App (Expo)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/architecture-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/img/architecture-light.png">
  <img alt="Arquitectura del sistema" src="docs/img/architecture-light.png">
</picture>

> © 2026 Argos Team. Todos los derechos reservados. El código se publica con fines de consulta y portafolio.