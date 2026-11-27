# OBS-04 — TLS Certificate and Connection

**Status:** No issue observed in initial validation

## Certificate

- Subject: CN=medirozahospital.com
- Issuer: SSL.com TLS Issuing RSA CA R1
- Valid from: 2026-08-14 20:59:46 GMT
- Valid until: 2027-02-28 21:05:45 GMT
- Subject Alternative Names:
  - medirozahospital.com
  - www.medirozahospital.com

## Negotiated Connection

- Protocol: TLS 1.3
- Cipher: TLS_AES_256_GCM_SHA384
- Certificate verification: Successful (return code 0)

## Assessment

The certificate was successfully verified, and the
observed connection negotiated TLS 1.3 with a strong cipher.

This check does not establish whether older TLS versions
or weaker cipher suites are disabled.

## Recommendation

Maintain certificate renewal and continue reviewing supported
TLS versions and cipher suites.
