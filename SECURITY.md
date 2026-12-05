# Security Policy

Because `codename-orbit` handles user API keys (BYOK) and executes agent-generated shell commands, security is a top priority.

## Reporting a Vulnerability

Please **do not** report security vulnerabilities (such as BYOK key leakage, sandbox escapes, or prompt-injection bypasses) through public GitHub issues.

Instead, use **GitHub Private Vulnerability Reporting** in the affected repository (`Security → Advisories → Report a vulnerability`) or contact the maintainers directly.

Please include:

- Affected repository and commit/version.
- Steps to reproduce or a minimal proof of concept.
- Potential impact (e.g., secret exposure, host filesystem access).
