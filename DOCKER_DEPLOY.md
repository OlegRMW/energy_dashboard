# Docker deployment

This stack does not run PostgreSQL in Docker. Start the SSH tunnel to the
external PostgreSQL server on the VM first, so the database is available on the
VM host as `127.0.0.1:15432`.

Example tunnel shape:

```bash
ssh -N -L 15432:<postgres-host>:5432 <ssh-user>@<ssh-host>
```

Use the real SSH host and PostgreSQL host from your existing local deployment
notes. After the tunnel is up, start the services:

```bash
docker compose up -d --build
```

Service interaction:

- `frontend` serves nginx on `127.0.0.1:8080` and proxies `/api/` to `host.docker.internal:5000`.
- `backend` runs Django on host port `5000`, uses the SSH tunnel at `127.0.0.1:15432`, and calls analytics at `http://127.0.0.1:8001`.
- `analytical` runs FastAPI on host port `8001` and uses the same SSH tunnel at `127.0.0.1:15432`.

The internal analytics token must match in both places:

- `backend.environment.ANALYTICS_SERVICE_TOKEN`
- `analytical.environment.ANALYTICS_INTERNAL_TOKEN`
