# P2.120.B - Managed identity - AWS EC2 IAM Instance Role authenticates directly to S3 (keyless), round-trip

### Objective

Verify the Gateway (pdrBatcher v8.0.2) authenticates to AWS S3 at runtime using the EC2 instance IAM role directly (`batcher_cloud_service_role`, keyless) - with no access/secret key configured and no Secrets Manager involvement - and completes a local -> S3 -> local round-trip with no data corruption.

### Test Steps

1. Prep: stop service, clean staging/log dirs and the `s3://p2054-p1-s3/pdr` prefix, deploy .properties, start service.
2. Confirm initialisation completes and the IAM/IMDS credential fetch is logged.
3. Place the input file into the upload thread's source dir.
4. Watch upload (CONSUMER_1) and download (CONSUMER_2) complete for the input file.
5. HASH-verify the round-tripped file in the Output dir.
6. Stop service. Guards: no `Successfully extracted secret` (proves no Secrets Manager workaround), no `AKIA`/`ASIA` credential material in logs, no ERROR lines.

### Expected Outcome

Round-trip completes byte-identical under instance-role auth alone. Log shows the IAM credential fetch and no Secrets Manager extraction, no credential leakage, no errors.
