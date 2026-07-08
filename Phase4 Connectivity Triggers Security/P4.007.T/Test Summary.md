# P4.007.T - Thread trigger - AMQP event-driven (RabbitMQ)

### Objective

Verify a thread configured with schedule_mode=EVENT on an AMQP source triggers and processes a payload when a RabbitMQ message arrives, confirming publish/subscribe behaviour.

### Test Steps

1. Configure batcher_thread_{N}_schedule_mode=EVENT with an AMQP source (CloudAMQP Puffin).
2. Confirm the thread is dormant with no messages in the queue.
3. Publish a test message to the configured RabbitMQ queue.
4. Observe the thread's response.

### Expected Outcome

The thread is triggered by the AMQP message arrival. The message is consumed from the queue. The payload is processed and moved to Done. The log confirms event-driven trigger. RabbitMQ publish/subscribe is certified (IDXFN-2039).
