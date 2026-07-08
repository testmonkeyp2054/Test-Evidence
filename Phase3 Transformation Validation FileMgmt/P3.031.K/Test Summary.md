# P3.031.K - Pluggable validation - module enabled via config, valid payload passes

### Objective

Verify a pluggable validation module can be enabled via configuration, executes against applicable payloads, and produces a clear pass outcome with the module version visible in logs.

### Test Steps

1. Place a validation module artifact in the configured plugin directory.
2. Enable the module via batcher_{DS}_data_validation_module in pdrBatcher.properties.
3. Submit a schema-compliant payload and trigger processing.
4. Inspect logs for the validation outcome and module version.

### Expected Outcome

The validation module loads and executes for the applicable payload. A pass outcome is logged with the module name and version visible. The file moves to Done. No code change is required to enable the module.
