# P2.071.A - API key auth - header-based, valid key

### Objective

Verify the Gateway authenticates API requests successfully using a configured header-based API key.

### Test Steps

1. Configure the data source with auth_provider=APIKEY and api_key_url=false.
2. Set a valid API key value in the configuration.
3. Trigger an API call to a configured test endpoint.
4. Inspect logs to confirm the key was transmitted in the correct header.

### Expected Outcome

The request succeeds and a 200 or 201 response is received and logged. The API key is transmitted in the correct header. No key value appears in any log output.

### Result

**PASS** - 2026-05-11T07-30-57 (Azure / Windows, 20 of 20 actions PASS).

Substrate:
- pdrBatcher v8.0.0 on Azure Windows VM (P2054-P1-WIN-VM-20260511).
- Local WireMock 3.10.0 on the same VM, listening on `http://localhost:8080`, pre-loaded with `01 Config/wiremock_mappings_api-key-200.json` (matches POST to any path with header `X-Api-Key: .+`, returns 200).
- pdrBatcher properties: `batcher_api_mode=api`, `batcher_api_url=http://localhost:8080/api/post`, `batcher_api_auth_provider=APIKEY`, `batcher_api_api_key_name=X-Api-Key`, `batcher_api_api_key_value=P2071A-test-key-DO-NOT-LEAK-7e3b9a4f`, `batcher_api_api_key_url=false`, `batcher_api_api_business_response_codes=200,201`.

Evidence (verbatim from pdr.log):
- init: `pdrBatcher v8.0.0 with configuration [pdrBatcherTestDeployment.properties] initialisation complete`
- consume + POST: `Completed processing of P2.071.A-Input-File.txt [77 bytes, 288 ms] in thread 1` — no ERROR fired and the configured business-response codes were `200,201`, so the SUT received an in-scope success response from WireMock.
- no-leak: literal `P2071A-test-key-DO-NOT-LEAK-7e3b9a4f` absent in 5553 bytes of captured pdr.log (substantive negative for the "no key value in log" clause).
- clean stop: `pdrBatcher stopped` + `no_errors` CATCH passed.

Gaps / next-pass hardening:
- WireMock launched manually as a precondition. Phase 1 lifecycle actions (`START_WIREMOCK`, `DEPLOY_WIREMOCK_STUBS`, `STOP_WIREMOCK`) not yet built; manifest treats WireMock as already-running.
- Header-transmission proof is currently indirect (200 implies the stub matched, which required the header). Phase 2 `ASSERT_WIREMOCK_REQUEST` action would inspect WireMock's `/__admin/requests` log to assert the header value transmitted matched the configured key — promoting the negative `no_api_key_leak` CATCH into a positive `key_transmitted_correctly` WATCH.

### Prior run
- 2026-05-10T20-02-17 FAIL — `https://httpbin.org/post` destination, `Key store configuration must be defined for HTTPS protocol`. Switched to local-HTTP WireMock to sidestep the v8.0.0 outbound-HTTPS keystore requirement. Catalogued the keystore behaviour into `reference_pdrbatcher_internals.md`.
- 2026-05-11T06-54-32 FAIL — WireMock not running on VM (`Connection refused: getsockopt`). Re-launched foreground in a dedicated ssh terminal.
