# P2.116.D - Secrets manager - GCP Secret Manager integration

### Objective

Verify the Gateway retrieves secrets from GCP Secret Manager at runtime using vault configuration and uses those secrets to authenticate successfully.

### Test Steps

1. Store a test secret in GCP Secret Manager.
2. Configure the Gateway GOOGLE_SECRETS_MANAGER data vault provider with the secret reference.
3. Start the Gateway and trigger a protected operation.
4. Inspect logs to confirm the secret was retrieved from Secret Manager.

### Expected Outcome

The Gateway retrieves the secret from GCP Secret Manager at runtime. The protected operation completes successfully. The secret does not appear in the properties file or logs. The vault provider is confirmed in log output.
