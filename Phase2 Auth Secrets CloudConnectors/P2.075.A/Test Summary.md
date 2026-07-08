# P2.075.A - API key rotation

### Objective

Verify the Gateway applies a rotated API key on restart, with the new key succeeding and the old key failing.

### Test Steps

1. Configure a valid API key and trigger a successful authenticated request.
2. Update the configuration with a new (rotated) key and restart the Gateway.
3. Trigger a new request using the new key.
4. Attempt a request using the old key to confirm it is rejected.

### Expected Outcome

Requests using the new key succeed. The old key is rejected with a clear authentication failure. Key rotation takes effect on restart without requiring any code change.
