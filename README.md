# Berkeley O

Cloud and infrastructure engineer focused on secure platform delivery, migration architecture, and automation across Azure, AWS, GCP, and Cloudflare.

I build implementation-first repositories: tested Python services, Terraform and Bicep infrastructure patterns, operational runbooks, and migration workflows with rollback and validation paths.

## Focus Areas

- Infrastructure engineering: Terraform/Bicep design, network segmentation, ingress/egress controls, and environment hardening
- Platform automation: Python control-plane services, API adapters, deterministic drift checks, and diagnostics
- Cloud migrations: cutover planning, rollback design, and staged delivery for production risk reduction
- Security engineering: least-privilege patterns, request/secret redaction, bounded diagnostics, and CI security gates
- Cloudflare Enterprise: read-only discovery, migration assessment, and edge security analysis in private portfolio work

## Featured Repositories

- [multi-vendor-infrastructure-automation](https://github.com/berkeleyo/multi-vendor-infrastructure-automation)
  Read-only multi-vendor infrastructure discovery, drift detection, and diagnostics (Python, FastAPI, tests, static checks).
- [infrastructure-mcp-server](https://github.com/berkeleyo/infrastructure-mcp-server)
  Secure MCP server exposing controlled infrastructure discovery and diagnostics for AI clients.
- [production-cloud-network-platform](https://github.com/berkeleyo/production-cloud-network-platform)
  Terraform reference architecture for Azure hub-and-spoke networking with tests and CI validation.
- [azure-public-ip-migration](https://github.com/berkeleyo/azure-public-ip-migration)
  PowerShell migration tooling for Basic-to-Standard Azure Public IP transition with dry-run safety and preflight checks.
- [fortinet-azure-sdwan-ipsec](https://github.com/berkeleyo/fortinet-azure-sdwan-ipsec)
  Fortinet SD-WAN/IPsec design and operations reference with validation scripts and CI linting.
- [unifi-controller-cloud-migration](https://github.com/berkeleyo/unifi-controller-cloud-migration)
  Migration-focused implementation with operational cutover and recovery guidance.

## Technical Scope Notes

- Public repositories include both runnable implementations and reference/lab architectures.
- Where integrations are mocked or synthetic, that boundary is documented explicitly.
- Cloudflare enterprise assessment tooling remains private.

## Working Style

- Validate before merge: tests, linting, type checks, and IaC validation where applicable
- Keep delivery reversible: explicit rollback paths and runbooks
- Prefer deterministic outputs over ad hoc scripting

## Contact

- GitHub: https://github.com/berkeleyo
