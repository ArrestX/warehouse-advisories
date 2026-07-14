# Warehouse — MyBatis `${}` SQL Interpolation (WH-VULN-010)

| Field | Value |
|-------|-------|
| **Vendor** | yeqifu |
| **Product** | Warehouse 仓库管理系统 |
| **Version** | 0.0.1-SNAPSHOT |
| **Type** | SQL Injection (latent / limited exploitability) |
| **CWE** | CWE-89 |
| **Authentication** | Low — any authenticated user |

## Summary

`PermissionMapper.xml` uses `${id}` string interpolation instead of `#{id}` parameterized binding when deleting role-permission mappings. The entry point passes `Integer` from `deletePermission`, limiting practical injection via HTTP, but the pattern is unsafe and would be exploitable if `id` type or call path changes.

## Vulnerable code

**File:** `src/main/resources/mapper/sys/PermissionMapper.xml`

```xml
<delete id="deleteRolePermissionByPid">
    delete from sys_role_permission where pid = ${id}
</delete>
```

**Caller:** `PermissionServiceImpl.removeById()` → `PermissionController.deletePermission`

## Proof of Concept

Demonstrate unsafe SQL pattern via authorized delete (not injection):

```http
POST /permission/deletePermission HTTP/1.1
Host: TARGET
Content-Type: application/x-www-form-urlencoded
Cookie: JSESSIONID=VALID_SESSION
Content-Length: 5
Connection: close

id=52
```

## Impact

Latent SQL injection risk; defense-in-depth failure.

## Remediation

Replace `${id}` with `#{id}`.

## References

- `POC_VERIFICATION_REPORT.md` §10
