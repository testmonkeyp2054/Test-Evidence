# P2.110.B - Managed identity - GCP VM Managed Identity Validated - fails fast when identity unavailable or permission revoked

### Objective

Verify the Gateway authenticates to GCP cloud resources at runtime using a GCP Service Account (VMMI), obtaining a platform token without a key file in the runtime configuration.

### Test Steps

1. Deploy the Gateway on a GCP GCE VM with a Service Account attached.
2. Configure the GCS data source to use service account auth (no key file in runtime config).
3. Trigger a cloud storage read/write operation.
4. Inspect logs to confirm the service account token was obtained at runtime.

### Expected Outcome

The Gateway authenticates to GCS using a service account token obtained at runtime. Files are read/written successfully. No key file path is required in the runtime configuration. Log confirms service account was used.
