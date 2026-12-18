# Terraform and OpenTofu configuration

## Registry credentials

Use HTTPS and the **API hostname** consistently in CLI source addresses,
credentials, and service discovery. For the default local domains, add this to
`~/.tofurc` (OpenTofu) or `~/.terraformrc` (Terraform):

```hcl
host "api.registry.lan" {
  services = {
    "providers.v1" = "https://api.registry.lan/v1/providers/"
    "modules.v1"   = "https://api.registry.lan/v1/modules/"
  }
}

credentials "api.registry.lan" {
  token = "<YOUR_API_KEY>"
}
```

Replace the hostname and token for your installation. Keep the token in the
local CLI configuration and out of source control. The local certificate
authority must be trusted by the CLI machine; do not disable TLS verification.

Module source addresses use
`api.registry.lan/<namespace>/<name>/<provider>`. Providers use
`api.registry.lan/<namespace>/<name>`.

## Remote state

The state backend uses the separate **state hostname** and your web account's
HTTP Basic Auth credentials. It does not use a registry API key.

```hcl
terraform {
  backend "http" {
    address        = "https://tf.registry.lan/api/tfstate/my-project"
    lock_address   = "https://tf.registry.lan/api/tfstate/my-project"
    unlock_address = "https://tf.registry.lan/api/tfstate/my-project"
    lock_method    = "LOCK"
    unlock_method  = "UNLOCK"
  }
}
```

Set `TF_HTTP_USERNAME` and `TF_HTTP_PASSWORD` in the shell or your secret
manager. Use a distinct deployment ID for each independent project/environment.
For an existing backend, back up state and use `init -migrate-state`.

See the repository's [remote-state example](https://github.com/asensionacher/private-tf-platform/tree/main/examples/remote-state).
