# P2.059.C - Environment variable secrets - empty string treated as invalid

### Objective

Verify the Gateway treats an empty-string environment variable as invalid and fails fast with an error that distinguishes the empty-value case from a missing variable.

### Test Steps

1. Set the required environment variable to an empty string.
2. Attempt to start the Gateway.
3. Inspect logs for the startup error and confirm it is distinguishable from a missing variable error.

### Expected Outcome

The Gateway fails to start. A clear error is logged treating the empty value as invalid. The error message is distinct from the missing variable failure. No system crash occurs.
