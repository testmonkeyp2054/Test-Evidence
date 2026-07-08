# P2.103.U - Azure Blob Storage - read and write (round-trip)

### Objective

Verify the Gateway can upload files to and download files from Azure Blob Storage in a round-trip, with no data corruption.

### Test Steps

1. Configure Thread 1 to upload test files from a local To_Cloud folder to an Azure Blob container.
2. Configure Thread 2 to download from the Azure Blob container to a local From_Cloud folder.
3. Copy a test file into the To_Cloud folder.
4. Observe Thread 1 upload the file to Azure Blob.
5. Observe Thread 2 download the file to From_Cloud.
6. Compare source and destination files for integrity.

### Expected Outcome

The test file appears in the Azure Blob container after upload. The same file arrives in the From_Cloud folder after download. No data corruption is detected. Logs confirm both upload and download operations with Blob path references.
