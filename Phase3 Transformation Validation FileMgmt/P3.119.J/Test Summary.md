# P3.119.J - File purge - GCP Cloud Storage

### Objective

Verify the Gateway automatically purges objects from a GCP Cloud Storage bucket that exceed the configured retention period, leaving newer objects untouched.

### Test Steps

1. Configure PURGE mode against a GCS bucket with a retention threshold.
2. Seed the bucket with objects older than the threshold and some that are recent.
3. Wait for the purge cycle to complete.
4. Inspect the GCS bucket and purge logs.

### Expected Outcome

Objects older than the retention threshold are deleted from GCS. Recent objects are preserved. The purge log confirms the GCS location, retention rule, object count deleted, and timestamps. Active processing threads are unaffected during the purge.
