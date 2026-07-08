# P2.104.U - AWS S3 - read and write (round-trip)

### Objective

Verify the Gateway can upload files to and download files from AWS S3 in a round-trip, with no data corruption.

### Test Steps

1. Configure an upload thread to write files from a local source folder to an S3 bucket.
2. Configure a download thread to read from the S3 bucket to a local destination folder.
3. Copy a test file to the local source folder and execute the round-trip.
4. Compare source and destination files for integrity.

### Expected Outcome

The test file arrives in the S3 bucket after upload. The same file arrives locally after download. No data corruption is detected. Logs confirm both upload and download operations with S3 key references.
