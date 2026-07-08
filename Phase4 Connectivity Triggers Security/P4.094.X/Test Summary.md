# P4.094.X - Certificate monitoring - all certificates inventoried in observable output

### Objective

Verify the Gateway records the subject/alias, thumbprint, and expiry date for all configured certificates in an observable monitoring output.

### Test Steps

1. Configure the Gateway with multiple certificates (e.g. client certificate and trust store entries).
2. Start the Gateway.
3. Inspect log output or pdrMonitor for the certificate inventory.

### Expected Outcome

All configured certificates are listed in the monitoring output with subject/alias, thumbprint, and expiry date. No private key material is exposed. The certificate inventory is observable via pdrMonitor or direct log inspection.
