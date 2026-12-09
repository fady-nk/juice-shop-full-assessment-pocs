# OWASP Juice Shop — Full Assessment POC Portfolio

This repository expands the uploaded *Web Application Penetration Testing Report (OWASP Juice Shop)* (DEPI, issued 14 May 2025) into individual finding records.

## Coverage

- **61 individually enumerated findings** from the report's table of contents.
- **20 top-level technical categories** (sections 3–20, including SQL Injection through NoSQL).
- The report's executive summary states **62 issues**, while the visible table of contents enumerates **61 finding IDs**. This discrepancy is preserved rather than inventing a 62nd finding. Review the original report's findings overview and body to reconcile it before publication.

Each finding file contains the source-assigned title, source risk, page range, extracted source text, safe local-lab workflow, expected behavior, impact assessment prompts, remediation/retest guidance, and evidence checklist.

## Important status distinction

The source report says the assessment team marked the listed findings as passed during its 2025 engagement. That is **historical source evidence**. It does not mean that these POCs have been re-run by you in the current lab or that they are confirmed against the current Juice Shop release. Every entry is initially marked **not yet independently reproduced**.

## Quick start

Run the intentionally vulnerable application locally:

```bash
docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop
```

Open `http://127.0.0.1:3000`. Keep the container local; do not expose it publicly.

## Repository structure

```text
.
├── README.md
├── SOURCE-AND-METHODOLOGY.md
├── FINDINGS-INDEX.md
├── findings/                 # one Markdown record per finding ID
├── evidence/                 # add redacted screenshots/logs per finding
└── LICENSE
```

## Evidence naming convention

Use `evidence/<finding-id>/` and name files clearly, e.g.:
- `baseline-request.txt`
- `test-request-redacted.txt`
- `response-redacted.txt`
- `browser-proof.png`
- `retest.md`

Never commit passwords, bearer tokens, cookies, real emails, customer records, or private keys.

## Attribution

The source report lists Hamza Ibrahim Kamal, Kyrillos Nabil Sedqi, Fady Nagy Kadry, Mohamed Ashraf Fathy, Ahmed Hany Sayed, and Mohamed Abdellatef Refay as contributors and identifies the Digital Egypt Pioneers Initiative (DEPI). Preserve the original team attribution when publishing adapted content. This repository is a companion study artifact, not a replacement for the original report.

## Safe testing

Only test systems you own or have explicit permission to assess. These documents are intended for controlled Juice Shop exercises. For sensitive categories (credential attacks, data exposure, SSRF, file disclosure, account takeover, and privilege escalation), use synthetic data and minimal validation; do not extract real secrets, attack third-party services, or disrupt availability.
