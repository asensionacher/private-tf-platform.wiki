# Publish modules and providers

## Publish a module

1. Push the module to an HTTPS Git repository and add a semantic version tag
   (for example, `v1.0.0`).
2. Sign in as a **writer** or **admin** and open **Modules → Add Module**.
3. Select a namespace, module name, provider name, repository URL, and optional
   subdirectory. Add Git credentials if the repository is private.
4. Open the module after its initial sync, sync tags when needed, and enable the
   versions that should be available to clients.
5. Configure a Terraform/OpenTofu API key and use the registry source address.

The module source address follows the shape
`<api-host>/<namespace>/<module>/<provider>`. The repository's
[publishing example](https://github.com/asensionacher/private-tf-platform/tree/main/examples)
walks through publishing and consuming a sample module.

## Publish a provider

1. Create a provider from its HTTPS Git repository as a writer or admin.
2. Sync repository tags and add or enable provider versions.
3. Upload a ZIP binary for each supported OS/architecture combination. Keep the
   filename, SHA-256 checksum, and platform metadata consistent.
4. If GPG is configured, the platform signs the checksum manifest and includes
   signing-key information in registry responses.
5. Configure the provider source address using the API hostname and select a
   published version.

A provider catalog entry alone is not an executable provider. Consumers need
an enabled version and a matching downloadable binary for their platform.

## Git credentials and source hygiene

The platform accepts HTTPS Git URLs. Stored Git credentials are encrypted with
`PLATFORM_ENCRYPTION_KEY`; preserve that key across restarts and backups. Never
put credentials in Git URLs, source files, or committed Terraform CLI config.
