# P4.093.V - TLS enforcement - untrusted/expired certificate rejected

### Objective

Verify the Gateway fails fast with a certificate validation error when the server presents an untrusted or expired certificate, without transmitting data.

### Test Steps

1. Configure the Gateway to connect to a test endpoint presenting an expired or self-signed (untrusted) certificate.
2. Trigger the connection.
3. Observe the TLS handshake outcome and log.

### Expected Outcome

The Gateway fails fast with a clear certificate validation error identifying the expired or untrusted certificate and the endpoint. The connection is not established. No data is transmitted. No system crash occurs.
