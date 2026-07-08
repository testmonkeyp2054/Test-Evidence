# P4.098.X - Certificate monitoring - service continues while alerting

### Objective

Verify the Gateway continues processing files and messages normally while certificate monitoring is actively raising expiry alerts, without service interruption.

### Test Steps

1. Configure the Gateway with a near-expiry certificate (as per TC-116).
2. Run the Gateway for an extended period while the expiry warning is active.
3. Submit test files for processing during the warning window.
4. Confirm both processing and monitoring occur concurrently.

### Expected Outcome

The Gateway processes files and messages normally while certificate monitoring is actively raising expiry alerts. Certificate monitoring does not crash the service or interrupt any processing threads.
