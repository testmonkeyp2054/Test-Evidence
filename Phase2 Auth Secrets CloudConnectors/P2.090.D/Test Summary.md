# P2.090.D - Secrets manager - fails fast on access error

### Objective

Verify the Gateway fails fast with a clear, actionable error when vault access is denied, referencing the vault provider and secret path without exposing the secret value.

### Test Steps

1. Configure the Gateway with an invalid vault reference or revoke permission to the secret.
2. Attempt to start the Gateway or trigger the protected operation.
3. Inspect logs for the failure detail.

### Expected Outcome

The Gateway fails fast. A clear error is logged identifying the vault provider, secret reference, and failure reason (permission denied or unreachable). The secret value does not appear in any log output. No system crash occurs.
