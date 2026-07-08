# P4.062.V - TLS enforcement - plaintext configuration blocked

### Objective

Verify the Gateway blocks or rejects a plaintext (non-TLS) channel configuration and logs a clear enforcement error.

### Test Steps

1. Attempt to configure a plaintext (non-TLS) channel to a cloud endpoint in pdrBatcher.properties.
2. Start the Gateway or trigger the connection.
3. Observe whether the connection is blocked or the configuration is rejected.

### Expected Outcome

The plaintext channel is not permitted. The Gateway fails to connect or rejects the configuration. A clear enforcement error is logged. TLS enforcement is confirmed.

### Observed Outcome

The SUT was given a plaintext-HTTP web-server config (no keystore, web_server_port=9001). The TC expected — per AC1(b) — that pdrBatcher would refuse and log an enforcement error. Instead pdrBatcher started cleanly, init_complete fired normally, and the web server came up on plain HTTP.
