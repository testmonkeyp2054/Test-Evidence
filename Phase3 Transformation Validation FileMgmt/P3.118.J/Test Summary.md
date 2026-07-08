# P3.118.J - File purge - AWS S3

### Objective

Verify the Gateway automatically purges objects from an AWS S3 bucket that exceed the configured retention period, leaving newer objects untouched.

### Test Steps

1. Configure PURGE mode against an S3 bucket with a retention threshold.
2. Seed the bucket with objects older than the threshold and some that are recent.
3. Wait for the purge cycle to complete.
4. Inspect the S3 bucket and purge logs.

### Expected Outcome

Objects older than the retention threshold are deleted from S3. Recent objects are preserved. The purge log confirms the S3 location, retention rule, object count deleted, and timestamps. No service restart is required.
