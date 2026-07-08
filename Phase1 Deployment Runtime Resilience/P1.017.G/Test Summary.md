# P1.017.G - Thread - inactivity monitor alert

### Objective

Verify the Gateway raises a distinct inactivity alert in logs when a thread's source remains empty beyond the configured batcher_inactivity_timeout, without crashing the service.

### Test Steps

1. Enable batcher_thread_{N}_activity_monitor=Y and set a short batcher_inactivity_timeout.
2. Leave the thread's source folder empty beyond the timeout period.
3. Inspect logs for an inactivity alert after the timeout expires.

### Expected Outcome

An inactivity error is logged after the timeout expires. The alert is clearly distinct from other log entries. The Gateway continues running - inactivity monitoring does not crash or stop the service.
