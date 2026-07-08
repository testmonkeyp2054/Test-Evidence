# P4.068.W - Secure key access - fails fast on key unavailability

### Objective

Verify the Gateway fails fast with a clear error referencing the vault and key path when key access is denied, without proceeding with any operation that requires the key.

### Test Steps

1. Configure an invalid vault key reference or revoke access to the required key.
2. Trigger an operation that requires the key.
3. Observe the Gateway's behaviour and log output.

### Expected Outcome

The Gateway fails fast. A clear error is logged referencing the vault provider and key path with the failure reason (permission denied or invalid reference). No operation that requires the key proceeds. No key material appears in the error log.
