# P1.008.F - Stateless restart - no in-memory state reliance (Windows)

### Objective

Verify the Gateway resumes processing from external file state after a stop/start cycle with no in-memory state reliance and no manual recovery steps.

### Test Steps

1. Start the Gateway with a CONSUMER mode thread and a source directory.
2. Place a test file in the source folder to initiate processing.
3. Forcefully stop the service mid-cycle (taskkill / docker stop / kill).
4. Inspect the Inbox, Done, and Nack folders to record file state.
5. Restart the Gateway service.
6. Observe whether processing resumes automatically from the external file state.

### Expected Outcome

Gateway restarts and resumes processing without manual intervention. No data loss or duplicate processing occurs. Processing state is re-derived from the file system (Inbox/Done/Nack). No in-memory state reliance is evident in logs.
