# P2.122.B - AWS S3 keyless - missing service_role and keys fails at config load

### Objective

Verify the Gateway raises a clear, named configuration error when an AWS S3 data source has neither an IAM `service_role` nor an access/secret key, does not complete initialisation, and processes nothing.

### Test Steps

1. Prep: stop service, clean staging/log dirs, deploy the no-credentials .properties.
2. `START_SERVICE=EXPECT_FAIL` - PASS iff the service is not running after the start attempt.
3. Watch pdr.log for `Starting pdrBatcher v` (launch attribution) and Logstderr.txt for `Missing access_key or service_role (IAM) for auth provider`.
4. Hold the Output dir under EXPECT_ABSENT for 30 s.
5. End-of-run: idempotent STOP_SERVICE; CATCH `initialisation complete` and `Completed processing of` (must never appear); capture the Log dir.

### Expected Outcome

Service fails to stay up; the named config error is present and attributable; initialisation never completes; nothing is processed.
