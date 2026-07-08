# P3.057.S - File movement - failed processing moves file to Nack

### Objective

Verify files that fail processing are moved from the source Inbox to the Nack folder with the failure reason recorded in logs.

### Test Steps

1. Submit a file that will cause a processing failure (e.g. a malformed payload against a strict validator).
2. Trigger a processing cycle.
3. Inspect the Inbox and Nack folders.

### Expected Outcome

The file moves from Inbox to Nack after the processing failure. No partial file appears in Done. The Nack folder confirms the failure. The log records the movement and the failure reason.