# OBS-05 — HTTP to HTTPS Redirection

**Status:** No issue observed

## Evidence

HTTP request:
- Status: 301 Moved Permanently
- Destination: https://medirozahospital.com/

HTTPS request:
- Status: HTTP/2 200
- Content-Type: text/html

## Assessment

The HTTP endpoint redirects visitors to the HTTPS endpoint.

The inspected HTTPS response did not include a
Strict-Transport-Security header.

## Recommendation

Consider enabling HTTP Strict Transport Security (HSTS)
after confirming that HTTPS is consistently available across
all relevant application subdomains.
