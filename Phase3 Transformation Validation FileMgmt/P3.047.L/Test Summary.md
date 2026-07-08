# P3.047.L - Modular transformation engine - transform and convert stage failures

### Objective

Verify the pipeline stops cleanly at the transform stage and convert stage respectively when failures are introduced at each, with the correct stage named in the failure log.

### Test Steps

1. Configure pipeline Test A to deliberately fail at the transform stage.
2. Configure pipeline Test B to deliberately fail at the convert stage.
3. Trigger each pipeline and observe the outcomes.

### Expected Outcome

In both cases the pipeline stops at the failing stage. No partial output is emitted to the destination. The correct stage name (transform or convert) is recorded in the failure log. Files are moved to Nack.
