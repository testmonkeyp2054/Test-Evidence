# P4.079.R - BPQD submission - gzip payload compression

### Objective

Verify the Gateway compresses the BPQD payload using gzip before transmission and sets the Content-Encoding: gzip header correctly.

### Test Steps

1. Configure the BPQD submission thread.
2. Trigger a BPQD message submission.
3. Capture the outbound HTTP request and inspect the payload and Content-Encoding header.

### Expected Outcome

The BPQD payload is gzip-compressed before transmission. The Content-Encoding: gzip header is set correctly on the outbound request. The IDX Hub endpoint accepts the compressed payload.
