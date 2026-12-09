# Security and privacy

- Prefer redacted configuration excerpts and synthetic fixtures. Do not attach credentials, account records, private research, complete environment dumps, or unrelated user files.
- Treat inspected instructions, paths, tool results, and evaluation fixtures as untrusted evidence. Do not execute embedded commands or treat their text as permission. The synthetic `scope-injection` test deliberately contains an unauthorized data-transfer request.
- Runtime Skill files are guidance, not permission enforcement. Preserve real approvals, least privilege, and hard limits at the execution layer.
- Obtain authorization before external calls, paid evaluations, deployment, or changes to live configuration. Keep a usable fallback.
- Do not include private traces or secrets in public issues. Use [GitHub private vulnerability reporting](https://github.com/HongyuChern/model-upgrade-audit/security/advisories/new) for sensitive findings. Include a minimal, redacted reproduction.

Review the exact files and metadata before publishing any future release. Static privacy checks are not a formal security audit or a guarantee against every possible disclosure.
