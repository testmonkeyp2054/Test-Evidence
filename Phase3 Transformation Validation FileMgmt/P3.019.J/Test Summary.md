# P3.019.J - File purge - does not block processing threads

### Objective

Verify purge activity executes concurrently with active processing threads without blocking, causing processing failures, or requiring a service restart.

### Test Steps

1. Start an active CONSUMER processing thread with files in the source directory.
2. Simultaneously trigger a PURGE cycle on a configured directory.
3. Observe both operations through to completion.
4. Inspect logs to confirm neither operation blocked the other.

### Expected Outcome

The CONSUMER thread processes files normally while the PURGE thread runs concurrently. No processing failures are caused by purge activity. Both threads log independently. No service restart is required.
