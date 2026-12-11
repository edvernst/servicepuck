# Architecture overview

This is the intended ServicePuck architecture, not a description of a released implementation.

```mermaid
flowchart TD
    UI[Web administration] --> Core[ServicePuck Core]
    Core --> Print[Print add-on]
    Core --> Future[Future add-ons]
    Core --> Platform[Platform interfaces]
    Print --> CUPS[CUPS / IPP / AirPrint discovery]
    Platform --> OW[OpenWrt profiles]
    Platform --> Debian[Debian profiles]
    Distribution[Signed release distribution] --> Core
```

The core should provide authentication, permission management, configuration, service lifecycle, diagnostics, update verification and recovery. The Print add-on should own printer discovery, queue management, status and supplies, test pages and scheduled inkjet maintenance. Additional services are candidates for the later add-on ecosystem.

OpenWrt ARMv7 and Debian AMD64 are the predecessor's development targets. ARM64 router and SBC targets are under consideration. A profile is not supported merely because its operating system is compatible; installation, upgrades, resource usage and recovery require validation.

The administration interface is browser-based. Standard printing clients use IPP or AirPrint where supported; no dedicated Windows management application is planned.

Public releases will be separated from internal build and signing operations. Private infrastructure, credentials and signing keys are not part of this repository. Signed application updates are distinct from operating-system and firmware updates. The exact public package format, trust-anchor provisioning, supported migration operations and rollback boundaries will be documented when validated.
