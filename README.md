**Halisan Technologies Threat Intelligence Register**

This repository contains a threat intelligence register for documenting indicators of compromise (IoCs) and related threat activity.

## Contents

- `Threat Intel Register.pdf` — PDF export of the register.
- Indicator records, including indicator ID, date identified, type, and value. Types include domains, IP addresses, and SHA-256 hashes.
- Threat actor or campaign references mapped to MITRE ATT&CK techniques and intelligence sources.
- Source references, confidence, and severity fields for recording supporting context.

The register is intended to support tracking of indicators from discovery through validation, approval, deployment, review, and incident linkage. Some actor or campaign attributions in the register are explicitly marked unverified; treat those entries as claims rather than confirmed attribution.

## Handling and use

Threat indicators can be active and may lead to malicious content. Do not browse to or execute indicator values. Use appropriate security tooling and procedures when validating or operationalizing them.

Before making this repository public, confirm that the register is approved for public release. Review it for sensitive information, internal notes, and indicators whose disclosure could create risk. Defang indicators when practical for public sharing.

## Updating the register

When adding or changing an entry, preserve its indicator ID and record the identification date, indicator type, value, source, confidence, severity, and relevant actor/campaign or ATT&CK context where available. Mark uncertain attribution clearly and retain source references so entries can be reviewed.

## Disclaimer

This register is provided for defensive threat intelligence and security operations. Indicator accuracy and attribution can change as new evidence becomes available. Validate entries against current, trusted sources before taking action.


