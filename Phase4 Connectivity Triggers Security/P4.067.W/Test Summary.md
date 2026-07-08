# P4.067.W - Secure key access - least privilege enforced, private key never logged

### Objective

Verify the Gateway accesses keys with read-only least-privilege scope and that private key material never appears in logs, errors, or telemetry under any condition.

### Test Steps

1. Configure the vault policy to grant read-only access to the required keys only.
2. Attempt an operation that would require write access to the vault.
3. Run normal operations requiring the key.
4. Search all log output for private key material.

### Expected Outcome

Write operations to the vault are denied. The Gateway uses only the permitted read-only access for normal key operations. No private key or secret value appears in any log, error, or telemetry output under any condition.
