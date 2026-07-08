# P2.074.A - API key auth - invalid/revoked key rejected

### Objective

Verify the Gateway rejects requests carrying an invalid or revoked API key with a clear error and no further processing.

### Test Steps

1. Configure the data source with an invalid or revoked API key.
2. Trigger processing.
3. Observe the Gateway's response and log output.

### Expected Outcome

The request fails with a clear authentication error. The file is not processed. A clear error is logged with the failure reason. No system crash occurs.
