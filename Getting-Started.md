# Getting started

## Try it without a server

Install Terraform 1.4+ or OpenTofu, then run the local example from a clone of
the repository:

```bash
tofu -chdir=examples/local-module init
tofu -chdir=examples/local-module plan
tofu -chdir=examples/local-module apply
```

The example runs locally, creates no cloud resources, and needs no credentials.
See the [examples guide](https://github.com/asensionacher/private-tf-platform/blob/main/examples/README.md)
for publishing, private providers, and remote state.

## Deploy Community

Prerequisites: Docker with Compose v2, OpenSSL, and permission to configure DNS
or `/etc/hosts` and trust a local CA. Ports 80 and 443 must be available; the
default Compose configuration also exposes PostgreSQL on port 5432.

From the repository root:

```bash
cp .env.example .env
openssl rand -base64 32
openssl rand -base64 24
```

Use the first value for `PLATFORM_ENCRYPTION_KEY` and the second for
`PLATFORM_POSTGRES_PASSWORD` in `.env`. Replace all sample values. Keep the
encryption key stable; stored Git credentials cannot be decrypted after it is
changed.

Generate certificates for the configured UI, API, and state hostnames:

```bash
bash scripts/gen-certs.sh
```

For custom domains, pass all three hostnames:

```bash
bash scripts/gen-certs.sh registry.example.test api.example.test tf.example.test
```

Add these hostnames to DNS or the client machine's hosts file, pointing at the
server. For local development, the defaults are `registry.lan`,
`api.registry.lan`, and `tf.registry.lan`. Trust `nginx/certs/ca.crt` on both
the browser and CLI machines. Do not distribute `ca.key` or `server.key`.

Start the platform:

```bash
docker compose up -d --build
```

Open `https://registry.lan` (or your configured UI hostname). A new database
seeds the initial `admin` / `admin` account. Change that password immediately,
then create named accounts with the appropriate roles.

For platform variables, certificate trust by operating system, and TLS
troubleshooting, see the repository [installation README](https://github.com/asensionacher/private-tf-platform/blob/main/README.md#run-the-platform).
