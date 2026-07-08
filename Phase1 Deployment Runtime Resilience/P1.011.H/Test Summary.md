# P1.011.H - Malformed payload - file below min_size_bytes filtered, not errored

### Objective

Verify files below the configured batcher_thread_{N}_min_size_bytes threshold are silently filtered out and not treated as processing errors.

### Test Steps

1. Configure batcher_thread_{N}_min_size_bytes to a threshold value (e.g. 1024 bytes).
2. Place a file smaller than the threshold in the source Inbox.
3. Trigger a processing cycle and observe the outcome.

### Expected Outcome

The file is excluded from processing and treated as filtered out, not as an error. The file is not moved to Nack. The log reflects that the file was skipped due to size. No system crash occurs.
