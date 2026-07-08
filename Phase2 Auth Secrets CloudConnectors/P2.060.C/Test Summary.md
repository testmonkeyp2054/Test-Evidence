# P2.060.C - Environment variable secrets - not logged under any condition

### Objective

Verify that secret values sourced from environment variables are never written to logs under any condition, including normal operation and error scenarios.

### Test Steps

1. Configure the Gateway to use env-var secrets for a protected operation.
2. Start the Gateway and run a successful processing cycle.
3. Trigger an error condition (e.g. submit a malformed payload).
4. Search all log output for the secret value under both normal and error conditions.

### Expected Outcome

The secret value is absent from all log output under both normal operation and error conditions. This includes info, debug, warn, and error log levels.
