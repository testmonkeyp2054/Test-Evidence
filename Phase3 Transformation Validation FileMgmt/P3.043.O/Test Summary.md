# P3.043.O - Compression - configuration-driven, logged without payload exposure

### Objective

Verify compression behaviour is fully controlled by configuration and that compression actions are logged without exposing sensitive payload content.

### Test Steps

1. Configure compression behaviour (enable/disable) via pdrBatcher.properties for a given flow.
2. Run a processing cycle with the setting enabled.
3. Run a processing cycle with the setting disabled.
4. Inspect logs from both runs for compression actions.

### Expected Outcome

Compression behaviour is applied or bypassed per the configuration setting. The log records the compression or decompression action taken without exposing sensitive payload content. Both runs reflect the configured behaviour.
