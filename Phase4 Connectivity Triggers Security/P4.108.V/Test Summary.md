# P4.108.V - TLS enforcement - all cloud connections use TLS, captured

### Objective

Verify all cloud connections initiated by the Gateway use TLS, with network capture confirming no plaintext channels are present and the TLS protocol version logged.

### Test Steps

1. Run cloud storage operations (upload/download) against Azure, AWS, and GCP.
2. Capture network traffic using Wireshark or openssl s_client during each operation.
3. Inspect the captures and logs for TLS usage.

### Expected Outcome

All cloud connections use TLS. No plaintext channel is observed in any network capture. The TLS protocol version is logged for each connection. Private keys are not exposed in any log output.
