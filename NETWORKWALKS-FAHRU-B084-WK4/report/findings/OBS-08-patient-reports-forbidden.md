# OBS-08 — Patient Reports Directory Access Denied

**Endpoint:** `/patient/reports/`

**Method:** GET

**Observed response:** HTTP 403 Forbidden

**Assessment:**
The server denied direct access to the patient reports directory. This is evidence of access restriction at the directory endpoint.

The response does not establish whether individual report files are protected or whether access control is correctly enforced across the application.

**Status:** Observed; no bypass demonstrated.
