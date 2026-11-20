---
name: specter
description: Use after implementing code and before the final response, or when explicitly asked for a security review; not during planning or implementation unless asked.
---

# Vibe Security

Focus on changes and relevant surrounding code; perform a broader review only
when requested. Read relevant source, configuration, dependency manifests,
lockfiles, and tests. Trace authentication and sensitive data. Check for:

- Unsafe authorization headers and missing server-side authorization.
- Custom JWT implementations and incorrect token verification.
- Outdated, unsupported, or vulnerable dependencies; verify vulnerabilities
  against available audit tools or advisories rather than assuming.
- Tokens stored in databases or logs without appropriate protection.
- Hard-coded credentials and plaintext or reversibly encrypted passwords.
- Tracked or previously committed `.env` files and other exposed secrets.
- Other relevant risks, such as injection, XSS, insecure configuration, and
  AI-specific trust boundaries.

Use targeted tests and safe checks where feasible. Don't disclose secrets,
rewrite history, perform intrusive scans, or transmit project data without
permission. Fix issues when requested; otherwise report them.

Prioritize findings and include evidence with file and line references, impact,
and remediation. Distinguish confirmed issues from suspicions, and note checks
not performed and remaining risks. Never claim the application is secure solely
because of this review.
