# P2.115.D - Secrets manager - AWS Secrets Manager - secret resolved from Secrets Manager on restart

### Objective

Verify the Gateway re-reads AWS Secrets Manager on restart and resolves the current secret value, using the updated secret successfully without manual intervention.

### Test Steps

1. Configure the Gateway to retrieve a secret from AWS Secrets Manager.
2. Rotate the secret value in AWS Secrets Manager.
3. Shut down the Gateway service.
4. Restart the Gateway and trigger the protected operation.
5. Optionally test with the old secret value to confirm it is no longer accepted.

### Expected Outcome

On restart, the Gateway re-reads AWS Secrets Manager and resolves the current (rotated) secret value. The protected operation succeeds with the new secret. The old secret is no longer used. Rotation is confirmed without requiring any code change.
