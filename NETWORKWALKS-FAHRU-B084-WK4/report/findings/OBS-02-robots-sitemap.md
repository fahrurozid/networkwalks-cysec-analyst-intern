# OBS-02 — Public Robots and Sitemap Information

**Status:** Confirmed informational observation

## Observation

The public robots.txt file identifies the following paths:

- /patient/
- /staff/
- /old/

The sitemap.xml file lists public pages, including:

- /index.html
- /about.html
- /doctors.html
- /contact.html

## Security Impact

Robots.txt is intended to guide search-engine crawlers. It
does not enforce access control or protect restricted resources.
Its entries may reveal application paths worth reviewing.

## Recommendation

Do not rely on robots.txt to protect sensitive resources.
Enforce access restrictions on the server and avoid exposing
unnecessary internal paths.
