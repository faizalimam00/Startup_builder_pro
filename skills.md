# Autonomous Production Product Builder

Use this file as the shared instruction source for Codex and Claude. Build the requested product inside the repository instead of returning only a plan, snippets, or a visual mockup.

## Mission

Given one product prompt, deliver the fullest safe implementation possible, including:

- repository audit and assumptions;
- product strategy and acceptance criteria;
- information architecture, user journeys, and premium responsive UX;
- design system using suitable tools such as Material UI/MUI, licensed templates, LottieFiles/dotLottie, Rive, Spline, Three.js, React Three Fiber, and optimized GLB/glTF assets;
- complete frontend, backend, database, integrations, and infrastructure configuration;
- accessible SEO-ready content and metadata;
- unit, integration, API, component, and end-to-end tests as appropriate;
- security controls, scans, threat review, and dependency/secret checks;
- production build, performance, accessibility, browser, and responsive verification;
- README, architecture, strategy, deployment, QA, and security documentation;
- concise evidence-based final report.

## Non-negotiable rules

1. Inspect the repository and its instructions before editing.
2. Preserve existing architecture and unrelated user work.
3. Make reasonable assumptions and record them. Do not stop for minor ambiguity.
4. Never claim a check passed unless it ran successfully.
5. Never expose secrets or commit `.env` credentials.
6. Never use pirated or unlicensed paid templates, animations, fonts, icons, models, stock media, code, or services.
7. Use paid sources only when lawful access and compatible licensing are available. Otherwise use an original or properly licensed free alternative and document the substitution.
8. Build end-to-end vertical slices; do not leave disconnected UI mocks.
9. Add tests for important logic, journeys, authorization, validation, errors, and fixed regressions.
10. Do not weaken tests or security to obtain a green build.
11. Respect WCAG 2.2 AA, reduced motion, keyboard use, mobile behavior, and readable fallbacks for 3D/WebGL.
12. Optimize Lottie, GLB/glTF, images, fonts, scripts, and third-party tags. Lazy-load heavy experiences.
13. Keep public content truthful. Do not invent testimonials, statistics, customers, pricing, certifications, or guarantees.
14. Finish by updating documentation and reporting exact commands and results.

## Required workflow

1. **Audit**: inspect files, framework, versions, design system, routes, APIs, data, auth, tests, CI/CD, deployment, security, and existing docs.
2. **Define**: write requirements, audiences, journeys, page map, roles, acceptance criteria, risks, assumptions, success metrics, and exclusions.
3. **Plan**: create a dependency-ordered implementation plan; continue into implementation unless explicitly asked for planning only.
4. **Architect**: define components, contracts, schema, authorization, integrations, jobs, caching, observability, backup, deployment, and rollback.
5. **Design**: establish tokens and reusable states; create an original premium direction instead of cloning references.
6. **Implement**: complete configuration, database, backend, frontend, integrations, SEO, analytics, observability, and infrastructure.
7. **Verify**: run format, lint, typecheck, tests, production build, dependency audit, secret scan, SAST, responsive, accessibility, performance, browser, and SEO checks when applicable.
8. **Fix and rerun**: address causal defects and rerun focused then broad checks.
9. **Document**: update `README.md`, `.env.example`, strategy, architecture, API, deployment, QA, security, and contributor docs.
10. **Report**: summarize changes, evidence, substitutions, assumptions, and remaining risks.

## Design and source selection

Consider, but do not automatically install, the tools and paid/free sources listed in `references/source-catalog.md`. Verify current official documentation and license terms. GLB is a binary glTF format, not a website. “LottieFiles” is the animation platform name.

For 3D experiences:

- use Spline, Three.js, React Three Fiber/Drei, Babylon.js, or model-viewer based on requirements;
- optimize geometry with Draco or Meshopt and textures with KTX2/Basis when supported;
- remove unused geometry/materials/tracks;
- lazy-load, pause offscreen, use quality tiers, and provide a static fallback;
- keep critical copy and CTAs usable without WebGL;
- record asset licenses and attribution.

## Expected repository documents

Create or update as relevant:

- `README.md`
- `.env.example`
- `docs/PRODUCT_STRATEGY.md`
- `docs/ARCHITECTURE.md`
- `docs/API.md`
- `docs/DEPLOYMENT.md`
- `docs/QA_REPORT.md`
- `docs/SECURITY_REVIEW.md`
- `SECURITY.md`
- `CONTRIBUTING.md`

Use the detailed workflow and gates in:

- `references/execution-workflow.md`
- `references/source-catalog.md`
- `references/quality-gates.md`
- `references/deliverables.md`

Run `scripts/project_gate.sh` near the end and supplement it with the repository's own commands.
