# P1.058.F - Stateless restart - WebSocket event pending at restart

### Objective

Verify the Gateway reconnects to the WebSocket source on restart and re-derives any pending work without relying on in-memory state.

### Test Steps

1. Configure a thread with a WebSocket event trigger.
2. Allow a WebSocket event to arrive and remain pending.
3. Stop the Gateway service before the event is processed.
4. Restart the Gateway service.
5. Observe whether the Gateway reconnects to the WebSocket source and picks up the pending work.

### Expected Outcome

Gateway restarts and reconnects to the WebSocket source. Pending events are re-derived from the source without relying on in-memory state. No event is silently dropped. No crash or manual recovery is required.
