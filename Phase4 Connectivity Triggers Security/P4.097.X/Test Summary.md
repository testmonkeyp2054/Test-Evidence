# P4.097.X - Certificate monitoring - no private key exposure in alerts

### Objective

Verify no private key material or secret values appear in any certificate monitoring warning or expiry alert output.

### Test Steps

1. Trigger the near-expiry warning scenario (as per TC-116).
2. Trigger the expired certificate alert scenario (as per TC-117).
3. Search all log output from both scenarios for private key material or secret values.

### Expected Outcome

No private key material or secret values appear in any certificate monitoring warning or expiry alert output across both scenarios.
