# P3.117.J - File purge - Azure Blob Storage

### Objective

Verify the Gateway automatically purges objects from an Azure Blob container that exceed the configured retention period, leaving newer objects untouched.

### Test Steps

1. Configure PURGE mode targeting an Azure Blob container with a retention threshold.
2. Seed the container with objects that have timestamps older than the threshold and some that are recent.
3. Wait for the purge cycle to complete.
4. Inspect the Azure Blob container and purge logs.

### Expected Outcome

Objects older than the retention threshold are deleted from the Azure Blob container. Recent objects are preserved. The purge log confirms the cloud location, retention rule, object count deleted, and timestamps. Active processing threads are unaffected.
