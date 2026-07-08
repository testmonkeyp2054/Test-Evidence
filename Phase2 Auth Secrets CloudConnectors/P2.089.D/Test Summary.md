# P2.089.D - Secrets manager - Docker secrets file (PROPERTIES_FILE provider)

### Objective

Verify the Gateway reads secrets from a Docker secrets file mounted at /run/secrets/ using the PROPERTIES_FILE vault provider, without exposing the secret path or value in logs.

### Test Steps

1. Configure the PROPERTIES_FILE vault provider pointing to /run/secrets/AEMO.properties.
2. Mount a secrets file containing the required secret into the Docker container at that path.
3. Start the Gateway and trigger a protected operation.
4. Inspect logs to confirm the secret was read from the mounted file.

### Expected Outcome

The Gateway reads the secret from the Docker secrets file at startup. Authentication succeeds. The secret path is /run/secrets/ - not the main properties file. No secret value appears in logs.
