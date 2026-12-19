# Security policy

Public code, examples, and assets cleared for redistribution only.

## Private reporting

Use this repository’s [Security Advisories](https://github.com/JBSpiritous/Public-Stuff/security/advisories) and select **Report a vulnerability** if available. If it is not available, use a private channel you already have with the owner or ask for one without sharing details. Do not post security findings publicly.

Include the affected commit or version, the impact, and a redacted description. Never attach working credentials, personal records, or full live exports.

## Before publishing or deploying

Inspect archive contents and release assets independently. Use synthetic examples; remove credentials, private URLs, and personal metadata. For projects with dependency manifests, review dependency changes and security alerts.

The **Public content guard** scans tracked filenames for common credential artifacts. It does not scan file contents, archives, release assets, or Git history, and must not substitute for review. Use repository secret alerts and push protection where configured.

## If sensitive material is exposed

Revoke or rotate affected credentials promptly, then notify the owner privately. If personal or restricted data was involved, ask the owner to restrict access and coordinate cleanup of commits, artifacts, and copies. Deleting the latest copy does not remove prior exposure.
