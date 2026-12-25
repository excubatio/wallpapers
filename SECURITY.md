# Security Policy

## Supported versions

| Version / branch  | Supported          |
| ----------------- | ------------------ |
| `master` (latest) | :white_check_mark: |
| older snapshots   | :x:                |

Security fixes apply to the default branch. There are no tagged releases.

## Reporting a vulnerability

Report a vulnerability directly to the maintainer at [garret.patten@proton.me](mailto:garret.patten@proton.me). Do not open public GitHub issues for security-sensitive reports.

If a vulnerability is accepted, updates will be given on meaningful status changes. If a report is declined, brief reasoning will be provided.

## Scope

This repository contains personal wallpapers (images only). It is not a deployed service and has no user accounts. Still report issues that could harm someone consuming this repository—malicious or unsafe workflow patterns, image files that are not what they claim to be, secrets committed to the repo, or similar.

In scope:

- Repository content and images under version control
- CI workflows under `.github/`

Out of scope:

- Vulnerabilities in third-party software used to view or edit these images (report those to the upstream vendor)

Do not commit secrets, credentials, or sensitive personal data. Pull requests run automated security checks (OpenGrep SAST, TruffleHog, Trivy) via the [security-guardrails](https://github.com/excubatio/security-guardrails) workflow.
