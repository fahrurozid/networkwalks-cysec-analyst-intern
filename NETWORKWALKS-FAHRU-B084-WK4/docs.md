# NETWORKWALKS — WEEK 4
## Web Application Penetration Testing

**Candidate:** Fahru  
**Candidate ID:** B084  
**Assignment:** Week 4 — Final Project  
**Target:** `https://medirozahospital.com`  
**Assessment Type:** Authorized Black-Box Web Application Penetration Test

## 1. Project Overview

This repository contains the documentation, reconnaissance results, supporting evidence, and final report for the Week 4 penetration testing assignment.

## 2. Scope

Testing was conducted against the authorized target:

`https://medirozahospital.com`

## 3. Assessment Activities

- DNS and web application reconnaissance
- Patient and staff authentication review
- HTTP, HTTPS, and TLS configuration review
- Public directory exposure assessment
- Evidence collection and integrity verification
- Risk assessment and remediation recommendations

## 4. Confirmed Finding

**F-01 — Public Directory Listing**

Directory indexes were observed on the patient, staff, and legacy application paths. The listings disclosed application structure and filenames.

The finding is rated Medium. Access to the contents of the referenced patient reports and database backup was not established.

## 5. Assessment Limitations

The collected evidence demonstrates reconnaissance and selected security observations. PDF decryption and recovery of staff salary and shareholder information were not demonstrated. These objectives are not represented as successful compromises.

## 6. Repository Structure

- `report/` — Final report, findings, and screenshots.
- `recon/` — Reconnaissance outputs and checklist.
- `evidence/` — Supporting evidence and integrity hashes.
- `tools/` — Assessment scripts and supporting utilities.

## 7. Primary Deliverable

`report/Week 4 - Web Application Penetration Testing Report.pdf`

The Markdown report and supporting evidence are included for review.

---

**NETWORKWALKS — Cybersecurity Analyst Internship**  
**Week 4 Final Project**
