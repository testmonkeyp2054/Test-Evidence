# P1.029.I - Error diagnostics - validation failure detail

### Objective

Verify the Gateway emits detailed diagnostics when schema validation fails, including field path, error type, and connector context, without exposing sensitive data.

### Test Steps

1. Submit a payload that violates the configured JSON or XML schema.
2. Trigger a processing cycle.
3. Inspect logs for required diagnostic fields.

### Expected Outcome

The log entry contains: the schema/field path (JSON pointer or XPath) identifying the failing element, error type (e.g. missing field, type mismatch, schema violation), and connector/context identifier. No sensitive payload content is exposed.
