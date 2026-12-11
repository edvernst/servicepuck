# Roadmap

ServicePuck is the planned successor to PrintPuck. This roadmap describes intentions, not released features or delivery dates.

| Milestone | Scope | Status |
| --- | --- | --- |
| PrintPuck 0.3.x | Stabilise printing, discovery, maintenance, diagnostics, signed updates and recovery on the existing appliance profiles | Predecessor under development and validation |
| ServicePuck 0.4 | Separate the platform core from the Print add-on, introduce user and permission management, define platform interfaces, and prepare migration of existing installations | Planned |
| ServicePuck 0.5 | Establish an add-on lifecycle and evaluate additional network services | Planned |

## 0.4 — Modular foundation

- Core web administration, configuration, authentication and permissions.
- Clear separation between the core and the Print add-on.
- Shared service management, health monitoring, update and recovery interfaces.
- Explicit hardware and operating-system profiles; preserve the existing OpenWrt ARMv7 and Debian AMD64 targets where validated.
- Migration and rollback tests for existing installations.
- Public source release after licensing, security and hardware acceptance checks.

## 0.5 — Add-on ecosystem

Potential add-ons include WireGuard, DNS filtering (e.g. AdGuard Home), network diagnostics and remote connectivity. Tailscale is another candidate. Inclusion, licensing, platform requirements and support are not yet decided.

## Release gates

Source and dependency licence review; reproducible documented build process; regression tests; installer and upgrade validation; signature verification; recovery tests; hardware acceptance and explicit release approval.

No dates are promised. Priorities may change based on security findings, hardware limitations and community feedback.
