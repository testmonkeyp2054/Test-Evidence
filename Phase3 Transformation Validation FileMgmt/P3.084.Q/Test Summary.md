# P3.084.Q - Validate inbound payload - invalid payload quarantined before submission

### Objective

Verify the Gateway rejects and quarantines a schema-invalid inbound payload before transmission, with a clear validation error logged and no payload sent.

### Test Steps

1. Configure inbound JSON schema validation in pdrBatcher.properties.
2. Submit a payload that violates the configured schema (e.g. a missing mandatory field).
3. Trigger the processing thread.
4. Observe the file state and log output.

### Expected Outcome

The payload fails validation. The file is moved to Nack. A clear validation error is logged with the schema violation detail. Transmission does not occur. No system crash occurs.
