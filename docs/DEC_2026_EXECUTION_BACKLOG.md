# FireShield AI — Execution Backlog (4 December 2026)

This backlog is based on the repository README and the September 2026 technical audit. It separates implemented prototype behavior from work that remains unverified. It is not a claim that the system is production-ready.

## Release gate: safety and validation

- [ ] Keep the product labelled as an experimental, non-certified prototype until independent fire/electrical safety review and applicable certification are complete.
- [ ] Verify ESP1/ESP2 hardware, board variants, voltage limits, pin mapping, MAC addresses, ESP-NOW channel and timeout behavior on the exact target hardware.
- [ ] Test safe failure behavior using a low-voltage test load only. Confirm loss of ESP1 packets causes ESP2 outputs to switch off; document the result.
- [ ] Add an ESP2-to-backend status/acknowledgement channel so the dashboard can distinguish a command sent from a response actually received.
- [ ] Add hardware-in-the-loop tests for sensor disconnect, noisy readings, network loss, stale packets, duplicate packets and restart recovery.

## Backend and cloud reliability

- [ ] Replace local-only / in-memory fallback assumptions with a documented deployment configuration for Firestore; validate least-privilege service-account access and persistence.
- [ ] Add authentication and input validation to telemetry ingestion; rotate any credentials that may have been committed historically.
- [ ] Add tests for telemetry schema validation, out-of-order timestamps, duplicate packet IDs, device registration and persistence failures.
- [ ] Add structured logs, health/readiness checks and error reporting. Do not expose secrets in logs.
- [ ] Verify Flutter dashboard data against backend readings from actual hardware, not demo/mock data.

## Alerts and reporting

- [ ] Implement and verify real FCM token registration, server-side push delivery, token refresh and delivery/error handling. Current notification flow is documented as simulated UI.
- [ ] Replace random report-screen values with database-backed readings and alerts.
- [ ] Implement real PDF/CSV exports and test downloaded files; current export controls are documented as UI-only.
- [ ] Add alert acknowledgement, resolution state, timestamps and an audit trail.

## Data and ML validation

- [ ] Collect real, labelled sensor sessions with unique session IDs and documented experimental conditions. Keep simulated data separate from real data.
- [ ] Expand from the currently audited IR-only hardware to calibrated temperature/humidity and gas/smoke sensors only after verifying electrical compatibility and safe test procedures.
- [ ] Validate the dataset for missing values, sensor drift, leakage between sessions and class imbalance.
- [ ] Run the existing Logistic Regression, Decision Tree, Random Forest and SVM pipeline on a session-separated train/validation/test split.
- [ ] Report precision, recall, F1, false-positive rate and confusion matrix. Do not publish accuracy claims until measured on held-out real sessions.
- [ ] Compare the supervised model with the current statistical/rule-based baseline before any model is integrated into the response path.

## Release checklist

- [ ] Add reproducible setup instructions and an environment example containing variable names only.
- [ ] Add CI checks for Python tests, Flutter analysis/tests and firmware compilation where toolchains permit.
- [ ] Document firmware/backend/app version compatibility.
- [ ] Complete a supervised pilot checklist and independent safety review before any real-world deployment.

## Current verified status from the repository audit

- Implemented in the audited prototype: ESP1 IR telemetry, ESP-NOW message path to ESP2, Flask telemetry endpoints, statistical/rule-based risk scoring and Flutter dashboard wiring.
- Partial / configuration-dependent: Firestore persistence and backend-to-app streaming.
- Documented as simulated or UI-only: push notification delivery and report values/export.
- Not yet validated: supervised ML on real labelled sessions, multi-sensor physical fusion and ESP2 status feedback.

Source documents: README.md, docs/COMPREHENSIVE_TECHNICAL_AUDIT_REPORT.md, docs/ml_roadmap.md, and docs/data_collection_protocol.md.
