<p align="center">
  <img src="https://img.shields.io/badge/Nuclei-Templates-blueviolet?style=for-the-badge&logo=nuclei&logoColor=white" alt="Nuclei Templates"/>
  <img src="https://img.shields.io/badge/Focus-CVE%20%7C%20CWE%20Validation-critical?style=for-the-badge" alt="Focus"/>
  <img src="https://img.shields.io/badge/Quality-High%20Fidelity-success?style=for-the-badge" alt="Quality"/>
</p>

<h1 align="center">Custom Nuclei Templates</h1>

<p align="center">
  High-quality, CWE-focused Nuclei templates for recent CVEs, exposures, and misconfigurations.<br>
  Built for threat intelligence, offensive reconnaissance, and defensive validation.
</p>

<p align="center">
  <a href="https://docs.projectdiscovery.io/templates/introduction"><img src="https://img.shields.io/badge/Docs-Nuclei-blue?style=flat-square" alt="Docs"/></a>
  <a href="https://github.com/projectdiscovery/nuclei-templates"><img src="https://img.shields.io/badge/Reference-Official%20Templates-orange?style=flat-square" alt="Official"/></a>
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License"/>
</p>

---

## Overview

This repository contains custom Nuclei templates focused on:

- Recent and high-impact CVEs (especially 2025/2026)
- Real CWE validation (not just product fingerprinting)
- Sensitive exposures and misconfigurations
- Practical use in threat intelligence and red/blue team operations

Templates are organized following the official `projectdiscovery/nuclei-templates` structure and aim for higher fidelity than simple version checks whenever a public PoC or reliable detection logic is available.

## Directory Structure

```
http/
├── cves/                  # CVE templates organized by year
│   ├── 2025/
│   └── 2026/
├── exposures/            # Sensitive file exposures (.git, .env, etc.)
└── misconfiguration/     # Insecure configurations
workflows/                # Multi-template workflows
```

## Usage

```bash
# Scan with all local templates
nuclei -t http/ -u https://target.com

# Only exposures
nuclei -t http/exposures/ -u https://target.com

# Only CVEs
nuclei -t http/cves/ -u https://target.com

# Filter by tags
nuclei -tags cve,exposure,git -u https://target.com

# List of targets
nuclei -t http/ -l targets.txt

# Validate a template
nuclei -t path/to/template.yaml -validate
```

## Quality Classification

Templates are classified by how well they validate the actual vulnerability (CWE):

| Classification       | Description                                                                 | Example Behavior                          |
|----------------------|-----------------------------------------------------------------------------|-------------------------------------------|
| **FULL_VALIDATION**  | Strong evidence of the vulnerability (write/read-back, OOB, known hash, etc.) | Marker file write + read confirmation    |
| **PARTIAL_POC**      | Exercises anomalous behavior or partial exploit path without full impact   | Auth bypass indicators, payload acceptance |
| **VERSION_FINGERPRINT** | Detects product + potentially vulnerable version                        | Version extraction from headers/body     |
| **EXPOSURE_ONLY**    | Only detects product presence (needs improvement)                           | Login page detection                     |

### Notable Templates (2026)

| CVE              | Classification       | Notes                                      |
|------------------|----------------------|--------------------------------------------|
| CVE-2026-133968  | FULL_VALIDATION      | Traversal write + read-back with marker    |
| CVE-2026-106125  | FULL_VALIDATION      | Unauth RCE via known md5 callback          |
| CVE-2026-126752  | FULL_VALIDATION      | Unauth RCE via DAG API + interactsh        |
| CVE-2026-144233  | PARTIAL_POC          | JWT minting via OAuth2 proxy               |
| CVE-2026-145025  | PARTIAL_POC          | Password reset poisoning                   |
| CVE-2026-133469  | PARTIAL_POC          | Auth bypass via cookie                     |
| CVE-2026-118207  | VERSION_FINGERPRINT  | Microsoft Exchange version detection       |
| CVE-2026-0322    | VERSION_FINGERPRINT  | PAN-OS management fingerprint              |

> Full list and individual quality notes are maintained as templates are added and reviewed.

## Adding New Templates

1. Place the YAML file in the appropriate directory (`http/cves/YYYY/` for CVEs).
2. Follow Nuclei best practices: specific matchers, multi-layer validation when possible, honest title/description.
3. Prefer real CWE validation over pure fingerprinting when a PoC exists.
4. Test locally:
   ```bash
   nuclei -t your-template.yaml -u https://testphp.vulnweb.com -validate
   nuclei -t your-template.yaml -u https://vulnerable-instance -debug
   ```
5. Only set `metadata.verified: true` after successful testing against a known-vulnerable target.

## Automation

This repository is actively maintained with automated daily template generation and quality review processes focused on high-impact CVEs affecting enterprise and ICS/OT technologies.

## References

- [Nuclei Documentation](https://docs.projectdiscovery.io/templates/introduction)
- [Official Template Creation Guide](https://github.com/projectdiscovery/nuclei-templates/blob/main/TEMPLATE-CREATION-GUIDE.md)
- [Official Template Review Guide](https://github.com/projectdiscovery/nuclei-templates/blob/main/TEMPLATE-REVIEW-GUIDE.md)
- [ProjectDiscovery Nuclei Templates](https://github.com/projectdiscovery/nuclei-templates)

---

<p align="center">
  Made for practical threat intelligence and high-signal scanning.<br>
  <sub>Templates are provided as-is. Always validate in your environment.</sub>
</p>
