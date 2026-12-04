# FireShield AI

FireShield AI is a prototype fire-detection and response platform that combines sensor telemetry, an explainable risk engine, a Python ingestion backend, cloud storage, and a Flutter operations interface.

> **Safety notice:** This repository is an engineering prototype, not a certified fire-alarm, life-safety, or fire-suppression system. Do not rely on it to protect people or property. Any physical testing must be supervised, use safe low-voltage test equipment, and follow local fire/electrical safety requirements.

## System at a glance

```text
IR flame sensor -> ESP1 detection node
                      |-> ESP-NOW -> ESP2 response node (servo / relay / buzzer / LED)
                      |-> Wi-Fi HTTP -> Python Flask backend
                                            |-> filtering, baseline and anomaly features
                                            |-> explainable 0-100 risk score
                                            |-> Firestore (when credentials are configured)
                                            |-> Flutter dashboard
```

The repository also contains the Flutter application, firmware, AI modules, data tools, and engineering documentation.

## Current prototype status

The latest repository audit documents the following:

| Area | Status |
|---|---|
| ESP1 IR flame sensing and telemetry | Implemented in the audited prototype; verify on the target board |
| ESP1 to ESP2 local ESP-NOW response | Implemented; verify with the actual hardware and safe test load |
| Python Flask telemetry API | Implemented, including `POST /api/telemetry` and `GET /api/devices` |
| Statistical anomaly and rule-based risk scoring | Implemented; not a trained ML model |
| Flutter dashboard and device views | Integrated with the backend in the September 2026 implementation report; re-run build and integration tests before release |
| Firestore persistence | Optional; requires a service account. The backend can fall back to in-memory data |
| Push notifications | Not yet verified as end-to-end FCM delivery |
| Supervised ML | Not validated: a real, labelled, multi-session fire-test dataset is still required |
| Multi-sensor hardware fusion | Not complete in the audited IR-only hardware build; additional physical sensors and calibration are required |

See [the comprehensive technical audit](docs/COMPREHENSIVE_TECHNICAL_AUDIT_REPORT.md), [the app audit](docs/firesheild_app_audit.md), and [the ML roadmap](docs/ml_roadmap.md) for evidence and historical differences between implementation snapshots.

## Repository layout

- `ai/` — signal preprocessing, features, anomaly detection and risk scoring
- `firmware/` — ESP1 detection and ESP2 response firmware
- `tools/` — Python backend, sensor loggers and data utilities
- `ml/` — training/evaluation pipeline scaffolding
- `lib/` — Flutter application
- `docs/` — architecture, audit reports, testing and implementation history
- `data/` — datasets; keep synthetic and real experimental data clearly separated

## Local development

### 1. Python backend

From the repository root:

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python tools/backend_server.py
```

The backend exposes a health endpoint and telemetry/device routes. Use the exact endpoint and payload documented in the source before connecting a device.

### 2. Flutter application

Install the Flutter SDK and project dependencies, then run:

```bash
flutter pub get
flutter run -d chrome
```

Run the Flutter analyzer and tests before committing:

```bash
flutter analyze
flutter test
```

### 3. Firmware

Open the ESP1 and ESP2 firmware folders in the supported embedded development environment, select the exact board and libraries, and compile each sketch before flashing. Confirm the device MAC addresses, ESP-NOW channel, pin assignments, and backend URL for the test network.

## Configuration and secrets

- Never commit `serviceAccountKey.json`, Wi-Fi passwords, Telegram bot tokens, API keys, or private credentials.
- Use local environment variables or an untracked secrets file for development.
- Keep the backend ingestion key out of firmware source control; rotate any key that has ever been committed.
- Firestore-backed persistence is not available until valid credentials are configured.
- The ESP1 firmware currently contains a LAN backend URL; replace it with the test machine's reachable address before device testing.

## Validation still required before any pilot

1. Compile both firmware targets and record board, library and firmware versions.
2. Test normal ambient drift, noisy spikes, sustained warming, sensor disconnects and network loss.
3. Verify that ESP2 response outputs fail safe on packet timeout and that the response mechanism cannot create additional hazards.
4. Verify backend authentication, input validation, persistence and duplicate/out-of-order telemetry handling.
5. Test Flutter dashboard data against real backend readings, not mock values.
6. Implement and verify actual notification delivery if notifications are part of the pilot.
7. Collect labelled, supervised real sensor sessions before training or publishing any ML metrics.
8. Complete an independent hardware, electrical and fire-safety review before any real-world deployment.

## Engineering principle

Keep local detection and safe local behavior independent of internet availability. The cloud platform is for monitoring, history and fleet management; it must not be a prerequisite for a local warning. Synthetic data must always be labelled as simulation and must never be presented as real experimental evidence.
