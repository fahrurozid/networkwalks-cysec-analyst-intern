# Penetration Testing Report
## Mediroza General Hospital

**Target:** https://medirozahospital.com  
**Assessment type:** Black-box web application penetration test  
**Assessment period:** November 2026  
**Environment:** Authorized educational testing environment  
**Data classification:** Mentor-confirmed synthetic test data  
**Report status:** Final assessment report

---

## 1. Executive Summary

A black-box security assessment was conducted against
`https://medirozahospital.com` to identify exposed resources,
review authentication mechanisms, and evaluate observable
web application security controls.

The assessment confirmed an unauthenticated directory-listing
issue affecting three application paths:

- `/patient/`
- `/staff/`
- `/old/`

The directory indexes disclose application paths and filenames,
including a patient reports directory, a download endpoint,
an error log filename, and an old database backup filename.

The exposure increases the risk of information disclosure and
may provide attackers with useful information about the
application's internal structure.

However, the assessment did not establish that the listed
reports, logs, or database backup could be retrieved. The
patient reports directory returned HTTP 403 Forbidden when
requested directly.

The assessment also observed an authentication redirect on
the patient portal, differences in session-cookie behavior
between the two login endpoints, and several web-security
hardening opportunities.

**Overall conclusion:** Directory indexing is the primary
confirmed security finding. Further authenticated testing and
file-level access-control validation are required to determine
the full impact.

---

## 2. Scope and Methodology

### 2.1 Scope

The authorized target was:

`https://medirozahospital.com`

Testing was restricted to the specified target domain.

The assessment followed the assignment's black-box testing
approach and included:

- DNS and web-server reconnaissance.
- Public application and directory discovery.
- HTTP and HTTPS configuration inspection.
- TLS certificate inspection.
- Authentication form inspection.
- Unauthenticated endpoint response testing.
- Evidence preservation using screenshots and SHA-256 hashes.

### 2.2 Testing limitations

The assessment did not establish successful authentication
bypass, unauthorized patient-record access, or staff-area access.

The following objectives remain unverified:

- Retrieval of all three patient PDF reports.
- PDF encryption analysis and password recovery.
- Examination of retrieved reports and metadata.
- Identification of staff salary and shareholder information.
- Validation of any further critical server exposure.

These objectives are not reported as completed because
successful access and supporting evidence were not obtained.

### 2.3 Methodology

Testing used low-impact HTTP requests, response-header
inspection, HTML inspection, directory-index review, and
TLS inspection.

No denial-of-service testing was performed. No out-of-scope
systems were intentionally tested.

---

## 3. Testing Environment and Tools

**Workstation:** Ubuntu on Windows Subsystem for Linux 2  
**Architecture:** x86_64

Tools used or available during the assessment:

- curl — HTTP requests and response inspection.
- Chromium Headless — screenshot evidence.
- OpenSSL — TLS certificate and protocol inspection.
- WhatWeb — web technology fingerprinting.
- grep and standard Linux utilities — HTML inspection
  and evidence processing.
- SHA-256 utilities — evidence integrity hashes.

The assessment identified LiteSpeed as the web server
and PHP 8.2.36 through response headers.

---

## 4. Findings and Observations

### F-01 — Unauthenticated Directory Listing

**Severity:** Medium  
**Status:** Confirmed  
**Affected endpoints:**

- `/patient/`
- `/staff/`
- `/old/`

#### Description

Unauthenticated requests to the three affected paths returned
HTTP 200 responses containing directory indexes.

The patient directory listing disclosed entries including:

- `reports/`
- `download.php`
- `error_log`
- `login.php`
- `logout.php`
- `portal.php`

The staff directory also exposed a directory index.

The old directory listing disclosed the filename:

`mediroza_db_backup_2019.sql`

#### Evidence

- All three directory paths returned HTTP 200.
- The returned HTML pages contained directory-index titles
  and listed resource names.
- Screenshots were preserved:
  - `F-01-patient-directory.png`
  - `F-01-staff-directory.png`
  - `F-01-old-directory.png`
- HTML evidence and SHA-256 hashes were preserved.

#### Impact

Directory indexing discloses application structure and
resource names that may assist further attacks.

The exposed patient-related paths and database-backup
filename increase the potential impact if the corresponding
files are accessible without appropriate authorization.

The assessment did not retrieve or inspect the listed
patient reports, logs, or database backup. Therefore,
unauthorized disclosure of their contents is not established.

#### Recommendation

1. Disable directory indexing in the web-server configuration.
2. Store database backups and logs outside public web roots.
3. Remove obsolete backup files from publicly accessible
   directories.
4. Enforce server-side authentication and authorization
   on patient and staff resources.
5. Review file-download endpoints for authorization checks.
6. Re-test all affected paths after remediation.

---

### OBS-02 — robots.txt and Sitemap Disclosure

**Status:** Informational

The `robots.txt` file identifies the following paths as
disallowed for crawlers:

- `/patient/`
- `/staff/`
- `/old/`

The sitemap lists public pages including the homepage,
about, doctors, and contact pages.

Robots directives are not access-control mechanisms.
Sensitive paths must be protected by server-side controls.

**Recommendation:** Do not rely on robots.txt to protect
confidential resources.

---

### OBS-03 — Authentication Form Assessment

**Status:** Observed; server-side controls not fully assessed

Both patient and staff login pages use POST forms with
username and password fields and submit to `login.php`.

The patient form includes a client-side show-password toggle.
The staff form labels the username field as Staff ID.

No visible registration link, password-reset link, or CSRF
token was identified in the inspected HTML.

This does not establish that server-side CSRF protection
or account recovery functionality is absent.

**Recommendation:**

