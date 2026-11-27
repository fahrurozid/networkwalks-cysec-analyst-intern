# Mediroza General Hospital - Pentest Evidence

## Engagement
Target: https://medirozahospital.com
Testing type: Black-box penetration testing

## M1 - Initial Access
Status: Not started

## M2 - PDF Encryption Analysis
Status: Not started

## M3 - Further Data Exposure
Status: Not started

## M4 - Final Report
Status: Not started

## Findings
No verified findings yet.

## M1 - Initial Reconnaissance

### DNS
- IPv4: 199.188.201.16
- IPv6: No AAAA record returned
- Nameservers: dns1.namecheaphosting.com, dns2.namecheaphosting.com
- MX: Three mail exchangers under jellyfish.systems

### HTTP
- Status: HTTP/2 200
- Web server: LiteSpeed
- Content type: text/html

### Robots.txt
- /patient/
- /staff/
- /old/

### Sitemap
- /index.html
- /about.html
- /doctors.html
- /contact.html

Note: Discovered paths require further verification.
No confirmed vulnerabilities at this stage.

### Application Entry Points

- Patient login: /patient/login.php
- Staff login: /staff/login.php

Both routes were discovered in homepage HTML.

### Scanner Observation

- WhatWeb returned HTTP 403.
- curl homepage request returned HTTP 200.
- Reason for discrepancy: Not yet determined.

### Authentication
Pending inspection.

cat > report/findings/observations.md <<'EOF'
# Preliminary Security Observations

## OBS-01: Server Technology Disclosure
Evidence: PHP/8.2.36 and LiteSpeed headers.
Status: Needs impact assessment.

## OBS-02: Patient Session Cookie Configuration
Evidence: PHPSESSID response cookie.
Observed attributes: Secure.
HttpOnly and SameSite were not present in the supplied header.
Status: Needs verification.

## OBS-03: Application Route Discovery
Evidence:
- /patient/login.php
- /staff/login.php
- /old/

Status: Application mapping in progress.

## OBS-04: Directory Response Behavior
Evidence:
- /patient/ returns HTTP 200.
- /staff/ returns HTTP 200.
- /old/ returns HTTP 200.

Status: Content classification pending.

No confirmed exploitable vulnerabilities yet.
EOF


## Directory Listing Evidence — 2026-11-27

Captured and saved:
- recon/patient-directory.html
- recon/staff-directory.html
- recon/old-directory.html

All three paths returned HTTP 200 and displayed directory
indexes. The patient listing exposed additional application
paths, while the old listing exposed a database backup filename.

SHA-256 hashes are recorded in:
evidence/directory-listing-hashes.txt

No linked patient records, logs, or database backups were
downloaded or inspected.
