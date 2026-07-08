# P1.028.H - Malformed payload - invalid JSON, no system crash

### Objective

Verify the Gateway handles a malformed JSON file gracefully, quarantining it to Nack and logging a clear error without crashing.

### Test Steps

1. Place a malformed JSON file (e.g. missing closing bracket) in the source Inbox.
2. Trigger a processing cycle.
3. Observe the file's movement and log output.

### Expected Outcome

File fails JSON integrity check and is moved to Nack. A clear error is logged. No system crash occurs. Subsequent valid files are processed normally.
