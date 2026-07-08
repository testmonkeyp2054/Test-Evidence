# P3.034.K - Pluggable validation - module hot-swap without core restart

### Objective

Verify a new validation module version can be deployed via artifact replacement and configuration update and activated without restarting the core runtime.

### Test Steps

1. Deploy an updated validation module artifact (new version) to the plugin directory.
2. Update the configuration to reference the new version.
3. Trigger module reload or apply the config change without a full service restart.
4. Submit a payload and inspect logs for the active module version.

### Expected Outcome

The new module version loads and activates. The module version is visible in logs post-update. Existing transformations are unaffected. The module version change is traceable in log output.
