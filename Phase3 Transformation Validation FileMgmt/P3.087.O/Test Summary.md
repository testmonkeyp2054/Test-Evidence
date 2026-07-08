# P3.087.O - Compression - transport-level gzip (outbound API)

### Objective

Verify the Gateway compresses outbound API payloads using gzip and sets the Content-Encoding: gzip header correctly on the outbound request.

### Test Steps

1. Configure a thread for outbound API calls with gzip transport encoding enabled.
2. Trigger an API send operation.
3. Capture the outbound HTTP request headers and inspect the payload.

### Expected Outcome

The Content-Encoding: gzip header is present on the outbound request. The payload is gzip-compressed. The receiving endpoint accepts the compressed payload. The log confirms the transport-level compression action.
