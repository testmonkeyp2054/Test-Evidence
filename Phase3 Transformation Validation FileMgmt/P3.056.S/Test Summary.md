# P3.056.S - File movement - successful processing moves file to Done

### Objective

Verify successfully processed files are moved from the source Inbox to the Done folder with no copy remaining in Inbox.

### Test Steps

1. Configure a standard processing thread with a source Inbox and Done destination.
2. Submit a valid file to the Inbox.
3. Trigger a processing cycle.
4. Inspect the Inbox and Done folders.

### Expected Outcome

The file moves from Inbox to Done after successful processing. No copy remains in the Inbox. The Done folder timestamp confirms the processing time. The log records the file movement.
