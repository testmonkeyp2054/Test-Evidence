# P1.005.E - Deploy Gateway in a Docker container

### Objective

Verify the Gateway starts and operates correctly when deployed as a Docker container with mounted volumes and injected secrets.

### Test Steps

1. Build or pull the Gateway container image.
2. Mount volumes for config, data, and secrets directories.
3. Inject secrets via environment variables or mounted secret files.
4. Start the container using docker-compose with a baseline configuration.
5. Place a test file in the mounted source volume.
6. Confirm the container reaches a running state and the file transfers successfully.

### Expected Outcome

Container starts without errors. Logs confirm initialisation complete. File I/O works correctly through mounted volumes. Secrets are resolved without exposure in logs.
