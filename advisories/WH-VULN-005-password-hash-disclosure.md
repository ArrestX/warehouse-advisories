# Warehouse — Password Hash and Salt Disclosure (WH-VULN-005)

| Field | Value |
|-------|-------|
| **Vendor** | yeqifu |
| **Product** | Warehouse 仓库管理系统 |
| **Version** | 0.0.1-SNAPSHOT |
| **Type** | Information Disclosure |
| **CWE** | CWE-200 |
| **Authentication** | Low — any authenticated user |

## Summary

REST APIs return the full `User` entity including `pwd` (MD5 hash) and `salt` fields. The in-memory cache API also exposes all user records with credentials material, enabling offline password cracking.

## Affected endpoints

```
GET /user/loadAllUser
GET /user/getNowUser
GET /cache/loadAllCache
```

## Password algorithm

- Shiro `HashedCredentialsMatcher`: MD5, 2 iterations
- Formula: `pwd = MD5(MD5(plaintext + salt), 2)`
- Default password in `Constast.USER_DEFAULT_PWD`: `123456`
- Example from `warehouse.sql`: hash `532ac00e86893901af5f0be6b704dbc7`, salt `04A93C74C8294AA09A8B974FD1F4ECBB`

## Proof of Concept

```http
GET /user/loadAllUser?page=1&limit=10 HTTP/1.1
Host: TARGET
Cookie: JSESSIONID=VALID_SESSION
Accept: application/json, text/plain, */*
Connection: close


```

**Expected:** JSON `data[]` entries contain `"pwd"` and `"salt"` for every user.

## Impact

Mass credential hash leak; offline cracking of all user passwords due to weak MD5×2 scheme.

## Remediation

`@JsonIgnore` on `pwd`/`salt`; use response DTOs; restrict cache management APIs to super admins.

## References

- `POC_VERIFICATION_REPORT.md` §5
