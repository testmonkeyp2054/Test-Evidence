# P3.050.M - Chained transformations - full pipeline executes in configured order

### Objective

Verify a multi-step transformation chain executes all steps in the configured order, with per-step intermediate output visible in the translator debug directory.

### Test Steps

1. Configure a 3-step transformation chain (e.g. UNZIP -> CSV_TO_JSON -> RENAME).
2. Enable batcher_translator_debug_dir to capture intermediate files.
3. Submit a test file and observe processing.
4. Inspect the debug directory and final output.

### Expected Outcome

The output reflects all three steps applied in the configured sequence. The debug folder contains intermediate files for each step. Step identity is traceable in filenames and logs. No secrets or payload content are exposed in debug output.
