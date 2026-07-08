# P3.042.O - Compression - file-level ZIP (compress)

### Objective

Verify the Gateway compresses a file to a valid ZIP archive using the ZIP translator, with the original content intact and verifiable by extraction.

### Test Steps

1. Configure a thread with the ZIP translator (pdrBatcherTransform.properties as reference).
2. Place a test file in the configured Input folder.
3. Inspect the Output folder for the compressed result.
4. Verify the archive by extracting it.

### Expected Outcome

The output is a valid ZIP archive containing the original file. Content is intact when decompressed. The log confirms the ZIP translator was applied. No data corruption is detected.
