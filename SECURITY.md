# Security policy

## Supported versions

ServicePuck has not yet published an installable public release. No supported ServicePuck version or security support period is currently announced.

## Reporting vulnerabilities

Do not publish exploitable vulnerabilities, secrets or sensitive diagnostic data in public issues or pull requests.

Use the repository's [Security tab](https://github.com/edvernst/servicepuck/security) and private vulnerability reporting if available. If it is not enabled, contact the maintainer through the [GitHub profile](https://github.com/edvernst) to arrange a private reporting channel; do not include sensitive details in a public request.

Include the affected version/build if known, platform, impact, a minimal reproduction, and any relevant sanitised diagnostics. There is no guaranteed response SLA at this stage.

## Security model

ServicePuck is intended primarily for local network administration. HTTPS, authentication, explicit access controls and signed releases are part of the planned security baseline. Do not expose administrative interfaces directly to untrusted networks.

Official update packages are intended to be verified against an authenticated trust anchor. A key downloaded from an update server is not by itself proof of trust. Never share private signing keys, passwords, backup archives or device credentials.

Independent installation and recovery paths are planned. Details and supported procedures will be documented with the relevant public release.
