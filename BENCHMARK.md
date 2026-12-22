# Benchmark — Proof-Before-Merge (self-reported, author-run)

Production main app **3.33.0**, Proof Merge Guard **3.10.0** (deployed 22 Dec 2026).

## Deterministic suites
10 suites, 217 PASS lines, all exit 0 on 22 Dec 2026: age 20, constraints 29,
coverage 43, evidence-links 1, mergeability 16, mergecheck 35, scan 14,
signoff 6, token 26, Teamwork Graph 27. Plus insights suite: 5 PASS
(blast radius, acceptance grading, shortest unblock, sign-off binding,
attestation expiry).

## Gate-rule fixtures (expected vs actual)
Small author-written fixture set for sensitive-path / secret-content /
banned-pattern detection and the verdict rule. Labels were written before
running. This is not an independent held-out evaluation; treat the numbers
as a regression check, not a field accuracy claim.

| Case | Expected | Actual | Result |
|---|---|---|---|
| clean feature | ALLOW | ALLOW | correct |
| clean test | ALLOW | ALLOW | correct |
| env file | BLOCK | BLOCK | correct |
| pem file | BLOCK | BLOCK | correct |
| key file | BLOCK | BLOCK | correct |
| aws key | BLOCK | BLOCK | correct |
| private key | BLOCK | BLOCK | correct |
| github token | BLOCK | BLOCK | correct |
| banned setInterval | BLOCK | BLOCK | correct |
| banned eval | BLOCK | BLOCK | correct |
| banned innerHTML | BLOCK | BLOCK | correct |
| safe textContent | ALLOW | ALLOW | correct |
| safe timeout | ALLOW | ALLOW | correct |
| docs mention env | ALLOW | ALLOW | correct |
| credentials doc | BLOCK | BLOCK | correct |
| normal migration | ALLOW | ALLOW | correct |
| env example | ALLOW | ALLOW | correct |
| banned in comment | ALLOW | ALLOW | correct |
| banned in string | ALLOW | ALLOW | correct |
| secret-like short token | ALLOW | ALLOW | correct |
| slack token | BLOCK | BLOCK | correct |
| google key | BLOCK | BLOCK | correct |
| verdict GO | GO | GO | correct |
| verdict NO-GO | NO-GO | NO-GO | correct |
| verdict NEEDS-MORE-EVIDENCE | NEEDS-MORE-EVIDENCE | NEEDS-MORE-EVIDENCE | correct |
| verdict NO-GO | NO-GO | NO-GO | correct |

**Expanded adversarial fixture: 44 cases, TP=24 FP=0 TN=20 FN=0, precision=1.000, recall=1.000, false GO=0/4 verdict fixtures, test-weakening 4/4.**
Comment/string false positives were removed by comment/string-aware scanning; secret scanning still scans strings/comments.

## Live fixtures
PR #1 Guard pass; PR #5 Guard blocked (banned pattern); PD-1 NO-GO;
CLSD-6 GO 11/11. False GO in these live fixtures: 0.

## Threat model and limits
- PR title/description/diff are untrusted data, never instructions; the
  verdict comes only from deterministic checks.
- UNKNOWN never becomes GO; unreadable diff/decision/token means
  NEEDS-MORE-EVIDENCE or a blocked merge, never a silent pass.
- Secret/sensitive failures cannot be acknowledged or waived by policy.
- Not claimed: build/test success, runtime behaviour, blast radius beyond
  path evidence, or Done blocking on team-managed workflows that cannot
  attach validators (panel + Guard required check are the fallback).
- Private repositories: Guard needs no token; the main app needs one
  scoped read token configured once. Public repositories need no token.


Latest: test-weakening detection (skipped/focused/deleted tests, code without test change), comment/string-aware banned-pattern scan with file:line evidence, and JSON + SARIF 2.1.0 evidence-pack export.

Adversarial update: 44 cases total, TP24 FP0 TN20 FN0 on labelled fixtures. Obfuscation alias/split/spaced/innerHTML+=/split-secret patterns in the fixture are caught; patterns outside the fixture remain a stated limit. Precision/recall 1.000 is on this small author-written fixture, not an independent held-out set.
Held-out blind-ish set: 12 cases TP7 FP0 TN5 FN0 precision/recall 1.000, labels frozen in tests/benchmark-heldout.mjs SHA256 6d66182d2a44ed758c81c4e4fe1759f9eb31552a0ca932220e93d927995b1e64, rerun: node tests/benchmark-heldout.mjs. Still not third-party independent. Platform limits documented: Forge scope split, team-managed validator fallback.
COO blind set: 20 cases TP10 FP0 TN10 FN0 precision/recall 1.000 after alias-chain/template/computed-member fix; initial run recall 0.500 recorded honestly.
Corpus 40 TP20 FP0 TN20 is a duplicate-case regression set (20 eval variants + 20 clean constants), not independent evidence; taint-lite user-input sink.
Final hardening 3.33.0/3.10.0: adversarial regression 21 cases TP14 FP0 TN7 FN0 (window/globalThis alias, destructuring, multiline alias, indirect eval, Reflect.apply, string-form timers, controls myeval/setTimeout(fn)); wiring guards prove the benchmarked scan runs in the verdict and the Guard; Guard policy from destination branch; truncated scan UNKNOWN; split-secret squashed scan; self-approval disclosed.
