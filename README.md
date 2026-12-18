# terraform-cloudflare-lz-waf

One zone's custom, rate limiting and managed WAF entry points.

A module of the [Cloudflare Landing Zone](https://github.com/CloudflareLandingZone/cflz-management), where the `waf` layer calls it. It knows nothing about accounts, layers or customers: it takes real Cloudflare IDs and validated inputs, and manages one resource group. To manage many, call it with `for_each`.

## Usage

```hcl
module "waf" {
  source  = "CloudflareLandingZone/lz-waf/cloudflare"
  version = "~> 1.0"

  zone_id = "0123456789abcdef0123456789abcdef"

  # One of each rule family, so every ruleset the module owns is planned.
  custom_block_rules = [
    {
      name        = "Block legacy XML-RPC endpoint"
      expression  = "http.request.uri.path eq \"/xmlrpc.php\""
      description = "Unused by this application and heavily probed."
    },
  ]

  rate_limiting_rules = [
    {
      name       = "Login brute force"
      expression = "http.request.uri.path eq \"/login\""
      period     = 60
      requests   = 10
    },
  ]

  bot_traffic = {
    search   = "allow"
    agent    = "managed_challenge"
    training = "block"
  }

  # The ruleset ID is a global constant, not account-specific. The rule ID is a
  # placeholder: take the real one from the Security Events entry of the block.
  managed_rulesets = [
    {
      id          = "efb7b8c949ac4650a09736fc376e9aee"
      description = "Cloudflare Managed Ruleset"
    },
  ]

  managed_exceptions = [
    {
      name       = "Template API accepts HTML by design"
      expression = "http.host eq \"app.example.com\" and http.request.method eq \"POST\" and starts_with(http.request.uri.path, \"/templates/\")"
      logging    = true
      skip = {
        rules = {
          "efb7b8c949ac4650a09736fc376e9aee" = ["0123456789abcdef0123456789abcdef"]
        }
      }
    },
  ]
}
```

The values are placeholders, taken from [examples/basic](examples/basic/main.tf). Every input is documented in its description in [variables.tf](variables.tf), which the Registry shows under Inputs. The module declares no provider block: configure `provider "cloudflare" {}` in the calling root module.

## Requirements

| Name | Version |
|---|---|
| terraform | `>= 1.12.0` |
| cloudflare/cloudflare | `~> 5.7` |

## Examples

- [basic](examples/basic) - planned offline by this repository's CI on every push

## Versioning

Releases are SemVer tags. A major version makes existing input invalid, removes an output, or changes resource addresses so that something is replaced. Minor versions add inputs, still backwards compatible; patch versions fix. The next version is set by `#major`, `#minor` or `#patch` in the commits since the last tag.

## Contributing

The module is developed here: open issues and pull requests in this repository. Commit messages and pull request titles follow Conventional Commits and carry `#major`, `#minor` or `#patch`, which sets the next version. The conventions every module follows are in [terraform-cloudflare-lz-template](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-template). The layers in [cflz-management](https://github.com/CloudflareLandingZone/cflz-management) take a new version when their pinned `version` is bumped.

## Licence

Apache License 2.0 - see [LICENSE](LICENSE) and [NOTICE](NOTICE).

Cloudflare is a trademark of Cloudflare, Inc. This is an independent community project, not affiliated with, endorsed by or sponsored by Cloudflare, Inc.
