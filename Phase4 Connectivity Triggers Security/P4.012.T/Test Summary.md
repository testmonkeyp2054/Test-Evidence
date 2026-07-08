# P4.012.T - Thread trigger - polling interval

### Objective

Verify a configured processing thread executes at the configured polling interval, with log timestamps confirming the cadence.

### Test Steps

1. Configure batcher_thread_{N}_polling_interval to a short value (e.g. 30 seconds).
2. Place files progressively in the source over a 2-minute observation window.
3. Count execution cycles and compare log timestamps to the configured interval.

### Expected Outcome

The thread polls at the configured interval. Files are detected and processed on each cycle. Log timestamps confirm the polling interval is respected. No missed cycles are observed.
