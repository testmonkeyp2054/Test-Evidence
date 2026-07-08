# P2.077.C - Environment variable secrets - missing variable fails fast

### Objective

Verify the Gateway fails fast with a clear, actionable error when a required environment variable is absent at startup.

### Test Steps

1. Remove or leave empty a required environment variable that the Gateway is configured to reference.
2. Attempt to start the Gateway.
3. Inspect logs for the startup error.

### Expected Outcome

The Gateway fails to start the dependent process. A clear, actionable error is logged identifying the missing variable name. No partial startup occurs. No secret value appears in any log output.
