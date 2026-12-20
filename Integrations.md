
The dashboard stores only Brain Dump notes itself. Everything else is read from the other apps through their existing APIs, with the keys kept on the server so the browser never sees them.

| Widget | Source |
|---|---|
| Due Today | The planner's Tasks API (read and write) |
| Budget Snapshot | The budget app's widget summary endpoint (read only) |
| Today's Schedule | The planner's widget API (read only) |

# Shared network

The three containers must be on one Docker network and address each other by container name and internal port, not the host-mapped port. Define the network in an untracked `docker-compose.override.yml`; a one-off `docker network connect` disappears when a container is recreated.

# Upstream authentication errors

If an upstream app rejects the key, the dashboard returns **502**, not the upstream's 401 or 403. See [[Troubleshooting]].
