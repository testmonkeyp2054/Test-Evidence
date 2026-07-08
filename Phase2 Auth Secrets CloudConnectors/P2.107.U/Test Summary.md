# P2.107.U - Cloud blob - overwrite and missing object handling

### Objective

Verify the Gateway handles overwrite and missing-object scenarios on cloud blob storage with clear errors and no data corruption.

### Test Steps

1. Upload a test file to the configured cloud blob container.
2. Upload a file with the same filename again to test the overwrite scenario.
3. Configure a download thread to fetch a non-existent object path.
4. Observe outcomes for both the overwrite and missing-object scenarios.

### Expected Outcome

The overwrite succeeds (or is rejected per policy) with no data corruption. The missing object scenario results in a clear error logged to Nack or logs. No system crash occurs in either case.
