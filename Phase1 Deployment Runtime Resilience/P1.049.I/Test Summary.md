# P1.049.I - Error diagnostics - transformation failure detail

### Objective

Verify the Gateway emits detailed, actionable diagnostics when a transformation step fails, including step identity, failure reason, and correlation identifiers, without exposing secrets or raw payload.

### Test Steps

1. Configure a transformation pipeline with a deliberately failing step.
2. Enable batcher_translator_debug_dir to capture per-step diagnostic files.
3. Submit a test payload and trigger processing.
4. Inspect logs and the debug directory for diagnostic detail.

### Expected Outcome

The log entry contains: timestamp, messageContextId or traceabilityId, failing step name, failure reason, and schema/field path. The debug folder shows per-step intermediate files. No secrets or raw payload content are exposed in logs or debug output.
