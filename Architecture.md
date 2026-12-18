# Architecture

## Services

Docker Compose runs PostgreSQL, the Go/Gin API, the React web UI, and nginx.
Nginx terminates HTTPS on three hostnames: the UI, the management API and
Terraform Registry Protocol, and the HTTP state backend. Both API and state
hostnames proxy to the same backend service.

## Request flows

- The browser uses the JWT-authenticated management API for catalog
  administration, user/namespace management, and state inspection.
- Terraform/OpenTofu uses service discovery and the `/v1` registry endpoints
  for module/provider version and download metadata. Private namespaces require
  API key authentication.
- Terraform/OpenTofu's HTTP backend uses Basic Auth with a web UI account and
  supports state reads/writes, locking, and unlocking.

## Data

PostgreSQL stores user accounts, API keys, namespaces, modules, providers,
versions, and platform metadata. Provider binaries and Terraform state are
stored on disk in the persistent `registry-data` volume. The state browser
scans the on-disk state directory; state is not stored in PostgreSQL.

Service discovery URLs are constructed from the incoming host and forwarded
protocol. Nginx forwards those headers, so configure Terraform/OpenTofu with the
API hostname for registry access and the state hostname for the HTTP backend.
