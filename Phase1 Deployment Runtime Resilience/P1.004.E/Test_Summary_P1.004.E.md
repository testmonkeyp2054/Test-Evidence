# Test Case Title - Deploy Gateway on Windows Server (AWS VM)

**Requirement**: Req - E

**Test Case ID**: P1.004.E

**Date Executed**: [YYYY-MM-DD]

**Cloud**: AWS

**Platform**: Windows VM Server 2022 OpenJDK 21

**Status**: [Not Run / Pass / Partial / Fail / Deferred]


## Objective
Verify the Gateway installs, starts, and reaches a healthy running state on a Windows Server VM deployed in AWS.

## Test Steps
Precondition: AEMO Gateway  Software  is installed and extracted on the AWS EC2 Windows Server 2022 instance (Java 21 installed).

1. Apply baseline pdrBatcher.properties with a local-to-local file transfer thread.
2. Start the Gateway as a Windows service.
3. Place a test file in the configured source folder.
4. Confirm the service reaches a running state and the file transfers successfully.

## Expected Outcome
Service starts without errors. Logs confirm initialisation complete. Test file moves from source to destination. No environment-specific errors observed.

## Evidence Included
- Config used
- Input / Output files
- Logs
- Screenshots

## Observations / Issues
(None / See notes below)

---

**Evidence**: (files are in the subfolders)
