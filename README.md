# Vitruvyan Packages

> **Last updated**: Mar 14, 2026 14:00 UTC

Official package registry for Vitruvyan OS. Packages are installed via the `vit` CLI.

## Quick Start

```bash
# Install a community package
vit install oculus-prime

# Install a premium package (requires license)
vit install frontier-odoo

# List available packages
vit search

# Package info
vit info oculus-prime
```

## Registry Structure

```
registry.json          ← Package index (versions, tiers, checksums)
releases/              ← GitHub Releases contain .vit.tar.gz assets
```

## Package Tiers

| Tier | Access | Examples |
|------|--------|---------|
| **community** | Free, no auth | oculus-prime, neural-engine, service-graph |
| **premium** | License required | frontier-odoo, frontier-sap, frontier-salesforce |
| **enterprise** | Enterprise license | All premium + priority support |

## Package Types

| Type | Description | Install Method |
|------|-------------|---------------|
| `service` | Dockerized microservice | `docker_compose` |
| `order` | Sacred Order (core component) | `docker_compose` |
| `vertical` | Domain plugin (intents, adapters, UI) | `script` |
| `extension` | Addon (Frontier connectors, etc.) | `script` or `docker_compose` |

## For Developers

### Publishing a Package

Packages are built and published via Jenkins pipeline. The flow:

1. Code changes merged to `vitruvyan-core` main branch
2. Jenkins detects changed package manifests (`.vit` files)
3. Package tarball created: `<package>-<version>.vit.tar.gz`
4. GitHub Release created with tarball as asset
5. `registry.json` updated with version, checksum, compatibility

### Package Tarball Format

```
<package>-<version>.vit.tar.gz
├── manifest.vit           ← Package manifest (YAML)
├── components/            ← Source code, configs, Dockerfiles
├── scripts/
│   ├── install.sh         ← Post-install script
│   └── uninstall.sh       ← Cleanup script
└── checksums.sha256       ← File integrity verification
```

### Version Schema

```json
{
  "<version>": {
    "release_tag": "v<version>",
    "asset": "<package>-<version>.vit.tar.gz",
    "sha256": "<checksum>",
    "min_core": "<minimum vitruvyan-core version>",
    "published_at": "<ISO 8601 timestamp>"
  }
}
```

## License

Community packages: MIT  
Premium packages: Vitruvyan Commercial License
