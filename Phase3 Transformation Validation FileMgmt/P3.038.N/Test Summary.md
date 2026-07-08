# P3.038.N - Text manipulation - REPLACE, pattern not found (no-op)

### Objective

Verify the REPLACE translator produces a defined no-op (file passes through unchanged) when the configured search pattern is not found, without raising an error.

### Test Steps

1. Configure the REPLACE translator with a search pattern that does not exist in the test file.
2. Submit the test file.
3. Observe the output and log.

### Expected Outcome

The file passes through unchanged (no-op behaviour). No error is raised. The file moves to Done. The log confirms the REPLACE step executed with no matches found.
