# P1.009.G - Thread - throttling via pause_interval (inter-file delay)

### Objective

Verify the Gateway enforces the configured batcher_thread_{N}_pause_interval delay between files processed within a single polling cycle.

### Test Steps

1. Configure batcher_thread_{N}_pause_interval to a defined delay value (e.g. 5 seconds).
2. Place multiple files in the source folder.
3. Trigger a processing cycle and observe the timing between successive file handlings.
4. Compare log timestamps to confirm the inter-file delay is enforced.

### Expected Outcome

Files are processed one-by-one with the configured pause between each. Log timestamps confirm the inter-file delay matches batcher_thread_{N}_pause_interval. No batch processing bypasses the throttle.
