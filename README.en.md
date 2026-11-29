🇪🇸 [Español](README.md) | 🇬🇧 English

# Argos Device

Monitoring wristband for older adults that detects falls, lets them call for help with an SOS button, and alerts their caregivers through an app.

> Status: prototype under development (academic project).

## What it does

- Detects falls and opens a 20 s window to cancel the alert.
- SOS button (hold for 3 s) to call for help.
- Sends the location and notifies the caregiver on their phone.
- Medication reminders, geofencing and a weekly PDF report.
- Mobile app for the caregiver, with status, location and alert history.

## Architecture

Wristband (ESP32-C3) ↔ MQTT broker (Mosquitto) ↔ Backend (NestJS) ↔ App (Expo)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/architecture-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/img/architecture-light.png">
  <img alt="System architecture" src="docs/img/architecture-light.png">
</picture>

## License

This project is published under the [PolyForm Noncommercial 1.0.0](LICENSE) license: you may read it, study it and use it for noncommercial purposes. Commercial use requires permission from the team.