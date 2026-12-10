# Enterprise maintenance — SAPUI5 demonstration

Independent AI-assisted reconstruction, not original Neptune production code. Uses fictional work orders and a local JSON model. No SAP connection, offline sync or production authentication.

Serve this directory with `python -m http.server 8000` and open http://localhost:8000. Internet access is required to load OpenUI5 from its CDN.

## Demonstrated workflows
- Work-order selection and status display
- Rescheduling with date validation
- Append maintenance notes without overwriting existing notes
- Local model refresh after changes

## Architecture
OpenUI5 controls → event handlers → JSONModel → bound controls. All state is in memory. A production Neptune integration would require authorised backend APIs, server validation, concurrency control and persistence.

## Acceptance checks (not yet executed)
Select each work order; reject an empty date; save a valid date; append two notes and verify both remain; switch orders and confirm independent state. Reload resets synthetic data.

Original XML is not required for this independent example. Authorised redacted excerpts would help verify historical implementation details.
