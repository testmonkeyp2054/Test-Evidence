# P2.091.U - Cloud blob - access-denied handling

### Objective

Verify the Gateway fails securely and logs a clear error when cloud blob credentials are revoked, with no partial writes.

### Test Steps

1. Start the Gateway with valid cloud credentials for a blob operation.
2. Revoke or remove the cloud credentials while the Gateway is running.
3. Trigger a cloud storage operation.
4. Observe the Gateway's error handling behaviour.

### Expected Outcome

The Gateway fails gracefully with a clear access-denied error logged. No partial write occurs. No system crash occurs.
