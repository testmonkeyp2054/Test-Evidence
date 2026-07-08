# P2.073.A - API key auth - missing key rejected

### Objective

Verify the Gateway fails fast with a clear authentication error when an API key is absent from the request.

### Test Steps

1. Configure the data source with auth_provider=APIKEY but omit the key value.
2. Trigger processing.
3. Observe the Gateway's response.

### Expected Outcome

The Gateway fails fast with a clear authentication error. The request is not forwarded for further processing. No partial processing occurs. No key value appears in logs.
