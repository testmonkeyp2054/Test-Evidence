# P4.082.R - IDX flow control check before message dispatch

### Objective

Verify the Gateway queries the IDX flow control endpoint before dispatching a message, and that a hold signal prevents dispatch until the hold is cleared.

### Test Steps

1. Configure the Gateway with an IDX flow control check prior to message dispatch.
2. Simulate a hold signal from the flow control endpoint.
3. Trigger a message dispatch and observe whether the hold is respected.
4. Clear the hold signal and observe whether the Gateway retries and dispatches successfully.

### Expected Outcome

The flow control endpoint is queried before dispatch. When a hold signal is returned, the message is not dispatched. The hold condition is logged. When the hold is cleared, the Gateway retries and dispatches the message successfully. No message is lost.
