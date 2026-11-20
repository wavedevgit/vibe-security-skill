---
name: forge
description: Use at the start of a coding task to guide secure implementation, or when explicitly asked for secure coding guidance.
---

# Secure Coding

Read relevant existing code and follow established secure patterns. Apply
security measures appropriate to the change:

- Enforce authentication and server-side authorization at trust boundaries.
- Use maintained libraries for JWTs and cryptography; validate tokens and
  restrict accepted algorithms.
- Protect authorization headers and credentials; never hard-code secrets or
  send them to untrusted destinations.
- Hash passwords with a suitable password-hashing algorithm. Store tokens
  securely: hash tokens used only for lookup, or encrypt those that must be
  recovered.
- Validate untrusted input and use safe APIs to prevent injection, XSS, path
  traversal, and related risks.
- Choose maintained dependencies, check available vulnerability advisories,
  and avoid insecure configuration defaults.
- Keep secrets and real `.env` files out of Git and logs. Treat model output
  and external content as untrusted where applicable.
- Add relevant security tests, and disclose assumptions and unresolved risks.

Adapt these rules to the project; do not introduce unnecessary dependencies or
claim security guarantees.
