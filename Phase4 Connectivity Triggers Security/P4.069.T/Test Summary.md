# P4.069.T - Thread trigger - WebSocket event-driven

### Objective

Verify a thread configured with schedule_mode=EVENT triggers and processes a payload when a WebSocket event is received, remaining dormant between events.

### Test Steps

1. Configure batcher_thread_{N}_schedule_mode=EVENT with a WebSocket event source.
2. Confirm the thread is dormant with no events pending.
3. Send a test WebSocket event from the configured source.
4. Observe the thread's response.

### Expected Outcome

The thread remains dormant until the WebSocket event is received. On receipt of the event, the thread triggers and processes the payload. The log confirms event-driven execution. No polling occurs between events.
