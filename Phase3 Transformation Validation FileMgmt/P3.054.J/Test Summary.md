# P3.054.J - File purge - local directory, retention-based

### Objective

Verify the Gateway automatically purges files from a local directory that exceed the configured retention period, leaving newer files untouched.

### Test Steps

1. Configure PURGE mode on a local directory with batcher_thread_{N}_retention_time_mins set to a short threshold.
2. Place files with timestamps older than the threshold and files newer than the threshold in the directory.
3. Wait for the purge cycle to complete.
4. Inspect the directory and purge logs.

### Expected Outcome

Files older than the retention threshold are deleted. Files newer than the threshold are untouched. No manual intervention is required. The purge log records location, retention rule applied, file count deleted, and timestamps.
