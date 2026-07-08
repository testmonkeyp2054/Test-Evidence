# P3.085.Q - Validate inbound payload - valid payload passes and is submitted

### Objective

Verify the Gateway validates a schema-compliant inbound payload successfully and forwards it for transmission.

### Test Steps

1. Configure inbound JSON schema validation in pdrBatcher.properties.
2. Submit a schema-compliant payload to the configured source.
3. Trigger the processing thread.
4. Observe the file state and log output.

### Expected Outcome

The payload passes validation. Processing continues to the transmission stage. The log traces the validation pass outcome. The file moves to Done. No false validation failures occur.
