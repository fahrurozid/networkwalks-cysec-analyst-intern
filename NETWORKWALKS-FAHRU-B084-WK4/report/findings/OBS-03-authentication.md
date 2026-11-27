# OBS-03 — Authentication Form Assessment

**Endpoints:**
- `/patient/login.php`
- `/staff/login.php`

**Observed behavior and form structure:**
- Both login forms use POST.
- Both submit to `login.php`.
- Both expose username and password fields.
- Patient login includes a client-side show-password toggle.
- No forgot-password or registration links were found in the inspected HTML.
- No visible CSRF token was found in either form.

**Assessment:**
The two portals expose conventional username/password login forms. The inspected HTML does not reveal a visible CSRF token or account recovery and registration functionality.

These observations do not establish the absence of server-side CSRF protection or the security of the authentication implementation.

**Status:** Preliminary; server-side authentication controls not yet assessed.
