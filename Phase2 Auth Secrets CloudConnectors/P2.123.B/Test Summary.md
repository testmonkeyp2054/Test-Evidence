# P2.123.B - AWS S3 keyless IAM invalid-role failure must not raise an unguarded NullPointerException

### Objective

Verify that when the v8.0.2 keyless S3 auth path fails to resolve an IAM instance role via IMDS, the failure surfaces as a named, guarded error in the S3 connector layer.

### Test Steps

1. Prep as P2.120.B/P2.121.B. .properties identical failure precondition to P2.121.B: `batcher_cloud_service_role=p2054-no-such-role-DO-NOT-CREATE`.
2. Confirm initialisation completes (config is valid; the failure is a runtime one).
3. Precondition proof: watch for the source-confirmed attributable IMDS error `Error extracting managed identity token fro AWS IAM`. Without this watch passing, a PASS on step 5 would be meaningless - it could pass by never exercising the failure path at all.
4. Place the input file (gives the upload thread a poll-cycle target so the write-path NPE, not just the list-path one, gets a chance to fire) and pause to let 2-3 poll cycles complete on both threads.
5. **The claim under test**: assert absence of `NullPointerException` anywhere in the log.
6. Stop service; capture the Log dir for evidence either way.

### Expected Outcome

**Today**: truthful-FAIL - the NPE-absence CATCH will find `java.lang.NullPointerException` because the defect is present. The captured Log dir documents the exact cascade (auth error -> token-manager NPE -> connector-layer NPE) for the product finding.

**Post-fix**: PASS - the precondition WATCH still matches (the role is still invalid, so the SUT should still fail), but no NullPointerException should appear anywhere in the log; the failure should surface as a named, guarded auth-config error instead.
