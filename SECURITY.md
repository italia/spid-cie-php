# Security Policy

Report vulnerabilities privately so maintainers can fix them before public disclosure.
Maintainers handle a confirmed report as a GitHub draft security advisory.

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 3.20.x  | :white_check_mark: |
| < 3.20  | :x:                |

Security fixes land on the latest release.
Upgrade to that release when a fix is published.

## Reporting a Vulnerability

Report security vulnerabilities privately.
Use a private channel.
Public issues, pull requests, and discussions stay closed for a suspected vulnerability.

Preferred channels, in order:

1. **GitHub Private Vulnerability Reporting** on [italia/spid-cie-php](https://github.com/italia/spid-cie-php/security/advisories/new), when the repository offers the **Report a vulnerability** button.
2. **Email** to `michele.damico@linfaservice.it` if private reporting is unavailable or you cannot use GitHub.

Include as much of the following as you can:

- Affected component and version (git tag such as `v.3.20.1`, or commit).
- Steps to reproduce, or a proof of concept.
- Impact on confidentiality, integrity, or availability, and who is affected.
- Optional suggested fix.

Keep the report and any proof of concept private until the maintainers publish a security advisory.

The maintainers will verify the issue and contact you on how it will be handled.

## Scope

This policy covers the SPID, CIE, and eIDAS Service Provider integration shipped in this repository, including:

- SimpleSAMLphp setup and configuration performed by this project.
- SP metadata generation and signing.
- Certificate generation used by the Service Provider.
- Authentication and logout flows driven by this project.

Out of scope: vulnerabilities that exist only in SimpleSAMLphp or another third-party dependency with no exploit path through this project's code or default setup, and issues that exist only because a deployment uses weak key material or an exposed document root.
A dependency CVE that affects users of this project may still be reported so the pin can be tightened.

## Handling a report

When a report is accepted, maintainers open a draft GitHub security advisory.
Discussion and the fix stay in that draft and, when needed, in a temporary private fork.
The reporter is credited on the advisory.
GitHub may assign a CVE identifier.

When the fix is ready, maintainers publish a release and then publish the advisory.
The published advisory names the affected versions and the patched version.
Users should upgrade to that patched release.

## Coordinated disclosure

Please wait for the published advisory before sharing details of the vulnerability.
If a vulnerability is being exploited, maintainers cooperate with the competent CSIRT under coordinated disclosure.
