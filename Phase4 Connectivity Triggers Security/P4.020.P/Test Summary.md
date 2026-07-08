# P4.020.P - Inbound detection - polling of source directory

### Objective

Verify the Gateway detects and processes a file placed in the monitored source directory within the next polling cycle.

### Test Steps

1. Configure an inbound thread with a defined polling interval.
2. Place a test file in the monitored source directory between polling cycles.
3. Wait for the next poll cycle to complete.
4. Observe whether the file is detected and processed.

### Expected Outcome

The file is detected on the next polling cycle. Processing begins without manual trigger. The log confirms the poll detected the new file. Processing completes successfully and the file moves to Done.
