# P3.044.O - Compression - file-level ZIP (decompress)

### Objective

Verify the Gateway decompresses a valid ZIP file using the UNZIP translator, producing an output that matches the original uncompressed content.

### Test Steps

1. Place a valid ZIP file in the configured source Inbox.
2. Configure the UNZIP translator.
3. Trigger processing and inspect the output.

### Expected Outcome

The ZIP is decompressed. The output file matches the original uncompressed content. The log confirms the UNZIP step was applied. No data corruption is detected.
