# P4.096.X - Certificate monitoring - expired certificate escalated (EXPIRED vs EXPIRING SOON)

### Objective

Verify the Gateway raises an escalated EXPIRED alert that is clearly distinguishable from an EXPIRING SOON warning, including certificate identity, without crashing the service.

### Test Steps

1. Generate an already-expired test certificate using Java keytool.
2. Import the certificate into the Gateway keystore or trust store.
3. Start the Gateway.
4. Inspect logs for the escalated EXPIRED alert.

### Expected Outcome

An EXPIRED alert is logged. The alert is clearly distinguishable from an EXPIRING SOON warning in the log (e.g. distinct severity level or keyword). The certificate subject/alias and thumbprint are included. No private key material appears in the alert. The Gateway continues running.
