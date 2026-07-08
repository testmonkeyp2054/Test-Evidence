# P4.102.P - Inbound detection - cloud/object source (SYNCHRONISE create+update)

### Objective

Verify the Gateway detects both newly added and modified objects in a cloud source between polling cycles when configured in SYNCHRONISE create+update mode.

### Test Steps

1. Configure a thread in SYNCHRONISE mode (create, update) against an Azure Blob source.
2. Add a new object to the Blob container between polling cycles.
3. Modify an existing object between polling cycles.
4. Wait for the next poll and observe which objects are detected.

### Expected Outcome

The new object and the modified object are both detected and copied on the next poll. Unchanged objects are not re-copied. The log confirms the create and update events were detected.
