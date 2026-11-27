# F-01 — Unauthenticated Directory Listing

**Status:** Confirmed
**Severity:** High (provisional; impact requires further validation)
**Affected paths:**
- `/patient/`
- `/staff/`
- `/old/`

## Description

The web server exposes directory indexes when users request
the affected paths. The responses contain the title "Index of"
and display directory entries without requiring authentication.

The `/patient/` listing exposes links to:
- `/patient/reports/`
- `/patient/download.php`
- `/patient/error_log`
- `/patient/portal.php`
- `/patient/login.php`
- `/patient/logout.php`

The `/old/` listing exposes a database backup filename:
`mediroza_db_backup_2019.sql`.

The `/staff/` path also displays a directory index.

## Evidence

- HTTP responses for all three paths returned status 200.
- HTML page titles identify the responses as directory indexes.
- The patient and old directory listings expose the paths and
  filenames described above.

## Security Impact

Directory listing can disclose internal application structure,
resource names, and potentially sensitive files. The exposed
patient-report directory and database-backup filename increase
the risk of unauthorized information disclosure.

The contents and accessibility of those files have not been
verified. No patient records, logs, or database backups were
downloaded or inspected.

## Recommendation

- Disable directory indexing in the web server configuration.
- Restrict access to patient and staff resources through
  server-side authentication and authorization.
- Remove obsolete backups and sensitive files from public web roots.
- Store logs and database backups outside publicly accessible
  directories.
- Review access controls for file-download endpoints.
