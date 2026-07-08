# P3.101.S - File movement - SYNCHRONISE mode, source preserved

### Objective

Verify the Gateway copies files to the configured destination in SYNCHRONISE mode while leaving the source intact and not deleting it.

### Test Steps

1. Configure a thread with SYNCHRONISE mode (create, update) against an Azure Blob source.
2. Place a new file in the Azure Blob source container.
3. Trigger a processing cycle and observe both the destination and the source container.

### Expected Outcome

The file is copied to the configured local destination. The source Blob object remains in the container (not deleted). The log records the sync operation. SYNCHRONISE mode is confirmed.
