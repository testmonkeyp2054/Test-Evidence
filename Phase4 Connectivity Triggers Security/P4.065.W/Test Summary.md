# P4.065.W - Secure key access - from vault (Azure Key Vault / Conjur)

### Objective

Verify the Gateway retrieves a cryptographic key from an approved vault (Azure Key Vault or Conjur) and uses it for the required operation without exposing the key material in logs.

### Test Steps

1. Store a cryptographic key in Azure Key Vault or CyberArk Conjur.
2. Configure the Gateway to reference the key via the vault provider.
3. Trigger an operation that requires the key (e.g. TLS client authentication or message signing).
4. Search all log output for the key material.

### Expected Outcome

The key is retrieved from the vault. The operation requiring the key succeeds. The private key does not appear in any log, error message, or telemetry output. Least-privilege read-only access is confirmed.
