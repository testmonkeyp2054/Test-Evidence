# P3.036.N - Text manipulation - RENAME translator with token expression

### Objective

Verify the RENAME translator applies the configured token expression to produce the expected output filename, leaving file content unchanged.

### Test Steps

1. Configure the RENAME translator with a token expression (e.g. VICGAS_{name}.gascsv).
2. Place a file with a known filename in the source directory.
3. Trigger processing and check the output filename.

### Expected Outcome

The output filename matches the configured RENAME pattern. Token expressions are resolved correctly. File content is unchanged. The log confirms the RENAME step was executed.
