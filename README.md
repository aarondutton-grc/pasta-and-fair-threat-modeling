# PASTA + FAIR Threat Modeling Case Study
### Ransomware Risk Quantification · Healthcare SaaS Platform

> **Portfolio note:** Illustrative scenario developed for GRC portfolio and interview purposes. Methodology is grounded in PASTA (OWASP) and FAIR (Open Group Standard). All organization names and data are fictional.

---

## Overview

This case study demonstrates end-to-end threat modeling for a healthcare SaaS platform storing ePHI, combining two complementary frameworks:

- **PASTA** (Process for Attack Simulation and Threat Analysis) — structured, attacker-centric threat discovery across 7 stages
- **FAIR** (Factor Analysis of Information Risk) — financial quantification of threat scenarios via Monte Carlo simulation

The scenario: a financially motivated RaaS (Ransomware-as-a-Service) group targeting a multi-tenant transplant data management platform via a phishing → credential theft → VPN → ransomware kill chain.

---

## Key Outputs

| Metric | Value |
|---|---|
| Expected Annual Loss (Mean ALE) | ~$2.8M |
| Median ALE (50th percentile) | $1.9M |
| 90th Percentile ALE | $6.4M |
| ALE Reduction with Controls | ~$1.8M |
| Control Investment (annual) | ~$255K |
| **ROI Signal** | **~7:1** |

---

## Files

| File | Description |
|---|---|
| `PASTA_FAIR_Case_Study.pdf` | Full case study — PASTA walkthrough, FAIR inputs/outputs, control ROI analysis |
| `PASTA_and_FAIR_case_study_talking_p.txt` | Presentation talking points for each section |

---

## Methodology

### PASTA — 7-Stage Walkthrough

| Stage | Focus | Key Finding |
|---|---|---|
| 1 — Business Objectives | Uptime, HIPAA/SOC 2, SLA (4-hr RTO / 24-hr RPO) | Scopes FAIR asset: production EHR + database |
| 2 — Technical Scope | AWS multi-tenant architecture, trust boundaries | Highest-risk boundary: VPN → Jump Host → Prod |
| 3 — Application Decomposition | DFD analysis | Backup encryption keys co-located with production (**critical finding**) |
| 4 — Threat Analysis | RaaS actor profiling | Kill chain: Phishing → credential theft → VPN → lateral movement → ransomware |
| 5 — Vulnerability Analysis | Control gap mapping | No FIDO2 MFA, no PAM, no DB-tier segmentation |
| 6 — Attack Modeling | Attack tree construction | Backup key co-location enables recovery destruction → drives loss ceiling to $13M |
| 7 — Risk & Impact Analysis | FAIR Monte Carlo applied | ALE range and control ROI quantified |

### FAIR — Monte Carlo Inputs

Distributions used: **PERT** for frequency and vulnerability; **Lognormal** for loss magnitude. 10,000 iterations.

| Input | Min | Most Likely | Max | Rationale |
|---|---|---|---|---|
| Threat Event Frequency | 2×/yr | 6×/yr | 20×/yr | Healthcare actively targeted; HHS breach data supports high frequency |
| Vulnerability (contact → action probability) | 15% | 35% | 65% | MFA + EDR provide resistance; FIDO2/PAM gaps create realistic attack path |
| Loss Magnitude | $1.45M | $3.2M | $13M | Wide range reflects backup key co-location tail risk |

### FAIR — Monte Carlo Output

| Percentile | Annualized Loss Exposure |
|---|---|
| 10th (best realistic) | $420K |
| 50th — Median | $1.9M |
| Mean (Expected) | $2.8M |
| 90th — Near worst case | $6.4M |
| 99th — Tail event | $14.1M |

---

## Control Investment Analysis

| Control | Annual Cost | Est. ALE Reduction | Priority |
|---|---|---|---|
| FIDO2 / Phishing-Resistant MFA | $40K | ~$800K | ★★★ Strong |
| PAM Solution (CyberArk / BeyondTrust) | $120K | ~$600K | ★★★ Strong |
| Backup Key Isolation (separate AWS account) | $15K | ~$2M tail reduction | ★★★★ Very Strong |
| Database Tier Network Segmentation | $80K | ~$400K | ★★ Moderate |
| **Total** | **$255K/yr** | **~$1.8M/yr** | **~7:1 ROI** |

The highest-ROI control is also the cheapest: isolating backup encryption keys to a separate AWS account ($15K/yr) effectively eliminates the worst-case tail scenario that accounts for the $13M upper loss bound.

---

## Why PASTA + FAIR Together

**PASTA** excels at structured threat discovery — it prevents missed attack scenarios by grounding analysis in business context, architecture, and attacker simulation before any numbers are assigned.

**FAIR** solves what PASTA alone cannot: prioritization. By converting PASTA's qualitative outputs into financial loss distributions, FAIR answers the question executives actually care about — not *"are we at risk?"* (the answer is always yes) but *"what is that risk worth, and what should we spend to reduce it?"*

---

## Frameworks & Standards Referenced

- [PASTA — OWASP](https://owasp.org/www-community/Threat_Modeling)
- [FAIR — Open Group Standard](https://www.opengroup.org/open-fair)
- HIPAA Security Rule (45 CFR Part 164)
- SOC 2 Type II (AICPA Trust Services Criteria)
- NIST CSF 2.0 — ID.RA (Risk Assessment)
- MITRE ATT&CK — TA0001 (Initial Access), TA0008 (Lateral Movement), T1486 (Data Encrypted for Impact)

---

## Author

**Aaron Dutton**
GRC Professional | Healthcare SaaS | HIPAA · SOC 2 · NIST CSF  
[LinkedIn](https://www.linkedin.com/in/) · [GitHub](https://github.com/)

---

*License: MIT*
