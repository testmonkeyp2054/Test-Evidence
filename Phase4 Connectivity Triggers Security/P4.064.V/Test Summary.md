# P4.064.V - TLS - mTLS fails when client certificate missing

### Objective

Verify the Gateway blocks connectivity to an mTLS endpoint when no client certificate is configured, logging a clear error.

### Test Steps

1. Configure an mTLS endpoint in pdrBatcher.properties but omit the client certificate configuration.
2. Trigger the connection.
3. Observe the outcome and log.

### Expected Outcome

The mTLS connection is blocked. A clear error is logged identifying the missing client certificate. The connection is not established. No data is transmitted.
