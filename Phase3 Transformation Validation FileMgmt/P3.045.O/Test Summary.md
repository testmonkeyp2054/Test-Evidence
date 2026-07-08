# P3.045.O - Compression - corrupted archive handling

### Objective

Verify the Gateway handles a corrupted ZIP or GZIP archive by quarantining the file to Nack with a clear CRC or decompression error logged, without processing partial content.

### Test Steps

1. Place a corrupted ZIP file (e.g. invalid CRC) in the source Inbox.
2. Configure the UNZIP translator.
3. Trigger processing and observe the outcome.

### Expected Outcome

Decompression fails. A clear error is logged with the CRC or decompression failure reason. The file is moved to Nack. No partial or incorrect content is processed further. No system crash occurs.
