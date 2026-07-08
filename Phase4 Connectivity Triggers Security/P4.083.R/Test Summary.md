# P4.083.R - IDX API - auth failure handled, no silent discard

### Objective

Verify the Gateway handles an IDX API authentication failure by logging the error clearly and not silently discarding the message.

### Test Steps

1. Submit a message to the IDX API using an invalid or expired OAuth2 token.
2. Observe the Gateway's handling of the authentication failure response.

### Expected Outcome

An authentication failure is returned from the IDX API. A clear error is logged with the HTTP response code. The file is not moved to Done. No silent discard occurs. The Gateway retries or moves the file to Nack per configuration.
