# P3.032.K - Pluggable validation - module disabled, processing continues

### Objective

Verify that disabling a pluggable validation module via configuration causes the Gateway to skip it entirely, with processing continuing normally.

### Test Steps

1. Disable the validation module in configuration (without removing the artifact).
2. Submit the same payload used in TC-058.
3. Observe processing behaviour and inspect logs.

### Expected Outcome

The module is skipped. Processing continues normally with the payload reaching Done. The log confirms the module was disabled or skipped. No validation errors are raised.
