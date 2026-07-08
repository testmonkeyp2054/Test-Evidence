# P2.088.B - Managed identity - Azure VM Managed Identity Identity Validated - and fails fast when identity unavailable or permission revoked

### Objective

Verify the Gateway authenticates to Azure cloud resources at runtime using VM Managed Identity (VMMI), obtaining a platform token without explicit credentials in the configuration.

### Test Steps

1. Deploy the Gateway on an Azure VM with a Managed Identity (VMMI) assigned.
2. Configure the Azure Blob data source to use managed identity auth (no credentials in properties file).
3. Trigger a cloud storage read/write operation.
4. Inspect logs to confirm the VMMI token was obtained at runtime.

### Expected Outcome

The Gateway authenticates to Azure Blob using a VMMI token obtained at runtime from Azure IMDS. The storage operation succeeds. No credentials appear in the properties file or logs. Log confirms managed identity was used.
