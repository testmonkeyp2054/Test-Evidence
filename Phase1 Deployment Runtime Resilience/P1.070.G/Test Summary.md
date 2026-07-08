# P1.070.G - Thread - rate_filters burst and average limits

### Objective

Verify the Gateway applies rate_filters burst and average limits, rejecting or queuing requests that exceed the configured thresholds.

### Test Steps

1. Configure rate_filters with burst and average rate limits.
2. Send requests at a rate that exceeds the configured burst capacity.
3. Observe Gateway behaviour - confirm excess requests are rejected or queued per configuration.
4. Inspect logs for rate-limit handling detail.

### Expected Outcome

Requests within the burst limit succeed. Requests exceeding burst/average capacity are rejected with an appropriate response or queued. Rate limit behaviour is logged. No system crash occurs.
