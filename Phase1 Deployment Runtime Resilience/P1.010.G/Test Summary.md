# P1.010.G - Thread - auto-restart on thread failure

### Objective

Verify a failed processing thread is detected and automatically restarted within the batcher_thread_check_interval without a full service restart.

### Test Steps

1. Configure batcher_thread_{N}_activity_monitor=Y with a short batcher_inactivity_timeout.
2. Configure a thread that will encounter a fatal processing error (e.g. invalid config on one thread).
3. Trigger the error condition and observe the failure.
4. Monitor logs within the batcher_thread_check_interval window for auto-restart behaviour.

### Expected Outcome

The failed thread is detected within the configured check interval (default 5 seconds). The thread restarts automatically without a full service restart. Other threads are unaffected. Restart is logged clearly.
