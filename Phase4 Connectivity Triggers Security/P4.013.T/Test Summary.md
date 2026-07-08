# P4.013.T - Thread trigger - CRON schedule (executes at scheduled times)

### Objective

Verify a thread configured with a CRON expression executes only at the scheduled times, with log timestamps matching the cron schedule.

### Test Steps

1. Configure batcher_thread_{N}_schedule_mode=CRON with a specific cron expression.
2. Observe thread execution over several scheduled cycles.
3. Compare log timestamps to the cron expression.

### Expected Outcome

The thread executes only at the times defined by the cron expression. No execution occurs outside the schedule. Log timestamps match the cron schedule. Files are processed when the schedule fires.
