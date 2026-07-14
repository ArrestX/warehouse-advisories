# Warehouse — Druid Monitor Weak Credentials (WH-VULN-009)

| Field | Value |
|-------|-------|
| **Vendor** | yeqifu |
| **Product** | Warehouse 仓库管理系统 |
| **Version** | 0.0.1-SNAPSHOT |
| **Type** | Information Disclosure / Weak Credentials |
| **CWE** | CWE-798, CWE-200 |
| **Authentication** | Low — Shiro session + Druid `root/123456` |

## Summary

Alibaba Druid `stat-view-servlet` is enabled at `/druid/*` with default credentials `root/123456` (same as MySQL config). After obtaining any Shiro session, attackers can access SQL monitoring, connection info, and session data.

## Configuration

**File:** `application.yml`

```yaml
stat-view-servlet:
  enabled: true
  login-username: root
  login-password: 123456
  url-pattern: /druid/*
```

## Proof of Concept

```http
GET /druid/index.html HTTP/1.1
Host: TARGET
Cookie: JSESSIONID=VALID_SESSION
Accept: text/html
Connection: close


```

Login to Druid UI with `root` / `123456`.

## Impact

SQL statement disclosure, database connection metadata, potential session enumeration.

## Remediation

Disable `stat-view-servlet` in production; use strong credentials and IP allowlist if required.

## References

- `POC_VERIFICATION_REPORT.md` §9
