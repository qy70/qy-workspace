# Security Policy / 安全漏洞报告指南

## Supported Versions / 支持版本

| Version | Status |
| --- | --- |
| `v2.1.0-beta.1` (macOS arm64) | Supported public beta / 当前支持公测版 |
| Older internal test builds | Not supported for public distribution |

## Reporting a Vulnerability / 漏洞报告方式

**Please do NOT open a public GitHub Issue for security vulnerabilities, sandbox escapes, privilege escalation, or exposed private data.**

Use GitHub's built-in private channel:
- **Private Vulnerability Reporting**: https://github.com/qy70/qy-workspace/security/advisories/new
- If Private Vulnerability Reporting is temporarily unavailable in your region, open a minimal placeholder Issue titled `[Security Contact Request]` without any technical details or data, and maintainers will provide a private contact path.

### What to Include
- Release tag (e.g., `v2.1.0-beta.1`) and macOS version (`arm64`)
- Brief description of the affected boundary (Seatbelt isolation, project path validation, local HTTP CSRF token check, or binary packaging)
- Minimal reproduction steps using sanitized dummy paths/data only

### Strictly Prohibited in Reports or Issues
- Do **not** include real API keys, login sessions, OAuth tokens, personal project files, or full raw logs.
- Do **not** test or probe other users' accounts or third-party systems without authorization.

---

**中文说明：** 若发现目录隔离绕过、沙箱逃逸、CSRF 校验异常或敏感信息泄露风险，请勿发布公开 Issue，更不要粘贴真实凭据或项目原文日志。请通过 GitHub Private Vulnerability Reporting 提交最小脱敏复现信息，维护者核实影响后将协调修复并说明致谢方式。
