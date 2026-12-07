# Security Research Portfolio — Zuhri

Independent security researcher focused on **web & API authorization testing** (BOLA/IDOR, vertical privilege escalation), **OIDC/SSO architecture review**, and **API surface discovery** through JavaScript bundle analysis.

- HackerOne: [@zuhrihz](https://hackerone.com/zuhrihz)
- One-page PDF version: [Zuhri-Security-Research-Portfolio.pdf](Zuhri-Security-Research-Portfolio.pdf) (in this repository)

---

# Case Study — Authorized Bug Bounty Engagement

**Researcher:** Zuhri — HackerOne: [@zuhrihz](https://hackerone.com/zuhrihz)
**Engagement:** Independent security research under a public HackerOne bug bounty program
**Target profile:** US registered-agent & legal-services platform — 99 in-scope assets (web applications, APIs, SSO infrastructure, payment tokenization), published rewards up to $5,000 for critical findings on named assets
**Date:** December 2026
**Outcome:** Full-scope assessment completed and documented; no exploitable vulnerability confirmed — every authorization boundary tested held under attack

> Target-identifying technical details are intentionally withheld in accordance with the program's disclosure policy. This case study describes methodology, scope of work, and skills demonstrated.

---

## Rules of Engagement — How I Work

- Dedicated test accounts only, named per the program's convention, with the program's mandatory identification header on **every** HTTP request
- Own accounts and own data only — never another user's information; testing stops immediately if foreign personal data is encountered
- No real-world side effects: no completed filings, no real charges (test flows stopped before final submission/payment at all times)
- No automated scanner findings submitted without a manually verified proof of concept
- All work inside the program's safe-harbor terms; no disclosure outside the program

## Work Performed

**1. Scope & policy analysis**
Parsed the full program policy into an operational rulebook: 99 in-scope assets vs. 15 exclusion patterns (exclusions take precedence over wildcards), per-asset reward caps, and program-specific rating rules (e.g., identifier-based access issues are only rated when a realistic identifier-discovery path exists).

**2. Passive reconnaissance & attack-surface mapping**
Certificate-transparency enumeration produced 859 candidate hostnames; after scope filtering, 371 were probed with a single request each (no scanning, no fuzzing) — 127 live hosts classified by function (identity, account portals, APIs, payments, workflows).

**3. Identity / SSO architecture analysis**
Mapped a multi-brand Keycloak deployment from public OIDC discovery documents alone: 144 per-brand realms on one shared IdP platform, per-client grant/PKCE configuration comparison, broker chains into an internal employee realm, and dual-realm anomalies on one brand — documented as architecture observations with a "one root cause" analysis aligned to the program's own deduplication rules.

**4. Application & API surface extraction**
Reverse-read the production JavaScript bundles of two portal generations to build complete API maps without touching live data: 100+ endpoints across two API families, a generic CRUD pattern covering 23 resource types, the payment-tokenization flow, and a co-resident admin application surface identified for separate vertical-authorization testing.

**5. Cross-account authorization (BOLA/IDOR) testing**
Two-account methodology (attacker session vs. owner session) against, among others:

- Company records (list, detail, and sub-resources) — access denied at the API level
- Payment methods — proven session-scoped; identifier parameters demonstrably ignored by the server (validated with a random-identifier control)
- Documents — proven with a **non-empty control**: uploaded a real test document to the owner account first, then confirmed the attacker session still received an empty list and was denied the object directly
- Company access/sharing rules — denied
- Admin endpoints (financial resources) sampled from a customer session — denied
- API access keys — resource not exposed to customer sessions at all

**6. Payment tokenizer review**
Analyzed the tokenizer embed SDK (postMessage origin/source discipline, iframe sandboxing) and decoded the embed JWTs minted for two accounts — confirming per-account subject binding, purpose scoping, and one-hour expiry.

## Results

- **Confirmed vulnerabilities: none.** Every tested cross-account and privilege boundary enforced authorization correctly — including the deliberately conclusive document test, where a negative result was only accepted once the target object provably existed.
- The engagement closed with a complete evidence trail: scope & rules report, host map, IdP map, two API maps, and per-test verdicts — each negative result backed by the exact request/response evidence that supports it.

## Skills Demonstrated

- Manual web/API security testing: BOLA/IDOR, vertical privilege escalation, session scoping
- OIDC / Keycloak architecture review; JWT decoding and claim analysis
- JavaScript bundle analysis for API surface discovery
- Passive reconnaissance (certificate transparency, DNS) and scope discipline at scale
- Browser DevTools network analysis for authenticated test evidence
- Security documentation: writing negative results as rigorously as findings

## Tools

curl · browser DevTools (Network) · crt.sh · JWT tooling · structured Markdown reporting

---

*Available for freelance and contract security testing engagements. Full engagement documentation exists and can be discussed under the target program's disclosure constraints.*
