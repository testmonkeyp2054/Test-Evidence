# P1.026.H - Malformed payload - invalid XML, no system crash

### Objective

Verify the Gateway handles a malformed XML file gracefully, quarantining it to Nack and logging a clear error without crashing.

### Test Steps

1. Place a malformed XML file (e.g. missing closing tag) in the source Inbox.
2. Trigger a processing cycle.
3. Observe the file's movement and log output.

### Expected Outcome

File fails XML integrity check and is moved to Nack. A clear error is logged. No system crash occurs. Processing continues for subsequent files.
