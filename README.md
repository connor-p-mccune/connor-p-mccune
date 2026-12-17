# Hi, I'm Connor 👋

**Computer Science student at Florida Polytechnic University with a cybersecurity concentration, focused on Linux hardening and security compliance.** I harden Red Hat servers against the DISA STIG, and I build Python tools that check cloud environments against NIST standards and produce audit-ready evidence.

- 🎓 B.S. Computer Science, Cybersecurity concentration · Class of 2028 · 3.74 GPA
- 🛡️ Focus: DISA STIG · SCAP/OpenSCAP · RHEL 9 · Ansible · NIST SP 800-53/171 · CMMC
- 📜 CompTIA Security+ exam scheduled for January 6, 2027
- 🏁 Florida Poly Cybersecurity Team (CTFs: web exploitation, AI jailbreaks)
- 🇺🇸 U.S. citizen, eligible for a security clearance
- 🔎 Looking for Summer 2027 cyber engineering internships

## Featured project

### [Automated DISA STIG Hardening Pipeline: RHEL 9 on AWS](https://github.com/connor-p-mccune/rhel9-stig-pipeline)

Scans a stock RHEL 9 server on AWS against the DISA STIG with OpenSCAP, fixes the failed rules with Ansible, scans again, and writes up every rule it deliberately does not apply.

| | Baseline | Hardened | Tailored |
|---|---:|---:|---:|
| Score (out of 100) | 46.48 | 92.59 | 98.60 |
| CAT I fails | 10 | 3 | 0 |
| All fails | 255 | 23 | 6 |

- **Honest scoring:** "Tailored" is the same hardened server minus 17 documented exclusions. No extra fixes went into it, and rules with no automated check are never counted as passes.
- **Exclusions register:** every skipped rule has a reason, a compensating control, and the correct fix for a real deployment. FIPS mode and separate disk partitions, for example, have to be set up at install time.
- **Lockout caught before it happened:** the STIG's FIPS crypto policy stopped accepting my only SSH login key. The remediation script checks the effective SSH settings before any reboot and stopped the run first.
- **Change control:** traced an unplanned server replacement to a wildcard image lookup, then pinned the image by exact name so every scan starts from the same baseline.
- **Evidence in the repo:** raw scan results, HTML reports, and a pinned list of content and tool versions.
- **In progress:** an Ansible role (idempotency re-test under way), a Packer golden image that fails the build below a minimum score, and CI.

`RHEL 9` `OpenSCAP` `Ansible` `Terraform` `AWS` `Bash` `Python`

## Also built

### [NIST SP 800-171 AWS Compliance Scanner](https://github.com/connor-p-mccune/nist171-collector)

A Python CLI that inspects an AWS account with read-only API calls and checks it against the NIST SP 800-171 requirements that cloud configuration can actually prove.

- **Scope:** 42 requirements in the AC, AU, and IA families. 15 are assessed automatically, 14 get a guided manual review, and the rest are listed as not yet checked.
- **Outputs:** partial SPRS score (DoD Assessment Methodology v1.2.1), POA&M, HTML report, and OSCAL 1.1.3 assessment results.
- **Evidence:** every API response is saved with a timestamp and a SHA-256 hash.
- **Quality:** validated against a deliberately non-compliant Terraform-built AWS account, with 400+ pytest tests at about 95% coverage and CI running ruff, mypy, and gitleaks.

`Python` `boto3` `AWS` `Terraform` `pytest` `moto` `GitHub Actions`

## Toolbox

| Area | Tools & frameworks |
|---|---|
| Hardening & compliance | DISA STIG · SCAP / OpenSCAP · XCCDF · NIST SP 800-53 · NIST SP 800-171/171A · CMMC · DoD SPRS · POA&M · OSCAL |
| Systems & cloud | RHEL 9 · Ansible · Terraform · AWS (IAM, EC2, S3, KMS, CloudTrail) · SSH · Docker |
| Security tools | OpenSCAP · Nmap · Wireshark · Gitleaks |
| Languages | Python · Bash · PowerShell · SQL · C++ · C · Java · HCL · YAML |
| Workflow | Git/GitHub · GitHub Actions · pytest · VS Code |

## Connect

[LinkedIn](https://www.linkedin.com/in/connor-p-mccune) · [Email](mailto:connor.p.mccune@gmail.com)
