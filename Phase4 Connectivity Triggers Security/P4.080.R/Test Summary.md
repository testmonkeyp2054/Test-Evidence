# P4.080.R - BPQD submission - all required headers on every request

### Objective

Verify all mandatory HTTP headers are present on every BPQD submission to the IDX Hub endpoint.

### Test Steps

1. Configure a BPQD submission thread with all required headers specified.
2. Submit 3 separate BPQD messages to the IDX Hub endpoint.
3. Capture each outbound HTTP request and inspect the headers.

### Expected Outcome

All required headers are present on every submission. No header is missing across any of the three runs. Note: x-signature header requirement must be confirmed with AEMO before execution.
