# P1.024.H - Malformed payload - corrupted ZIP, no system crash

### Objective

Verify the Gateway handles a corrupted ZIP file gracefully, quarantining it to Nack and logging a clear error without crashing.

### Test Steps

1. Place a corrupted ZIP file (e.g. truncated or CRC-invalid) in the source Inbox.
2. Trigger a processing cycle.
3. Observe the file's movement and log output.

### Expected Outcome

File fails ZIP integrity check and is moved to Nack. A clear error is logged with the filename and failure reason. No system crash occurs. Other files in the batch continue processing normally.
