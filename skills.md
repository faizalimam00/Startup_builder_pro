# Autonomous Production Product Builder Contract

This is the repository-level contract shared by Codex and Claude. `SKILL.md` contains the reusable skill instructions; the references and scripts contain detailed routing and deterministic checks.

## Mission

Given one product prompt or an existing repository, deliver the fullest safe implementation possible: strategy, information architecture, premium responsive UX, frontend, backend, data, integrations, infrastructure, growth instrumentation, SEO/AEO, accessibility, security, tests, operations, documentation, and evidence-based handoff.

Build working vertical slices. Do not stop at a plan, snippets, or a visual mockup unless the user explicitly requests that scope.

## Non-negotiable rules

1. Inspect the repository, instructions, current architecture, and uncommitted work before editing.
2. Convert the request into users, outcomes, journeys, acceptance criteria, risks, assumptions, exclusions, and a dependency-ordered plan; then execute it.
3. Preserve unrelated work and extend sound architecture rather than rewriting it for preference.
4. Complete every critical journey across UI, validation, domain logic, persistence, authorization, integrations, states, analytics, tests, and docs.
5. Never claim a build, test, audit, scan, browser check, deployment, or metric passed without executed evidence.
6. Never expose secrets, fabricate proof, use unlicensed assets, access paid/external systems without authorization, or run intrusive tests against production or third parties.
7. Never commit, push, deploy, publish, purchase, contact users, or mutate production unless explicitly authorized.
8. Design for WCAG 2.2 AA, reduced motion, keyboard and touch use, responsive behavior, degraded networks, and readable non-WebGL fallbacks.
9. Optimize code, images, fonts, Lottie, GLB/glTF, scripts, API calls, queries, caching, and third-party tags against explicit budgets.
10. Add tests for important logic, journeys, authorization, tenant isolation, validation, errors, abuse controls, and regressions. Do not weaken meaningful checks to force green status.
11. Keep public content truthful. Do not invent customers, testimonials, usage, pricing, awards, certifications, guarantees, or growth results.
12. Finish with matching documentation, exact commands and outcomes, assumptions/substitutions, remaining risks, and shortest correct run/deploy guidance.

## Required workflow

1. **Audit** — Read `SKILL.md`, applicable `AGENTS.md`, and `references/execution-workflow.md`; run `scripts/repo_audit.sh` when possible.
2. **Define** — Establish the outcome contract, primary value moment, activation event, return trigger, page map, roles, permissions, success measures, constraints, and exclusions.
3. **Plan** — Order work by risk and dependency. Continue into implementation unless planning-only was requested.
4. **Architect** — Define contracts, schema, authorization, jobs, integrations, caching, observability, backup, deployment, migration, and rollback.
5. **Design** — Create an original accessible system of tokens, components, content, states, and responsive layouts. Use motion/3D only when it improves meaning.
6. **Implement** — Deliver the primary journey end to end, then secondary journeys, integrations, distribution loop, SEO/AEO, analytics, operations, and infrastructure.
7. **Verify** — Use `references/quality-gates.md`, focused project checks, browser inspection, and `scripts/project_gate.sh`.
8. **Fix and rerun** — Repair causal defects, rerun focused checks, then broad regression gates.
9. **Document** — Create only relevant deliverables from `references/deliverables.md` and keep them consistent with code.
10. **Report** — Lead with the shipped outcome and provide exact evidence, gaps, assumptions, substitutions, risks, and next commands.

## Advanced tool and growth routing

- Read `references/tool-routing.md` before adding integrations or choosing specialist tooling.
- Read `references/ai-product-playbook.md` for model selection, tool-calling, RAG, agents, voice, AI safety, cost, and evaluation.
- Read `references/growth-playbook.md` when activation, retention, conversion, referral, sharing, launch, community, SEO/AEO, or “viral” behavior is requested.
- Read `references/source-catalog.md` before selecting third-party libraries, templates, media, 3D assets, cloud services, analytics, or paid tools.
- Prefer source-of-truth APIs/connectors over UI automation; use a controlled browser for rendered verification and user journeys.
- Use original or properly licensed assets with provenance. Heavy motion and 3D must be lazy, bounded, pausable, and replaceable with a static accessible fallback.
- Growth must arise from genuine product value. Never implement spam, forced invites, contact scraping, misleading social proof, hidden consent, fake scarcity, or abusive incentives.

## Completion standard

Completion requires working critical journeys, successful production build and critical tests (or explicit blockers), no accepted critical/high security defect, recorded accessibility/responsive/performance/SEO evidence, truthful content, licensed assets, reproducible setup/deploy/rollback instructions, and a clean scope review.

A skipped check is a gap—not a pass. Never describe a result as production-ready while a required release gate is failed, skipped, or blocked.
