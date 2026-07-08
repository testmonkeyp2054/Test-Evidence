# P3.033.K - Pluggable validation - invalid payload quarantined

### Objective

Verify the Gateway quarantines a payload that fails validation module rules, with a clear fail outcome logged including module name and version.

### Test Steps

1. Ensure the validation module is enabled in configuration.
2. Submit a payload that violates the module's validation rules.
3. Observe the processing outcome and inspect logs.

### Expected Outcome

The module returns a fail outcome. The file is moved to Nack. A clear log entry is produced with the module name, version, and failure reason. No system crash occurs.
