# Warehouse 仓库管理系统 Security Advisories

Public advisory / exploit write-ups for VulDB CVE submissions (WH-VULN-* series).

## 漏洞列表

| WH-VULN | 文件 | 严重度 | 需登录 |
|---------|------|--------|--------|
| WH-VULN-001 | [WH-VULN-001-missing-api-auth.md](./WH-VULN-001-missing-api-auth.md) | Critical | 是（任意低权限账号） |
| WH-VULN-002 | [WH-VULN-002-mass-assignment-privesc.md](./WH-VULN-002-mass-assignment-privesc.md) | Critical | 是 |
| WH-VULN-003 | [WH-VULN-003-arbitrary-role-assign.md](./WH-VULN-003-arbitrary-role-assign.md) | Critical | 是 |
| WH-VULN-004 | [WH-VULN-004-path-traversal.md](./WH-VULN-004-path-traversal.md) | High | 是 |
| WH-VULN-005 | [WH-VULN-005-password-hash-disclosure.md](./WH-VULN-005-password-hash-disclosure.md) | High | 是 |
| WH-VULN-006 | [WH-VULN-006-stored-xss-notice.md](./WH-VULN-006-stored-xss-notice.md) | High | 是 |
| WH-VULN-007 | [WH-VULN-007-unrestricted-upload.md](./WH-VULN-007-unrestricted-upload.md) | High | 是 |
| WH-VULN-008 | [WH-VULN-008-idor-update-user.md](./WH-VULN-008-idor-update-user.md) | Medium | 是 |
| WH-VULN-009 | [WH-VULN-009-druid-weak-creds.md](./WH-VULN-009-druid-weak-creds.md) | Medium | 是 + Druid 弱口令 |
| WH-VULN-010 | [WH-VULN-010-mybatis-dollar-sqli.md](./WH-VULN-010-mybatis-dollar-sqli.md) | Low | 是 |

## Push to GitHub

```bash
cd warehouse-master
git init
git add SECURITY_AUDIT_REPORT.md POC_VERIFICATION_REPORT.md advisories/
git commit -m "Add Warehouse security advisories"
git remote add origin https://github.com/YOUR_USERNAME/warehouse-advisories.git
git push -u origin main
```

## Auto-fill poc_verify GUI queue

```bash
cd ../poc_verify
cp advisory_config.example.json advisory_config.json
# 编辑 github_user / github_repo / files 映射 WH-VULN-*
python apply_advisory_urls.py
```

## 辅助脚本

```bash
python3 ../poc_verify/warehouse_login.py login --base http://localhost:8888 --user lisi --password 123456
```
