# P2.111.B - Managed identity - Container Managed Identity (CMI) on GCP

### Objective

Verify the Gateway container authenticates to GCP cloud resources using Container Managed Identity (CMI), without explicit credentials mounted in the container.

### Test Steps

1. Deploy the Gateway as a Docker container on a GCP Linux VM with Container Managed Identity (CMI) configured.
2. Configure the GCS data source to use CMI auth (no explicit credentials mounted in the container).
3. Trigger a cloud storage operation.
4. Inspect logs to confirm the container identity was used.

### Expected Outcome

The Gateway container authenticates to GCS via CMI. No explicit credentials are mounted in the container. Files are processed and moved to Done. Log confirms container identity was used.
