# P4.015.T - Thread trigger - API invocation (on-demand)

### Objective

Verify a thread configured with schedule_mode=API does not poll autonomously and executes only when invoked via the pdrMonitor API endpoint.

### Test Steps

1. Configure batcher_thread_{N}_schedule_mode=API.
2. Confirm the thread does not execute autonomously between invocations.
3. Invoke the thread via an API call to the pdrMonitor endpoint.
4. Observe that processing begins only upon invocation.

### Expected Outcome

The thread does not poll autonomously. Processing begins only when the API call is received. The file is processed on invocation. The log confirms API-triggered execution. The thread returns to idle between invocations.
