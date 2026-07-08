# P1.027.H - Malformed payload - mixed batch, valid files unblocked

### Objective

Verify that a failed file in a mixed batch does not block processing of the remaining valid files.

### Test Steps

1. Place one corrupted file and multiple valid files in the source Inbox.
2. Trigger a processing cycle.
3. Observe outcomes for each file - confirm bad file is quarantined and valid files proceed.

### Expected Outcome

The corrupted file is moved to Nack with a clear error. Valid files are processed and moved to Done. Processing of valid files is not blocked by the failed file. The service remains operational.
