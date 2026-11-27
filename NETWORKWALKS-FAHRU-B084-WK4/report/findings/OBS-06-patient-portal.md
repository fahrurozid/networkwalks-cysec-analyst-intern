# OBS-06 — Patient Portal Authentication Redirect

**Endpoint:** `/patient/portal.php`

**Unauthenticated response:**
- HTTP 302 Found
- Redirect destination: `login.php`
- PHP session cookie issued

**Redirect destination:**
- HTTP 200 OK
- Login page returned
- PHP session cookie issued

**Assessment:**
The patient portal redirects unauthenticated requests to its login page. This indicates an authentication gate is present at the tested endpoint.

This observation does not establish whether all patient resources enforce authorization or whether the authentication mechanism can be bypassed.

**Status:** Observed; no bypass demonstrated.
