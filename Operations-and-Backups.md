# Operations and backups

## Persistent data

Compose stores PostgreSQL data in `postgres-data` and registry binaries and
Terraform state in `registry-data`. Back up both volumes. Also preserve `.env`,
especially `PLATFORM_ENCRYPTION_KEY`, and the TLS CA/server material in secure
storage. Coordinate backups with writes or stop services for a consistent
snapshot; test restores.

```bash
docker compose ps
docker compose logs --tail=100 backend nginx
docker compose up -d --build
docker compose down
```

`docker compose down` preserves volumes. **`docker compose down -v` deletes
database, provider, and state data.** Do not use it as a routine shutdown.

## Secrets and recovery

- Replace all sample `.env` secrets before exposing an installation.
- Keep the encryption key stable. Changing it makes stored Git credentials
  unreadable.
- Trust and distribute only `ca.crt`; keep `ca.key` and `server.key` private.
- Keep registry API keys and web passwords out of Git, logs, screenshots, and
  support requests.
- The initial admin account is `admin` / `admin`; change it immediately after
  first login.
- Changing `PLATFORM_POSTGRES_PASSWORD` in `.env` does not update the role
  password in an already-initialized database. Update both deliberately.

## TLS

The local certificate script generates certificates for the UI, API, and
state hostnames. For production domains, use certificates issued by a CA
trusted by your users and Terraform/OpenTofu clients. Do not bypass certificate
verification to resolve trust problems.

## Database schema

The backend creates the schema on startup and applies idempotent migrations in
`backend/internal/database/database.go`. Back up before upgrades and preserve
the database volume.
