# P3.025.K - Pluggable validation - module load failure handled safely

### Objective

Verify the Gateway handles a module load failure safely, logging the failure clearly and applying the configured fallback behaviour without crashing.

### Test Steps

1. Corrupt or remove a validation module artifact while it is configured as enabled.
2. Start or restart the Gateway.
3. Observe the Gateway's startup behaviour and log output.

### Expected Outcome

The Gateway logs the module load failure clearly with the module identity and failure reason. The Gateway applies the configured fallback behaviour (fail validation or quarantine). No system crash occurs.
