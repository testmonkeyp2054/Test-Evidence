# P1.021.F - Stateless restart - CONSUMER_CACHE mode, no re-processing of handled files

### Objective

Verify the Gateway re-reads the batcher_file_manager_cache on restart and does not re-process files already moved to Done.

### Test Steps

1. Configure a thread in CONSUMER_CACHE mode with batcher_file_manager_cache defined.
2. Process a set of test files, confirming they move to Done.
3. Stop and restart the Gateway service.
4. Observe the next poll cycle to confirm previously processed files are not re-processed.

### Expected Outcome

Gateway re-reads the batcher_file_manager_cache on startup. Files already moved to Done are not re-processed on subsequent polls. No duplicate delivery to the destination. Cache file is updated on disk.
