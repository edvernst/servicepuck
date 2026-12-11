# Contributing to ServicePuck

Thank you for your interest. ServicePuck is currently preparing its first public source release; there is not yet a supported public application build to modify or install.

## Before contributing

- Read the [README](README.md), [roadmap](ROADMAP.md) and [licence](LICENSE).
- Use [GitHub issues](https://github.com/edvernst/servicepuck/issues) for ordinary bugs, compatibility reports and proposals. For security issues, follow [SECURITY.md](SECURITY.md).
- Do not submit credentials, signing keys, personal data, unredacted logs or copyrighted material you cannot license.
- Discuss larger changes before implementing them.

## Development workflow (once source is published)

1. Fork the public repository and create a focused branch.
2. Keep changes small, document the problem and expected behaviour, and add relevant tests.
3. Run the tests and build checks documented for the affected component. Do not claim hardware validation without actual hardware testing.
4. Open a pull request describing scope, tests, limitations, and any migration or recovery implications.
5. Address review feedback. Release signing and publication are separate maintainer-controlled operations.

The native web interface is the administration target; a dedicated Windows manager is not planned. Standard IPP and AirPrint compatibility remain important.

## Licensing and provenance

By intentionally submitting a contribution for inclusion, you agree to license your original contribution under the applicable project licence (GPL-3.0-or-later for project-owned software unless explicitly marked otherwise). Only submit material you have the right to contribute. Preserve third-party notices and identify any additional dependencies or copied code. AI-assisted contributions are subject to the same review, provenance and testing requirements.

Do not introduce a new dependency or incompatible licence without discussion. Separate components may retain their own licences.

## Conduct

Keep discussions professional, constructive and focused on technical matters. Harassment, threats and disclosure of private information are not acceptable.
