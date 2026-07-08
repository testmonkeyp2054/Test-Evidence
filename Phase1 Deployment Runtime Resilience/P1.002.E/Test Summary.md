# P1.002.E - Deploy Gateway on Windows Server (Azure VM)

### Objective

Verify the Gateway installs, starts, and reaches a healthy running state on a Windows Server VM deployed in Azure.

### Test Steps

Precondition: AEMO Gateway Software is installed and extracted on the Azure Windows Server 2022 VM (Java 21 installed).

1. Apply baseline pdrBatcher.properties with a local-to-local file transfer thread.
2. Start the Gateway as a Windows service.
3. Place a test file in the configured source folder.
4. Confirm the service reaches a running state and the file transfers successfully.

### Expected Outcome

Service starts without errors. Logs confirm initialisation complete. Test file moves from source to destination. pdrMonitor shows healthy thread status. No environment-specific errors observed.
