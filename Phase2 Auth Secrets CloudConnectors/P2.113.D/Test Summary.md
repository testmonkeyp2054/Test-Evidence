# P2.113.D - Secrets manager - Azure Key Vault - secret resolved from Vault on restart

### Objective

Verify the Gateway re-reads Azure Key Vault on restart and resolves the current secret value, using the updated secret successfully without manual intervention.

### Test Steps

1. Configure the Gateway to retrieve a secret from Azure Key Vault.
2. Rotate the secret value in Azure Key Vault.
3. Shut down the Gateway service.
4. Restart the Gateway and trigger the protected operation.
5. Optionally test with the old secret value to confirm it is no longer accepted.

### Expected Outcome

On restart, the Gateway re-reads Azure Key Vault and resolves the current (rotated) secret value. The protected operation succeeds with the new secret. The old secret is no longer used. Rotation is confirmed without requiring any code change.