- Implement and validate CSRF protection where appropriate.
- Provide secure account recovery procedures.
- Apply server-side input validation and authentication controls.
- Use secure password storage and account lockout or throttling
  protections appropriate to the application.

---

### OBS-04 — TLS Configuration

**Status:** No certificate validation issue observed

The inspected endpoint negotiated TLS 1.3 using
`TLS_AES_256_GCM_SHA384`.

The certificate:

- Subject: `medirozahospital.com`
- Issuer: SSL.com TLS Issuing RSA CA R1
- Verification result: OK
- Subject alternative names include the root domain
  and `www.medirozahospital.com`.

No certificate verification error was observed.

**Recommendation:** Maintain certificate renewal and
modern TLS configuration.

---

### OBS-05 — HTTP to HTTPS Redirect

**Status:** Observed

An HTTP request to the homepage returned HTTP 301 and
redirected to the HTTPS endpoint.

The tested HTTPS response did not include an HSTS header.

**Recommendation:** Consider implementing HTTP Strict
Transport Security after confirming that all relevant
subdomains support HTTPS.

---

### OBS-06 — Patient Portal Authentication Redirect

**Status:** Authentication gate observed

An unauthenticated request to `/patient/portal.php`
returned HTTP 302 and redirected to `login.php`.

The redirected login page returned HTTP 200.

This demonstrates a redirect to the login page for the
tested portal endpoint. It does not prove that every
patient resource is protected.

**Recommendation:** Verify authorization independently
for every patient-data endpoint and file-download operation.

---

### OBS-07 — Empty Login POST Response

**Status:** Observed

An empty POST request to each login endpoint returned
HTTP 200.

The patient endpoint issued a PHP session cookie and
returned no-cache headers.

The staff endpoint did not issue a Set-Cookie header
in the tested response.

These observations do not demonstrate authentication
success, authentication failure, or a bypass.

**Recommendation:** Review session initialization,
cookie configuration, and authentication error handling.

---

### OBS-08 — Patient Reports Directory Access Denied

**Status:** Access restriction observed

A GET request to `/patient/reports/` returned HTTP 403
Forbidden.

This indicates that the server denied the tested directory
request. It does not establish whether individual files
are protected by equivalent authorization controls.

**Recommendation:** Validate access control for individual
files and download endpoints using authorized test accounts.

---

## 5. Risk Summary

| ID | Finding | Severity | Assessment |
|---|---|---|---|
| F-01 | Unauthenticated directory listing | <span class="severity severity-medium">MEDIUM</span> | Confirmed vulnerability |
| OBS-02 | robots.txt and sitemap disclosure | <span class="severity severity-info">INFO</span> | Informational observation |
| OBS-03 | Authentication form observations | <span class="severity severity-info">INFO</span> | Informational observation |
| OBS-04 | TLS configuration | <span class="severity severity-info">INFO</span> | No issue observed |
| OBS-05 | Missing observed HSTS header | <span class="severity severity-low">LOW</span> | Security hardening opportunity |
| OBS-06 | Patient portal redirects to login | <span class="severity severity-info">INFO</span> | Positive control observed |
| OBS-07 | Empty login POST behavior | <span class="severity severity-info">INFO</span> | Informational observation |
| OBS-08 | Patient reports directory returns 403 | <span class="severity severity-info">INFO</span> | Access restriction observed |

F-01 may warrant a higher rating if subsequent authorized
testing confirms public access to sensitive files.

---

## 6. Recommendations and Remediation Priority

### Priority 1 — Disable directory indexing

Disable directory browsing for the affected application
directories. Verify that direct requests no longer expose
directory contents.

### Priority 2 — Protect sensitive files

Move database backups, logs, and confidential documents
outside publicly accessible web directories.

### Priority 3 — Enforce authorization

Require server-side authorization checks for patient reports,
staff resources, and all file-download operations.

### Priority 4 — Review authentication and sessions

Review session lifecycle, cookie attributes, CSRF protection,
password recovery, and authentication error handling.

### Priority 5 — Improve HTTP security configuration

Consider HSTS and other appropriate security headers,
including Content-Security-Policy, X-Content-Type-Options,
X-Frame-Options or frame-ancestors, and Referrer-Policy.

### Priority 6 — Retest

After remediation, repeat the affected requests and verify
that directory indexes and sensitive files are no longer
publicly accessible.

---

## 7. Evidence Inventory

### Screenshots

- `report/screenshots/F-01-patient-directory.png`
- `report/screenshots/F-01-staff-directory.png`
- `report/screenshots/F-01-old-directory.png`

### HTML evidence

- `recon/patient-directory.html`
- `recon/staff-directory.html`
- `recon/old-directory.html`
- `recon/patient-login.html`
- `recon/staff-login.html`
- `recon/patient-reports-directory.html`

### Response headers

- `evidence/headers/homepage.txt`
- `evidence/headers/patient-login.txt`
- `evidence/headers/staff-login.txt`
- `evidence/headers/patient-reports.txt`

### Integrity manifests

- `evidence/directory-listing-hashes.txt`
- `evidence/robots-sitemap-hashes.txt`
- `evidence/screenshot-hashes.txt`

---

## 8. Conclusion

The assessment confirmed that unauthenticated users can
view directory listings in the patient, staff, and old
application directories.

This represents an information-disclosure weakness that
should be remediated by disabling directory indexing and
protecting sensitive resources.

The patient portal redirected unauthenticated requests
to its login page, while the patient reports directory
returned HTTP 403 during the tested request.

The available evidence supports the confirmed directory-listing
finding and several supporting observations. It does not
establish successful access to confidential reports,
authentication bypass, PDF decryption, or disclosure of
staff and shareholder information.

Further authorized testing is required to complete those
objectives and determine whether additional vulnerabilities
exist.
