# P3.039.N - Text manipulation - TAIL translator (strip header row)

### Objective

Verify the TAIL translator strips lines before the configured starting line, producing output that begins at the specified row.

### Test Steps

1. Configure the TAIL translator with -line +2 (output starting from line 2).
2. Submit a test file with a known header row and data rows.
3. Inspect the output file.

### Expected Outcome

The output contains lines from line 2 onwards. Line 1 (the header) is not present in the output. The content from line 2 is correct. The log confirms the TAIL step was executed.
