# Roles and access

## Web account roles

Create and manage accounts from **Users** as an administrator. Accounts are
local to the installation and use password authentication.

| Role | Capabilities |
|---|---|
| **Admin** | Manage users and namespaces; publish and manage modules/providers; inspect and perform destructive state-management actions. |
| **Write** | Publish and manage modules/providers, including version and provider-platform operations. Cannot manage users or namespaces. |
| **Reader** | Browse modules and providers and manage their own API keys. |

All three roles, including readers, can read, write, delete, lock, and unlock
state through the HTTP backend with their web account. The reader role is not
read-only for the HTTP state protocol. Protect state access and backups as
sensitive infrastructure data.

## API keys

Each user can create and revoke their own Terraform/OpenTofu API keys. Admins
can also inspect and revoke keys belonging to other users. Keys are global to
the installation; they are not scoped to a namespace. Keep tokens out of Git,
Terraform configuration, support tickets, and screenshots.

The registry protocol requires keys when accessing private namespaces. Public
namespaces can be read without a key. The current `/v1` protocol endpoints are
for discovering and downloading enabled modules and providers.

## Namespace visibility

An administrator chooses whether each namespace is public or private. Public
namespaces allow anonymous registry reads; private namespaces require a valid
API key. `default` is created as a public namespace on a fresh install.

`/downloads` and `/shasums` artifact URLs are intentionally unauthenticated:
Terraform/OpenTofu clients do not forward registry authorization headers to
those returned URLs. Do not treat artifact URLs as an authorization boundary.
