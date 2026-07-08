# P2.061.D - Secrets manager - CyberArk Conjur integration (Docker instance)

### Objective

Verify the Gateway retrieves secrets from a CyberArk Conjur instance at runtime and uses them to authenticate successfully, without exposing credentials in logs.

### Test Steps

1. Spin up a CyberArk Conjur Docker instance.
2. Store a test secret in Conjur.
3. Configure the Gateway CONJUR vault provider with the secret reference.
4. Trigger a protected operation and inspect logs.

### Expected Outcome

The Gateway retrieves the credential from Conjur at runtime. The protected operation succeeds. Conjur auth login and the API key are not exposed in any log output. The vault provider is confirmed in logs.
