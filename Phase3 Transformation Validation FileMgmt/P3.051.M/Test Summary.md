# P3.051.M - Chained transformations - step failure stops pipeline, no partial output

### Objective

Verify the pipeline stops at the failing step, records the step name and reason, and does not emit a partial or incorrect result as successful.

### Test Steps

1. Configure a transformation chain where step 2 will deliberately fail (e.g. invalid transform config).
2. Submit a test payload.
3. Observe the pipeline outcome and inspect logs.

### Expected Outcome

The pipeline stops at step 2. Step 1's output is not emitted as a successful result. The log records the name of the failing step and the failure reason. The file is moved to Nack. No partial output reaches the destination.
