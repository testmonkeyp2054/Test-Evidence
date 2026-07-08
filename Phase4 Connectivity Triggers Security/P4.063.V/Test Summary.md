# P4.063.V - TLS - mTLS client certificate presented and handshake succeeds

### Objective

Verify the Gateway presents a valid client certificate for an mTLS-required endpoint and completes the mutual TLS handshake successfully.

### Test Steps

1. Configure the Gateway with a valid client certificate for an mTLS-required endpoint.
2. Trigger the connection.
3. Observe the TLS handshake outcome and log.

### Expected Outcome

The mTLS handshake completes successfully with the valid client certificate. The operation proceeds. The TLS outcome is logged including the protocol version used. The private key is not exposed in any log output.
