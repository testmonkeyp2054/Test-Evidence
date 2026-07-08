# P2.112.D - Secrets manager - Azure Key Vault - Integration

### Objective

Verify the Gateway retrieves secrets from Azure Key Vault at runtime using vault configuration and uses those secrets to authenticate successfully.

### Test Steps

1. Store a test secret (e.g. API key) in Azure Key Vault.
2. Configure the Gateway AZURE_KEY_VAULT data vault provider with the secret reference.
3. Start the Gateway and trigger a protected operation that requires the secret.
4. Inspect logs to confirm the secret was retrieved from Key Vault.

### Expected Outcome

The Gateway retrieves the secret from Azure Key Vault at runtime. The protected operation completes successfully. The secret does not appear in the properties file or logs. The vault provider is confirmed in log output.
