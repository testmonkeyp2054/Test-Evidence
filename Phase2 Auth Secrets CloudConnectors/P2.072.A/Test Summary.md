# P2.072.A - API key auth - query parameter pattern

### Objective

Verify the Gateway authenticates API requests successfully using a configured query-parameter API key.

### Test Steps

1. Configure the data source with auth_provider=APIKEY and api_key_url=true.
2. Set a valid API key value in the configuration.
3. Trigger an API call and capture the outbound request.
4. Confirm the key is appended as a query parameter in the URL.

### Expected Outcome

The request succeeds and a 200 or 201 response is received. The key is passed as a query parameter per configuration. No key value appears in any log output.
