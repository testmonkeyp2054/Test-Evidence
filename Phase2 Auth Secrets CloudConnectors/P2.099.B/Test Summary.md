# P2.099.B - Managed identity - AWS VM Managed Identity Identity Validated - fails fast when identity unavailable or permission revoked

### Objective

Verify the Gateway authenticates to AWS cloud resources at runtime using an EC2 IAM Instance Role, obtaining temporary credentials without explicit credentials in the configuration.

### Test Steps

1. Deploy the Gateway on an AWS EC2 instance with an IAM Instance Role attached.
2. Configure the AWS S3 data source to use IAM role auth (no credentials in properties file).
3. Trigger a cloud storage read/write operation.
4. Inspect logs to confirm the IAM role temporary credentials were obtained at runtime.

### Expected Outcome

The Gateway authenticates to S3 using IAM role temporary credentials obtained from EC2 instance metadata. The storage operation succeeds. No hardcoded credentials appear in the properties file or logs. Log confirms IAM role was used.
