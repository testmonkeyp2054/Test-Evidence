# P4.014.T - Thread trigger - CRON schedule (no spurious execution between windows)

### Objective

Verify a CRON-scheduled thread remains idle between firing windows and does not execute spuriously, with files held until the next scheduled window.

### Test Steps

1. Configure a CRON schedule for the thread.
2. Place test files in the source between two scheduled firing times.
3. Observe the thread during the idle window to confirm no spurious execution occurs.
4. Confirm files are processed on the next scheduled cron fire.

### Expected Outcome

The thread remains idle between scheduled firing times. No spurious execution occurs between cron windows. Log shows execution only at scheduled times. Files placed between schedules are processed on the next cron fire.
