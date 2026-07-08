# P2.076.C - Environment variable secrets - successful retrieval

### Objective

Verify the Gateway reads required secrets from OS environment variables at runtime and uses them to complete a protected operation.

### Test Steps

1. Set the required secret as an OS environment variable using ${env:VAR_NAME} syntax.
2. Configure the Gateway to reference that variable in pdrBatcher.properties.
3. Start the Gateway and trigger a protected operation (e.g. API key auth).
4. Inspect logs to confirm the secret is resolved and not logged.

### Expected Outcome

The Gateway reads the secret from the OS environment variable at startup. The protected operation completes successfully. The secret value does not appear in any log output. The properties file contains only the variable reference, not the secret.
