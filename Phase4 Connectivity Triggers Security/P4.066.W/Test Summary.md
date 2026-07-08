# P4.066.W - Secure key access - from protected file share (PKCS12 keystore)

### Objective

Verify the Gateway loads a cryptographic key from a protected local file share (PKCS12 keystore) and uses it for the required operation without exposing the key material in logs.

### Test Steps

1. Place a PKCS12 keystore file at a protected file path with OS-level read-only permissions for the Gateway user.
2. Configure the Gateway to reference the keystore path.
3. Trigger an operation requiring the key.
4. Search all log output for the key material.

### Expected Outcome

The key is loaded from the protected file share. The operation requiring the key succeeds. The private key does not appear in any log output. OS-level permissions are respected.
