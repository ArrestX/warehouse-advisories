# Warehouse Security Advisories

Public write-ups for VulDB / CVE submission (WH-VULN-* series).

| ID | File | Severity | Auth |
|----|------|----------|------|
| WH-VULN-001 | [missing API auth](./WH-VULN-001-missing-api-auth.md) | Critical | any login |
| WH-VULN-002 | [mass assignment](./WH-VULN-002-mass-assignment-privesc.md) | Critical | any login |
| WH-VULN-003 | [role assign](./WH-VULN-003-arbitrary-role-assign.md) | Critical | any login |
| WH-VULN-004 | [path traversal](./WH-VULN-004-path-traversal.md) | High | any login |
| WH-VULN-005 | [hash leak](./WH-VULN-005-password-hash-disclosure.md) | High | any login |
| WH-VULN-006 | [stored XSS](./WH-VULN-006-stored-xss-notice.md) | High | any login |
| WH-VULN-007 | [upload](./WH-VULN-007-unrestricted-upload.md) | High | any login |
| WH-VULN-008 | [IDOR](./WH-VULN-008-idor-update-user.md) | Medium | any login |
| WH-VULN-009 | [Druid weak creds](./WH-VULN-009-druid-weak-creds.md) | Medium | login + Druid |
| WH-VULN-010 | [MyBatis `${}`](./WH-VULN-010-mybatis-dollar-sqli.md) | Low / grey | any login |

Lab target: `http://127.0.0.1:8888`, user `lisi` / `123456`.

```bash
python3 ../poc_verify/warehouse_login.py login --base http://localhost:8888 --user lisi --password 123456
```
