# P3.086.Q - Validate + transform inbound before submission

### Objective

Verify the Gateway applies the configured optional transformation to a validated inbound payload before transmission.

### Test Steps

1. Configure an inbound validate-then-transform pipeline in pdrBatcher.properties.
2. Submit a schema-compliant payload.
3. Trigger the processing thread.
4. Inspect the outbound payload at the transmission stage to confirm the transformation was applied.

### Expected Outcome

The payload passes validation. The configured optional transformation is applied. The outbound payload reflects the transformation. The log traces both the validation pass and the transformation step.
