# P2.092.U - Cloud blob - transient failure retry

### Objective

Verify the Gateway retries or fails gracefully on transient cloud connectivity failures without data corruption or partial object writes.

### Test Steps

1. Configure the Gateway for a cloud blob operation.
2. Simulate a transient connectivity failure (e.g. temporarily block the outbound port or disable network access).
3. Trigger a cloud storage operation during the failure window.
4. Restore connectivity and observe the Gateway's retry or recovery behaviour.

### Expected Outcome

The Gateway retries per configuration and eventually succeeds when connectivity is restored, or fails cleanly if the retry limit is exceeded. No partial file is written. No data corruption occurs. Both the failure and recovery are logged.
