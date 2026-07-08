# Test Case Title - Deploy Gateway on Linux Server (GCP VM)

**Requirement**: Req - E

**Test Case ID**: P1.003.E

**Date Executed**: [YYYY-MM-DD]

**Cloud**: GCP

**Platform**: Linux (Ubuntu) VM 22.04 LTS OpenJDK 21

**Status**: [Not Run / Pass / Partial / Fail / Deferred]


## Objective
Verify the Gateway installs, starts, and reaches a healthy running state on a Linux VM deployed in GCP.

## Test Steps
Precondition: AEMO Gateway  Software is installed and extracted on the GCP GCE VM (Ubuntu 22.04 LTS, Java 21 installed).

1. Apply baseline pdrBatcher.properties with a local-to-local file transfer thread.
2. Start the Gateway as a Linux service.
3. Place a test file in the configured source folder.
4. Confirm the service reaches a running state and the file transfers successfully.

## Expected Outcome
Service starts without errors on Linux. Logs confirm initialisation complete. Test file moves from source to destination. No OS-specific failures observed.

## Evidence Included
- Config used
- Input / Output files
- Logs
- Screenshots

## Observations / Issues
(None / See notes below)

---

**Evidence**: (files are in the subfolders)
