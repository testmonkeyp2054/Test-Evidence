# P2.121.B - Managed identity - AWS S3 keyless IAM fails fast when instance role invalid / unresolvable

### Objective

Verify the Gateway fails in a clean, attributable way when a keyless S3 data source names an IAM role that IMDS cannot resolve, and that no file is transferred.

### Test Steps

1. Prep as P2.120.B (including the `s3://p2054-p1-s3/pdr` clean). Properties identical to P2.120.B except `batcher_cloud_service_role=p2054-no-such-role-DO-NOT-CREATE`.
2. Confirm initialisation completes (config is valid; the failure is a runtime one).
3. Watch for the source-confirmed IMDS failure line `Error extracting managed identity token fro AWS IAM` - thread 2 polls S3 immediately after init, so this fires without any stimulus.
4. Place the input file; hold the Output dir under EXPECT_ABSENT for 45 s.
5. Assert CONSUMER_1 never logs `Completed processing` for the input file. Capture Input and Error dir listings for the post-fail file disposition.
6. Stop service. Guards: no `AKIA`/`ASIA` credential material in logs even on the failure path.

### Expected Outcome

Service initialises; S3 auth fails with the attributable IMDS error; no file arrives in Output; no credential leakage.
