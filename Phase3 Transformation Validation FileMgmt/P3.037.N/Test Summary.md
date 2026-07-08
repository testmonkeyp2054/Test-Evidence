# P3.037.N - Text manipulation - REPLACE translator (find/replace in file content)

### Objective

Verify the REPLACE translator substitutes matched patterns in file content within the configured line range, leaving the remainder of the file untouched.

### Test Steps

1. Configure the REPLACE translator with -find, -replace, and -to_line parameters.
2. Submit a test file containing the target pattern.
3. Inspect the output file.

### Expected Outcome

The target text is replaced in the configured line range. The remainder of the file is untouched. The output at the destination is correct. The log confirms the REPLACE step was executed without exposing payload content.
