# ServicePuck

**Modular Network Services**

[![Licence: GPL v3](https://img.shields.io/badge/license-GPLv3-blue.svg)](LICENSE) [![Status: pre-release](https://img.shields.io/badge/status-pre--release-orange.svg)](ROADMAP.md)

[Project website](https://puck.its-e.de/) · [Deutsch](docs/README.de.md) · [Roadmap](ROADMAP.md) · [Architecture](docs/ARCHITECTURE.md)

ServicePuck is an open-source network appliance platform in preparation, designed to turn compact routers, thin clients and single-board computers into locally managed service nodes. It builds on the experience of PrintPuck, a lightweight network printing project.

> **Development status:** Preparing the first public source release, planned for the 0.4 series. This repository currently contains project documentation only. There is no installable public ServicePuck release yet. Features below describe the predecessor's development experience or planned capabilities, not a released product.

## Why ServicePuck?

Small network services should not require a large server, a proprietary management client or an unnecessary cloud dependency. ServicePuck aims to provide a unified browser-based administration interface, a modular service architecture, and a documented update and recovery path on affordable hardware.

- Local-first administration.
- Standard protocols rather than vendor-specific desktop management applications.
- Compact, resource-conscious deployment.
- Explicit hardware profiles and tested migration paths.
- Signed software distribution and local recovery.
- Open-source software and community collaboration.

## Architecture

| Layer | Responsibility |
| --- | --- |
| ServicePuck Core (planned) | Web administration, authentication, user and permission management, configuration, service lifecycle, diagnostics, signed updates and recovery |
| Print add-on (planned extraction) | Printer discovery, queues, status, supplies, test pages and scheduled maintenance |
| Platform interfaces (planned) | Hardware and OS-specific networking, storage and system services |
| Additional add-ons (future) | Optional network services with separate lifecycle and compatibility requirements |

See the [architecture overview](docs/ARCHITECTURE.md) for the intended separation. The modular foundation is the focus of v0.4; a broader add-on ecosystem is planned for v0.5.

## PrintPuck heritage

The predecessor has developed a local CUPS-based print service with a responsive web interface. Its development scope includes:

- Network printer discovery using DNS-SD and IPP/IPPS, with device deduplication.
- Printer setup, queue management and IPP Everywhere where compatible.
- AirPrint sharing and standard IPP printing.
- Physical device and local queue status, consumable levels and paper tray information where reported.
- A generated A4 diagnostic test page with colour gradients, line patterns, typography and dimensional checks.
- Scheduled maintenance prints for explicitly confirmed suitable inkjet printers.
- Local administration, HTTPS, configurable network access restrictions, backup and signed application update mechanisms.

These are not a guarantee of ServicePuck support. Feature migration, the complete update path and platform-specific acceptance are still to be completed.

## Hardware and operating systems

| Platform | Architecture / OS | Status |
| --- | --- | --- |
| Google Wifi AC-1304 (Gale) | ARMv7 / OpenWrt | Tested predecessor development platform; ServicePuck migration pending |
| HP T520 thin client | AMD64 / Debian | PrintLab development target; full hardware acceptance pending |
| NanoPi R3S | ARM64 | Candidate reference hardware; not validated |
| Raspberry Pi and other SBCs | ARM64 / Linux | Candidates; not validated |
| Other routers and mini PCs | OpenWrt or Debian | Subject to platform-specific testing |

The Google Wifi model listed here is the AC-1304, not a claim of compatibility with all Google Wifi revisions. Supported models, resource requirements and installation procedures will be published after validation. Do not flash a device based on this table alone.

## Installation and downloads

**Not yet available.** There are no public installation commands, binary packages or supported production releases of ServicePuck at this stage.

Future verified releases and installation instructions will be announced on the [project website](https://puck.its-e.de/) and [GitHub Releases](https://github.com/edvernst/servicepuck/releases). Do not use unofficial installers or bypass signature checks.

## Administration and printing clients

ServicePuck is intended to be administered through a responsive web interface on desktop and mobile devices. No native Windows management application is planned.

For the Print add-on, Windows and Linux should use standard IPP clients where supported; Apple devices should use AirPrint with compatible queues. Device-specific print and scan capabilities depend on the platform, drivers and protocol support. Scanner support is not promised for the first release.

## Updates and security

The planned distribution model separates Stable, Beta and Development channels. Official updates will use signed manifests and packages, authenticated trust anchors, explicit installation approval, health checks and recovery mechanisms. Application updates remain separate from OS and firmware maintenance.

The predecessor's distribution infrastructure exists, but an end-to-end ServicePuck update flow is not yet available. Exact update endpoints, recovery procedures and public keys for ServicePuck will be documented after integration and validation.

Keep management interfaces within trusted networks. Never expose an unauthenticated administration endpoint or share private keys and credentials. See the [security policy](SECURITY.md) for responsible disclosure.

## Roadmap

| Series | Focus |
| --- | --- |
| PrintPuck 0.3.x | Complete predecessor stabilisation, hardware acceptance and update validation |
| ServicePuck 0.4 | Core / Print separation, user and permission management, platform interfaces and migration |
| ServicePuck 0.5 | Add-on infrastructure and evaluation of additional network services |

Future candidates include WireGuard, DNS filtering, network diagnostics and remote connectivity. They are proposals, not available add-ons. See the [detailed roadmap](ROADMAP.md).

## Documentation and community

| Resource | Purpose |
| --- | --- |
| [German introduction](docs/README.de.md) | German-language project overview |
| [Architecture](docs/ARCHITECTURE.md) | Proposed component and platform architecture |
| [Roadmap](ROADMAP.md) | Milestones and release gates |
| [Contributing](CONTRIBUTING.md) | Contribution and review guidelines |
| [Security](SECURITY.md) | Vulnerability reporting |
| [Licensing](docs/LICENSING.md) | Project and third-party licence policy |

Use [GitHub Issues](https://github.com/edvernst/servicepuck/issues) for non-sensitive bug reports, hardware feedback and feature requests. Please follow the security policy for vulnerabilities.

## Licence

Original project software is intended to be released under the GNU General Public License, version 3 or later (SPDX: `GPL-3.0-or-later`). See [LICENSE](LICENSE) and [licensing notes](docs/LICENSING.md).

Third-party software, operating systems, drivers and assets retain their own licences. A full third-party and source provenance review is a prerequisite for the first public source release.

ServicePuck is an independent project. References to third-party hardware and product names do not imply affiliation, endorsement or certification.

---

**PUCK — Modular Network Services** · [puck.its-e.de](https://puck.its-e.de/)
