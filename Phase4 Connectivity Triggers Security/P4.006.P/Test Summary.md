# P4.006.P - Inbound detection - AMQP/RabbitMQ message arrival

### Objective

Verify the Gateway detects an inbound payload published to a RabbitMQ queue via AMQP and processes it, confirming RabbitMQ inbound detection.

### Test Steps

1. Configure an AMQP thread pointing to the CloudAMQP Puffin queue (pdrBatcherAMQP.properties as reference).
2. Publish a test message to the configured RabbitMQ queue.
3. Observe the Gateway's detection and processing of the message.

### Expected Outcome

The AMQP event triggers the thread. The message is consumed from the queue. The payload is processed and moved to Done. The log confirms inbound detection via AMQP. RabbitMQ inbound detection is certified (IDXFN-2039).
