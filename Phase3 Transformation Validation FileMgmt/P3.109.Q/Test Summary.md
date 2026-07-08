# P3.109.Q - Validate + transform inbound - cloud source (Blob -> validate -> submit)

### Objective

Verify the end-to-end flow from a cloud blob source through validation and transformation to the configured transmission endpoint, with each stage traced in logs.

### Test Steps

1. Place a JSON payload in a configured Azure Blob source container.
2. Configure the thread to retrieve from Blob, validate against a JSON schema, apply a transformation, and forward for transmission.
3. Trigger processing.
4. Inspect logs for a trace across all four stages.

### Expected Outcome

The file is retrieved from Azure Blob. JSON validation passes. The transformation is applied. The payload is forwarded for transmission. The log traces all four stages: retrieve -> validate -> transform -> transmit. HTTP 200 or 201 is received and logged.
