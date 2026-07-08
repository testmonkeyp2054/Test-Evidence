# P4.095.X - Certificate monitoring - expiry warning within threshold window

### Objective

Verify the Gateway raises a log warning identifying the affected certificate, its alias, and days remaining when the expiry falls within the configured threshold window.

### Test Steps

1. Generate a near-expiry test certificate using Java keytool (e.g. valid for 14 days).
2. Import the certificate into the Gateway keystore or trust store.
3. Start the Gateway.
4. Inspect logs/monitoring output for an expiry warning.

### Expected Outcome

A warning is logged identifying the affected certificate by subject/alias and thumbprint, the expiry date, and the number of days remaining. The warning level is distinct from an error. The Gateway continues running. No crash occurs.
