# P3.022.S - File movement - CONSUMER_CACHE mode, no re-processing on subsequent polls

### Objective

Verify files processed in CONSUMER_CACHE mode are not re-processed on subsequent polling cycles, with the done state tracked via the cache file on disk.

### Test Steps

1. Configure a thread in CONSUMER_CACHE mode.
2. Process a test file, confirming it remains at source but is tracked in the cache.
3. Trigger a subsequent polling cycle.
4. Confirm the file is not re-processed.

### Expected Outcome

The file at source is not re-processed on subsequent polls. The Done state is tracked via the cache file on disk. No duplicate delivery to the destination occurs. The cache file is updated after each processing cycle.
