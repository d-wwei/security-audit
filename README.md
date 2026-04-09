# security-audit

Infrastructure-first security audit skill for AI coding agents. Five domains, CWE-tagged findings, two confidence modes.

## Why

Security audits from AI agents produce noise: false positives from filenames, generic warnings without evidence. This skill gates output with confidence thresholds (8/10 for daily, 2/10 for deep scan) and requires every finding to include CWE tag, file:line, evidence snippet, impact description, and concrete remediation.

## Install

```bash
git clone https://github.com/d-wwei/security-audit ~/.claude/skills/security-audit
```

Or install automatically as part of [Apex Forge](https://github.com/d-wwei/apex-forge).

## Usage

```
/security-audit                  # daily mode (default, 8/10 confidence gate)
/security-audit comprehensive    # full deep scan (2/10 confidence gate)
```

Five audit domains executed in order:

1. **Secrets Archaeology** — source code scan, git history, .env files
2. **Dependency Supply Chain** — known CVEs, outdated packages, dependency confusion
3. **CI/CD Pipeline** — expression injection, excessive permissions, untrusted checkout
4. **OWASP Top 10** — injection, broken access control, SSRF, auth failures
5. **Authentication & Authorization** — session management, JWT handling, password storage, RBAC

## Output Contract

```yaml
output:
  verdict: enum [PASS, FAIL, CONDITIONAL_PASS]
  findings: list
    - severity: enum [CRITICAL, HIGH, MEDIUM, LOW]
      cwe: string
      description: string
      remediation: string
```

## License

MIT

---

# security-audit

AI 编程 Agent 的基础设施优先安全审计 skill。5 个审计域，CWE 标签，两种置信度模式。

## 为什么需要

AI Agent 做安全审计容易产生噪声：根据文件名误报、没有证据的通用警告。这个 skill 用置信度门控输出（日常 8/10，深度扫描 2/10），每个发现必须包含 CWE 标签、file:line、证据片段、影响描述和具体修复方案。

## 安装

```bash
git clone https://github.com/d-wwei/security-audit ~/.claude/skills/security-audit
```

或通过 [Apex Forge](https://github.com/d-wwei/apex-forge) 自动安装。

## 使用

```
/security-audit                  # 日常模式（默认，8/10 置信度门控）
/security-audit comprehensive    # 全面深度扫描（2/10 置信度门控）
```

5 个审计域按序执行：

1. **密钥考古** — 源码扫描、git 历史、.env 文件
2. **依赖供应链** — 已知 CVE、过期包、依赖混淆
3. **CI/CD 管线** — 表达式注入、过度权限、不可信 checkout
4. **OWASP Top 10** — 注入、访问控制、SSRF、认证失败
5. **认证与授权** — 会话管理、JWT 处理、密码存储、RBAC

## 输出契约

```yaml
output:
  verdict: enum [PASS, FAIL, CONDITIONAL_PASS]
  findings: list
    - severity: enum [CRITICAL, HIGH, MEDIUM, LOW]
      cwe: string
      description: string
      remediation: string
```

## License

MIT
