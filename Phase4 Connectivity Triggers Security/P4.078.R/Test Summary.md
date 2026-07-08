# P4.078.R - Secure connection to IDX - OAuth2 token acquisition and API submission

### Objective

Verify the Gateway acquires an OAuth2 access token from AEMO IDAM and uses it to submit a message to the IDX API, receiving and logging a 200 or 201 response.

### Test Steps

1. Configure the Gateway with the IDX SIT API endpoint and OAuth2 client credentials (client ID and secret).
2. Trigger a processing cycle to initiate token acquisition and message submission.
3. Inspect logs for token acquisition, submission outcome, and messageContextId.

### Expected Outcome

An OAuth2 access token is obtained from AEMO IDAM. The message is submitted to the IDX API. An HTTP 200 or 201 response is received and logged. The messageContextId is traceable in the log output. The file moves to Done.
