# Security Policy

## Scope

This repository contains agent instructions and specialist workflow files. Security reports may include accidental disclosure of credentials, unsafe instructions, project-data leakage risks, cross-project contamination, malicious prompt-injection handling weaknesses or vulnerable dependencies if dependencies are later introduced.

## Reporting a vulnerability

Please do **not** report exploitable vulnerabilities, credentials or confidential client information in a public GitHub issue.

Use GitHub's **Private vulnerability reporting** feature for this repository if it is enabled. Otherwise, contact the repository maintainer through a private GitHub channel and request a secure reporting route. Do not attach client documents or secrets; provide a minimal, sanitised reproduction instead.

Include, where possible:
- A concise description and affected file/version.
- Steps to reproduce using synthetic data.
- Potential impact and suggested mitigation.
- Whether the issue is publicly known or actively exploited.

## Response

The maintainer will review reports as reasonably practicable, may request additional sanitised details, and will coordinate a fix or mitigation. No fixed response or remediation SLA is promised.

## Handling sensitive data

If you discover client data, personal information or credentials in the repository, do not copy or redistribute it. Notify the maintainer privately so the material can be assessed, removed and, where necessary, affected credentials rotated. Removing a secret from the latest commit does not remove it from Git history; history cleanup and credential rotation may also be required.
