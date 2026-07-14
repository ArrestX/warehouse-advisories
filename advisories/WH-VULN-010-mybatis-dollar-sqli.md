# Warehouse — MyBatis `${}` Interpolation (WH-VULN-010)

| Field | Value |
|-------|-------|
| Vendor | yeqifu |
| Product | Warehouse |
| Version | 0.0.1-SNAPSHOT |
| Type | SQL Injection (latent) |
| CWE | CWE-89 |
| Auth | Any logged-in user |

## Summary

`PermissionMapper.xml` deletes with `pid = ${id}` instead of `#{id}`. HTTP entry passes an `Integer`, so classic string SQLi was not proven in lab — the mapper pattern is still wrong.

## Code

```xml
<delete id="deleteRolePermissionByPid">
    delete from sys_role_permission where pid = ${id}
</delete>
```

Caller: `PermissionServiceImpl.removeById` ← `deletePermission`.

## PoC

Shows the delete path fires (unsafe pattern / authz overlap with WH-VULN-001), not string injection:

```http
POST /permission/deletePermission HTTP/1.1
Host: TARGET
Content-Type: application/x-www-form-urlencoded
Cookie: JSESSIONID=VALID_SESSION
Connection: close

id=51
```

## Impact

Latent SQLi if typing or call paths change; should not ship `${}` for IDs.

## Fix

Use `#{id}`.

## References

- `POC_VERIFICATION_REPORT.md` §10

## Evidence (auto-captured)

![WH-VULN-010-deletePermission.png](./screenshots/WH-VULN-010-deletePermission.png)
