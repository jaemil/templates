# File storage

Bundle fixed assets with the product. Keep device-only files on the device. Reuse an existing service's storage contract when available. For new shared uploads, use private [Railway Buckets](https://docs.railway.com/storage-buckets).

## Choose the storage rules

Confirm who can upload, read, replace and delete each kind of file, allowed types and sizes, retention and recovery requirements. Choose a bucket region before provisioning. Set up separate buckets per [Railway environment](../infrastructure/RAILWAY.md).

Configure the server's S3-compatible client with the bucket name, endpoint, region and access credentials from [variable references](../infrastructure/ENVIRONMENT.md). Give read-only consumers read-only credentials. Keep access key IDs and secret access keys on the server.

## Upload and retrieve

1. Authorize the caller and create a server-assigned object key. If the project tracks attachments, save the owner, object key and pending state in the database.
2. Either proxy the upload through the server or issue a short-lived presigned URL for that key and operation. For direct browser transfers, configure CORS for the required origins, methods and headers. Treat signed URLs as temporary credentials.
3. [Validate the upload](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) against the agreed size and content rules before marking it ready. Ensure a client cannot overwrite validated content with a still-valid upload URL. One option is to validate a temporary upload and copy the verified bytes to a separate immutable key.
4. Check read permission before serving a file or issuing a fresh download URL. Store a durable object reference. Keep signed URLs out of durable records and logs.
5. Clean up abandoned uploads and deleted or replaced objects according to the retention policy. Account for the [backup window](../infrastructure/BACKUPS.md).

[Verify](../testing/API.md) an upload, reload and authorized download, a second account denied access, an invalid file and eventual cleanup.
