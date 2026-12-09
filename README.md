# OWASP Juice Shop — Full Assessment POC Portfolio

This repository organizes the DEPI team's *Web Application Penetration Testing Report (OWASP Juice Shop)* (14 May 2025) into individual finding records and a safe workflow for independent reproduction in a local lab.

## Coverage

- **61 individually enumerated finding IDs** appear in the report's table of contents.
- The executive summary states **62 issues**. The visible table of contents lists 61 IDs; this discrepancy is intentionally preserved rather than inventing a missing finding.
- The records cover the report's technical categories, from SQL Injection and XSS through SSRF and NoSQL.

See [FINDINGS-INDEX.md](FINDINGS-INDEX.md) and the individual files under [findings/](findings/).

## Evidence status

The finding descriptions are derived from the **2025 source report**. Historical report evidence is not proof that a finding has been independently reproduced in your current lab or against the current Juice Shop version.

Use these status labels consistently:

- **Documented in source report** — described in the original report.
- **Reproduced in local lab** — independently repeated, with your own evidence saved.
- **Remediated and retested** — a fix was applied and the test repeated.
- **Not reproduced / version-dependent** — not confirmed in the tested environment.

Do not mark a finding as independently verified until you have recorded the environment, steps, observed result, and your own evidence.

## Quick start — local lab only

Run OWASP Juice Shop bound to the loopback interface:

```bash
docker run --rm --name juice-shop-poc \
  -p 127.0.0.1:3000:3000 \
  bkimminich/juice-shop
```

Open `http://127.0.0.1:3000`. Stop the container with `Ctrl+C`. Do not expose this intentionally vulnerable application to a public network.

## Repository structure

```text
.
├── README.md
├── SOURCE-AND-METHODOLOGY.md
├── FINDINGS-INDEX.md
├── findings/       # individual source-grounded finding records
├── evidence/       # your own redacted reproduction and retest artifacts
└── LICENSE
```

## Suggested evidence structure

Create a folder for each finding under `evidence/<finding-id>/`, for example:

```text
environment.md
baseline-request.txt
test-request-redacted.txt
response-redacted.txt
browser-proof.png
retest.md
```

Use synthetic accounts and data. Never commit passwords, bearer tokens, session cookies, private keys, real user records, or unredacted personal information.

## Source and attribution

The source is the DEPI team's *Web Application Penetration Testing Report (OWASP Juice Shop)*, dated 14 May 2025. The report describes a black-box assessment of a locally hosted Juice Shop and references the OWASP Testing Guide and OWASP Top 10. See [SOURCE-AND-METHODOLOGY.md](SOURCE-AND-METHODOLOGY.md) for source and methodology notes.

The report credits **Hamza Ibrahim Kamal, Kyrillos Nabil Sedqi, Fady Nagy Kadry, Mohamed Ashraf Fathy, Ahmed Hany Sayed, and Mohamed Abdellatef Refay**, and identifies the **Digital Egypt Pioneers Initiative (DEPI)**. Preserve this attribution when adapting report-derived material. This repository is a companion learning artifact, not a replacement for the original report.

## Responsible use

Test only systems you own or have explicit permission to assess. Keep exercises inside the local Juice Shop lab. For credential attacks, data exposure, SSRF, file disclosure, account takeover, and privilege escalation, use synthetic data and minimal validation. Do not extract real secrets, target third-party services, or disrupt availability.


## POC visuals

Each finding record includes a source-referenced visual in `assets/poc-diagrams/`. These are **illustrative portfolio diagrams**, not screenshots extracted from the original PDF and not proof of independent reproduction. The source report's page range and original risk are identified in each visual. Use the original PDF for the underlying historical screenshots and descriptions; add separately captured, redacted lab evidence only after independently reproducing a finding.
