# P3.040.N - Text manipulation - edge case: input shorter than head/tail limit

### Objective

Verify the Gateway handles an input file shorter than the configured head/tail line count safely, without crashing or corrupting the output.

### Test Steps

1. Configure a HEAD transform with N lines greater than the length of the test file.
2. Submit a test file shorter than N lines.
3. Observe the output and log.

### Expected Outcome

All available lines are returned (or a defined no-op occurs). No crash or data corruption occurs. The behaviour is documented in logs. The output contains no more lines than the source file.
