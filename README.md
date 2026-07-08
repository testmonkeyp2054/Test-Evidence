# AEMO P2054 — Test Evidence Tree

Auto-generated folder skeleton for 119 test cases across 4 phases.

## Layout

```
Test_Evidence/
├── Phase1 Deployment Runtime Resilience/
├── Phase2 Auth Secrets CloudConnectors/
├── Phase3 Transformation Validation FileMgmt/
└── Phase4 Connectivity Triggers Security/
```

Each phase folder contains one folder per test case, named for the test
case ID (e.g. `P1.001.E/`). Each TC folder has the standard 5 subfolders:

- `01 Config/`     — properties, manifest, run-config artefacts
- `02 Input/`      — input fixtures placed onto VM at Step 5
- `03 Output/`     — pulled-back output from VM at Step 7
- `04 Telemetry/`  — pdr.log, heartbeat, run JSON, post-run findings
- `05 Screenshots/` — UI evidence (pdrMonitor, console, etc.)

## Files placed by this generator

- `<TC_ID>/Result Summary.txt` — empty stub
- `<TC_ID>/Test Summary.md` — empty stub
- `<TC_ID>/01 Config/<TC_ID>.test-harness-manifest.config` — manifest with
  TC_ID, PHASE_FOLDER, TARGET_CLOUD, TARGET_OS, PROPERTIES_FILE, and
  DESCRIPTION patched per-TC; everything else verbatim from the template.
- `P1.001.E/01 Config/P1.001.E.pdrBatcher.properties` — properties file
  (only present for the in-progress vertical slice).

All `02 Input/`, `03 Output/`, `04 Telemetry/`, `05 Screenshots/`
subfolders are empty placeholders.

## Source of truth

- Test case IDs and metadata: `Cloud_Test_Requirements_Traceability_Matrix.xlsx`
  (Test Case Register sheet)
- Phase folder placement: by ID prefix (P1/P2/P3/P4), matching the operator's
  existing convention. (The spreadsheet's `Phase` column disagrees for 3
  cases — P1.006.F, P1.007.F → P4; P1.022.I → P3 — and was overridden by
  ID prefix to keep folder placement aligned with the ID.)
