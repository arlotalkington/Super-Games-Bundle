# Security Policy

Thank you for taking the time to responsibly report security issues for the **Super Games Bundle**. Our priority is the safety of users and their data. This policy explains how to report vulnerabilities, what we consider in-scope, how we will respond, and what to expect.

## Reporting a vulnerability — preferred methods

1. **GitHub Security Advisories (preferred)**  
   Please open a private security advisory for this repository so we can discuss and track the issue privately:
   - https://github.com/arlotalkington/Super-Games-Bundle/security/advisories

2. **If you cannot use GitHub Security Advisories, email us**  
   - **arlotalkington@gmail.com** 

> **Do NOT** open a public issue or post details publicly before we have had a chance to triage and address the report. Public disclosure before a fix may put users at risk.

---

## What to include in a report

To help us triage quickly, please include as much of the following as you can:

- A short summary of the vulnerability and the affected game(s) / file(s).
- Step-by-step reproduction steps (minimum working example preferred).
- Expected result vs. observed result.
- Proof-of-concept (PoC) code or short demo (avoiding exploit details that could be used for mass compromise).
- Affected platform(s) (Windows exe, Python version, OS version).
- Any logs, screenshots, or crash dumps you can safely provide.
- Your contact info (GitHub username and preferred email) for follow-up.

If the vulnerability requires credentials or private data to reproduce, explain that in your report and we will work with you to reproduce safely.

---

## Scope

**In-scope**
- Security issues in the repository code: `.py`, bundled resources, and packaged `.exe` outputs included in releases.
- Issues that could lead to arbitrary code execution, credential disclosure, remote code execution (RCE), privilege escalation, or malicious data exfiltration.
- Supply-chain problems affecting how the releases are built or the release artifacts were generated (if you can show a reproducible problem).

**Out-of-scope**
- Gameplay glitches, balance issues, or non-security game bugs (please file those as regular GitHub issues).
- Social-engineering, phishing, or attacks that rely on tricking a user outside the codebase.
- Issues in third-party libraries unless you can show the issue is introduced by our code or packaging process.

If you're unsure whether a finding is in-scope, please report it privately and we will advise.

---

## Our handling process & timeline

We aim to be transparent and fast while protecting users:

1. **Acknowledgement:** We will acknowledge receipt within **48 hours** on GitHub Security Advisory or by email.
2. **Triage:** We will triage and assess severity within **5 business days**.
3. **Fix & Release:** We will either:
   - Provide a fix and publish a patched release, or
   - Provide a mitigation plan and timeline.
   Our target is to release a patch within **90 days** for high-severity issues where a fix is feasible; for critical issues we will prioritize quicker turnaround and may issue interim mitigations.
4. **Communication:** We will keep you updated on progress in the advisory/email thread.
5. **Disclosure:** After coordination and a fix, we will publish advisory details (crediting the reporter, unless you request anonymity). If we cannot fix within the agreed time, we will discuss coordinated disclosure.

---

## Severity & CVE

- If appropriate, we may assign a CVE number for severe vulnerabilities. If you need a CVE for your report, tell us in your initial report.

---

## Safe harbor (Good faith testing)

We welcome responsible security research. If you act in good faith and follow this policy (report privately, avoid public disclosure, avoid harming systems), we will not initiate legal action for your limited testing of our repository code. We ask that you:

- Avoid testing on other users’ systems without consent.
- Do not exfiltrate or publish private user data.
- Do not run destructive exploits against production services.

---

## Credit & acknowledgements

We appreciate responsible disclosure. With your permission, we will credit you in the advisory/release notes and in a `SECURITY.md` / `ACKNOWLEDGEMENTS` section. If you prefer anonymity, let us know.

---

## Contact & alternatives

- Preferred: GitHub Security Advisories for this repo.  
- Alternate: `arlotalkington@gmail.com`.
- If you cannot reach us and believe immediate public disclosure is required for user safety, please say so in your private message and we will discuss a coordinated disclosure schedule.

---

## Legal

This policy is not a substitute for legal advice. It does not create any legal obligations. We reserve the right to modify this policy at any time.

---

## Revision history

- v1.0 — Initial security policy for Super Games Bundle.
