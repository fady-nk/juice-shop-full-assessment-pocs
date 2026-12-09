# Source and Methodology

## Source
The primary source is the user's uploaded 213-page PDF, *Web Application Penetration Testing Report (OWASP Juice Shop)*, dated 14 May 2025, prepared for the Digital Egypt Pioneers Initiative (DEPI).

## Scope in the source
The report describes a black-box assessment of a locally hosted OWASP Juice Shop instance at `127.0.0.1:3000`. It explicitly excludes physical security, social engineering, and denial-of-service testing.

## Counting discrepancy
The report's executive summary says 62 security issues. Its table of contents and findings overview visibly enumerate 61 unique finding IDs. This repository includes all 61 IDs that can be individually identified from the contents and does not fabricate an additional finding. Check the original overview/body for a possible omitted item or counting difference.

## Risk labels
Risk labels are transcribed from the report's findings overview. They are not recalculated. The report uses some repeated or inconsistent numbering (for example 9.2 appears for Email leak in the overview while the contents list File Upload Size Restriction as 9.3; some 8.x labels also differ between contents and overview). This repository follows the table-of-contents IDs and preserves original title/risk details where possible; review each source excerpt before treating the mapping as canonical.

## Reproduction status
The source report documents what the original team reported in 2025. The current repository does not claim those findings have been revalidated. Each entry begins with a pending reproduction status and must be updated only after a fresh, authorized local test with redacted evidence.

## Safety
Sensitive proof-of-concept details are constrained to synthetic accounts and local lab validation. No testing instructions authorize targeting real users, third-party infrastructure, public systems, or production data.
