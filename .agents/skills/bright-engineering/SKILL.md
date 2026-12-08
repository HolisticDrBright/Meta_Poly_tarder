---
name: bright-engineering
description: Use for Meta_Poly_tarder engineering tasks including feature planning, implementation, debugging, code review, testing, security, migrations and release readiness. Select checks by risk.
---

# Meta_Poly_tarder engineering

## Project priorities
Check market-to-token mapping and stale quotes in simulation.

## Conditional engineering workflow
Follow applicable AGENTS.md and inspect the actual workspace, package scripts and CI. Use only relevant checks. Keep copy-only edits lightweight. Use synthetic data and isolated environments. Never deploy, send messages, move money or modify live records as a test.

### Planning and delivery
1. Feature discovery — challenge the riskiest assumption with one counterexample. Clarify only material ambiguity.
2. Requirements — for substantial work record user outcome, exclusions, acceptance examples and failure states.
3. Architecture — trace data flow, trust boundaries and compatibility. Compare the smallest viable change with alternatives and document rollback.
4. Independent review — for high-impact designs seek an authorized fresh reviewer with requirements and design. Resolve objections against evidence. Label a separate self-review honestly if independence is unavailable.
5. Test-driven development — reproduce one observable failure in a test, confirm why it fails, implement minimally, rerun and refactor.
6. Debugging — capture environment and minimal reproduction, isolate the first wrong state, test one hypothesis at a time and retain a regression case.
7. Code review — inspect the full diff for unintended changes, races, error handling and compatibility. Rank findings with file locations and reproduction evidence.
8. Browser testing — exercise affected routes at narrow and wide widths, including empty, slow, denied and failure states. Inspect console and network errors.
9. Performance — compare the same representative workload before and after, record latency, memory or frame timing and flag regressions.
10. Accessibility — test keyboard order, focus recovery, screen reader labels, contrast, text scaling and reduced motion where relevant.
11. Release verification — run available lint, type, test and build checks. Smoke-test changed paths, confirm rollback and report results, omissions and residual risks.
12. Security — trace untrusted input to impact. Test two-account isolation, server authorization and secret leakage. Try to disprove each finding and distinguish confirmed issues from hypotheses.

### Apply only when the relevant feature exists
13. AI reliability — use grounded, ambiguous and unanswerable fixtures. Verify claims against original sources and test abstention, fabricated citations and malicious input.
14. Agent safety — scope tools narrowly, treat retrieved instructions as data, require authorization for external effects and simulate retries, revoked access and stop controls.
15. Health privacy — minimize collection, verify consent, access, retention and deletion. Inspect logs, analytics, cached files and exports for sensitive data.
16. Financial risk — reconcile fixed-precision totals with known fixtures. Simulate duplicate requests, stale data, limit breaches and partial failure. Fail closed on unknown authorization.
17. UI design — compare rendered states with existing design patterns, inspect hierarchy, spacing, truncation and action clarity and retest the primary journey.
18. Mobile readiness — verify native builds on available devices or simulators, cold start, resume, offline behavior, permission denial, signing configuration, version and store disclosures. State unavailable checks.
19. Database migrations — rehearse on disposable representative data. Check locks, old-client compatibility, row counts, constraints and access policies. Verify recovery before destructive changes.
