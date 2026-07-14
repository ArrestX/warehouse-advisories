# Warehouse — Druid Console Weak Creds (WH-VULN-009)

| Field | Value |
|-------|-------|
| Vendor | yeqifu |
| Product | Warehouse |
| Version | 0.0.1-SNAPSHOT |
| Type | Weak Credentials / Info Disclosure |
| CWE | CWE-798, CWE-200 |
| Auth | Shiro session + Druid `root` / `123456` |

## Summary

Druid `stat-view-servlet` is on at `/druid/*` with `root` / `123456` (same pattern as the DB password in lab configs). Any Shiro session can open the monitor after that login.

## Config

`application.yml` — `stat-view-servlet.enabled: true`, hardcoded username/password.

## PoC

```http
GET /druid/index.html HTTP/1.1
Host: TARGET
Cookie: JSESSIONID=VALID_SESSION
Accept: text/html
Connection: close


```

UI login: `root` / `123456`.

## Impact

SQL / connection metadata exposure via the monitor UI.

## Fix

Disable in prod, or strong password + IP allowlist.

## References

- `POC_VERIFICATION_REPORT.md` §9

## Evidence (auto-captured)

![WH-VULN-009-druid.png](./screenshots/WH-VULN-009-druid.png)
