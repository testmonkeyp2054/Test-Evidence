# P1.023.G - Thread scaling - configurable thread count enforced

### Objective

Verify the Gateway enforces configured upper and lower thread limits and that thread concurrency never exceeds batcher_threads_active.

### Test Steps

1. Configure batcher_threads_active with a defined set of thread IDs and an upper limit.
2. Start the Gateway and confirm each thread starts independently.
3. Submit concurrent processing load across all configured threads.
4. Inspect logs and pdrMonitor to confirm thread count never exceeds batcher_threads_active.

### Expected Outcome

All configured threads start successfully. Each thread processes independently without blocking others. No additional threads spawn beyond the configured maximum. Log confirms distinct thread activity per ID.
