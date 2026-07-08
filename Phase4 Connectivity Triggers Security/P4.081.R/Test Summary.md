# P4.081.R - BPQD submission - response handling (success 201 and failure 4xx)

### Objective

Verify the Gateway correctly records a 201 response as success and a 4xx response as failure, logging the outcome with messageContextId and timestamp for both.

### Test Steps

1. Submit a valid BPQD message to the IDX Hub endpoint and observe the response (expect HTTP 201).
2. Submit an invalid BPQD message (e.g. malformed payload or missing required field) and observe the response (expect HTTP 4xx).
3. Inspect log entries for both outcomes.

### Expected Outcome

The 201 response is recorded as a success and logged with messageContextId and timestamp. The 4xx response is recorded as a failure and logged with messageContextId and timestamp. No system crash occurs in either case.
