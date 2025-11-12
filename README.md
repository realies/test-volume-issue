# Docker Volume Issue Reproduction

This is a minimal reproducible example demonstrating the behavior where Docker creates a root-owned `node_modules` directory on the host when using:
- A bind mount: `./src/app:/app`
- A named volume: `node-modules:/app/node_modules`

## Steps to Reproduce

1. Verify the `node_modules` directory doesn't exist:
   ```bash
   ls -la src/app/
   ```

2. Start the Docker Compose stack:
   ```bash
   docker compose up -d
   ```

3. Check the host filesystem:
   ```bash
   ls -la src/app/
   ```
   
   **Expected**: No `node_modules` directory in `src/app/` on the host
   
   **Actual**: An empty `node_modules` directory owned by `root:root` appears

4. Check ownership:
   ```bash
   stat -c "%U:%G" src/app/node_modules
   ```
   
   Output: `root:root`

5. Verify the named volume is working inside the container:
   ```bash
   docker exec test-volume-app ls -la /app
   ```
   
   The `/app/node_modules` inside the container is properly mounted from the named volume.

## Cleanup

```bash
docker compose down -v
sudo rm -rf src/app/node_modules  # Requires sudo due to root ownership
```

## Environment

- Docker version: `docker --version`
- Docker Compose version: `docker compose version`
- OS: Linux

## Question

Why does Docker create `./src/app/node_modules` on the host with root ownership when it's supposed to be a named volume that exists only in Docker's managed storage?

