# P3.041.N - Text manipulation - FILTER translator (exclude matching lines)

### Objective

Verify the FILTER translator excludes lines matching the configured pattern from the output while preserving lines outside the filter scope.

### Test Steps

1. Configure the FILTER translator with a find pattern, filter=exclude, and a from_line value.
2. Submit a test file with known content where some lines match the filter pattern.
3. Inspect the output file.

### Expected Outcome

Lines matching the filter pattern are excluded from the output. Lines outside the filter scope (including the header line) are preserved. The output is correct. The log confirms the FILTER step was executed. No system crash occurs.
