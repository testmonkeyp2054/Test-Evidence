# P4.100.P - Inbound detection - file mask and size filter selection

### Objective

Verify the Gateway applies the configured include mask and min_size_bytes filter to select only qualifying files from the source, ignoring non-matching files.

### Test Steps

1. Configure batcher_thread_{N}_inc with an include mask (e.g. *.json) and a min_size_bytes threshold.
2. Place a mix of matching files (correct extension, sufficient size), non-matching extension files, and undersized files in the S3 source.
3. Trigger a processing cycle.

### Expected Outcome

Only files matching the include mask and meeting the size threshold are selected for processing. Non-matching files are ignored and remain in the source. The log confirms the selection criteria were applied.
