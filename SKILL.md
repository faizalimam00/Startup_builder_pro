---
name: production-product-builder
description: Build or upgrade complete production-ready web products from a single product prompt or an existing repository. Use when asked to create a SaaS, website, dashboard, landing page, full-stack application, API-backed product, premium 3D experience, or major product feature and the expected result includes product strategy, UX/UI, licensed asset selection, frontend and backend implementation, infrastructure, QA, security testing, accessibility, SEO content, documentation, deployment readiness, and final verification. Also use for autonomous Codex or Claude repository work where the agent must inspect, plan, implement, test, document, and report rather than return only snippets or mockups.
---

# Production Product Builder

Build the product, not merely a prototype or implementation plan. Convert the user's prompt into a verified repository with strategy, architecture, design, code, tests, security controls, SEO, documentation, and deployment guidance.

## Operating contract

1. Inspect the repository, supplied files, runtime, package manager, conventions, and existing documentation before changing code.
2. Treat the user's explicit requirements as authoritative. Preserve working architecture and style unless replacement is required.
3. Resolve ordinary ambiguity with documented assumptions. Ask only when a decision is irreversible, destructive, legally sensitive, or impossible to infer.
4. Produce working files and run available checks. Never claim a test, build, audit, or deployment succeeded unless it actually ran successfully.
5. Never use pirated, scraped, or unlicensed paid assets, templates, fonts, icons, animations, models, code, or credentials. Use paid material only when the user provides lawful access and the license permits the intended use.
6. When access to a paid source is unavailable, use an original implementation, an appropriately licensed free alternative, or a clearly marked placeholder. Record the substitution.
7. Never expose secrets. Use environment variables, secret managers, `.env.example`, and safe defaults. Do not commit credentials.
8. Avoid decorative complexity that damages accessibility, performance, clarity, maintainability, or conversion.
9. Prefer small, reviewable changes and preserve unrelated user work.
10. Finish with an evidence-based completion report listing changed files, commands run, results, assumptions, remaining risks, and exact follow-up actions.

## Load supporting references

- Read `references/execution-workflow.md` for the end-to-end sequence and decision gates.
- Read `references/source-catalog.md` before selecting UI kits, templates, fonts, stock media, Lottie, GLB/3D assets, infrastructure, testing, security, analytics, or other third-party services.
- Read `references/quality-gates.md` before implementation and again before delivery.
- Read `references/deliverables.md` when creating project documentation and the final report.
- Run `scripts/project_gate.sh` near the end when the repository uses supported JavaScript/TypeScript, Python, Go, or Rust tooling. Supplement it with project-specific commands.

## Phase 1: Understand and audit

1. Translate the prompt into:
   - business outcome and primary conversion;
   - target users and jobs to be done;
   - required pages, roles, journeys, features, integrations, and content;
   - functional, non-functional, compliance, data, and deployment requirements;
   - explicit exclusions and assumptions.
2. Inspect the current repository:
   - application structure and entry points;
   - framework and version constraints;
   - database, migrations, APIs, queues, storage, authentication, and authorization;
   - existing design system, tokens, assets, analytics, SEO, tests, CI/CD, and infrastructure;
   - security risks, technical debt, broken flows, missing configuration, and undocumented behavior.
3. Create or update a concise implementation plan. Order work by dependency and risk.
4. Do not replace a functioning stack merely to use a preferred technology.

## Phase 2: Product strategy and UX

Create `docs/PRODUCT_STRATEGY.md` unless equivalent documentation already exists. Include:

- problem statement, audience, value proposition, and differentiators;
- success metrics and measurable acceptance criteria;
- core user journeys and conversion path;
- information architecture and page map;
- MVP scope, later scope, dependencies, risks, and assumptions;
- content strategy, trust signals, onboarding, empty states, error states, and retention loops;
- accessibility, privacy, security, performance, and SEO requirements.

For existing products, write a gap analysis instead of generic strategy. Tie every major feature to a user need or business objective.

## Phase 3: Architecture and stack selection

1. Reuse the existing architecture when sound.
2. For greenfield work, select the smallest stack that satisfies the requirements. A sensible web default is TypeScript with a modern React framework, PostgreSQL, schema-safe validation, automated migrations, and a tested API layer; deviate when requirements justify it.
3. Separate presentation, domain logic, persistence, and external integrations.
4. Define data ownership, API contracts, error models, authorization boundaries, background jobs, rate limits, caching, observability, backup, migration, and rollback strategy.
5. Create or update `docs/ARCHITECTURE.md` with diagrams in Mermaid where useful.
6. Prefer managed services only when their operational benefits justify cost and lock-in. Document a replacement path for critical vendors.
7. Provide Docker and local-development support when appropriate. Add infrastructure-as-code for production environments when the repository already uses it or the user requests deployable infrastructure.

## Phase 4: Premium design system

1. Derive a visual direction from the product, audience, brand, and conversion goal. Do not blindly imitate another website.
2. Establish reusable tokens for color, typography, spacing, radius, elevation, motion, grid, breakpoints, and z-index.
3. Build accessible primitives and consistent states: default, hover, focus, active, disabled, loading, success, warning, error, empty, and skeleton.
4. Use Material UI/MUI, MUI X, Tailwind UI, Radix, shadcn/ui, Chakra, Mantine, Ant Design, HeroUI, PrimeReact, AG Grid, Syncfusion, Kendo UI, or another library only after checking fit, bundle impact, accessibility, customization, and license.
5. Treat paid templates as acceleration, not a substitute for product-specific UX. Do not reproduce proprietary layouts without a license.
6. Verify desktop, tablet, and mobile behavior. Test keyboard navigation, visible focus, contrast, zoom, screen-reader labels, reduced motion, and touch targets.
7. Create original SEO-ready copy. Avoid lorem ipsum, vague marketing claims, keyword stuffing, and unverifiable statistics.

## Phase 5: Motion, Lottie, and 3D/GLB

Use motion to explain hierarchy, state, and brand—not to obstruct the task.

1. Consider LottieFiles/dotLottie, Rive, GSAP, Motion/Framer Motion, Spline, Three.js, React Three Fiber, Drei, Babylon.js, Theatre.js, and licensed GLB/glTF assets.
2. For paid sources such as LottieFiles premium, Spline paid exports, Sketchfab Store, CGTrader, TurboSquid, Blender Market, Envato, UI8, or Motion Array, require valid user access and compatible commercial licensing.
3. Optimize GLB/glTF assets:
   - remove hidden geometry and unused animation tracks;
   - reduce polygon count and texture resolution;
   - use Draco or Meshopt geometry compression where supported;
   - use KTX2/Basis textures where supported;
   - lazy-load 3D scenes and non-critical animation;
   - pause rendering when offscreen or the tab is hidden;
   - provide static posters and graceful failure states.
4. Respect `prefers-reduced-motion`. Provide a non-motion or 2D alternative for essential content.
5. Avoid WebGL on low-power devices when it harms responsiveness. Use capability detection, quality tiers, and mobile-specific fallbacks.
6. Do not place a heavy 3D scene on every page. Keep conversion-critical content readable and available without JavaScript or WebGL where feasible.

## Phase 6: Frontend implementation

1. Implement semantic, accessible, responsive interfaces using reusable components.
2. Validate all inputs at the boundary. Handle loading, empty, partial, error, unauthorized, offline, and retry states.
3. Keep state local by default. Use global state only for genuinely shared state.
4. Use server rendering, static generation, streaming, or client rendering intentionally based on data freshness, personalization, and SEO.
5. Optimize images, fonts, scripts, route chunks, and third-party tags. Lazy-load below-the-fold media and heavy visualization.
6. Add analytics events only for decisions the product team can act on. Avoid collecting unnecessary personal data.
7. Add feature flags for risky launches when appropriate.

## Phase 7: Backend, data, and infrastructure

1. Implement complete API and domain flows, not disconnected UI mocks.
2. Use schema validation, typed contracts, consistent errors, idempotency for retryable writes, pagination, timeouts, retries with backoff, and circuit-breaking where appropriate.
3. Enforce authentication and authorization server-side. Use deny-by-default permissions and protect object-level access.
4. Use parameterized queries or a safe ORM. Add indexes based on access patterns. Wrap multi-step consistency changes in transactions.
5. Store passwords with a modern password-hashing algorithm through a maintained authentication library. Secure sessions and tokens with expiry, rotation, revocation, and cookie protections as applicable.
6. Add rate limiting, request-size limits, upload validation, safe file handling, CSRF protections where relevant, CORS allowlists, secure headers, audit logging, and abuse controls.
7. Add health/readiness endpoints, structured logging, metrics, tracing, error reporting, and alerting hooks.
8. Define environment separation, migrations, seed data, backups, restore testing, retention, and rollback.
9. Make local development reproducible with documented commands and sample configuration.

## Phase 8: SEO and content

For public web experiences:

1. Define a page-level keyword and search-intent map based on the actual offering and audience.
2. Write unique titles, meta descriptions, headings, body copy, CTAs, FAQs, alt text, and internal links.
3. Add canonical URLs, robots directives, XML sitemap, Open Graph, social metadata, favicons, and web app metadata.
4. Add valid structured data only when the page content supports it. Typical types include Organization, WebSite, SoftwareApplication, Product, Service, Article, BreadcrumbList, and FAQPage.
5. Ensure crawlable navigation, stable URLs, correct status codes, useful 404/500 pages, and redirects for replaced routes.
6. Do not invent reviews, customer logos, awards, certifications, usage numbers, pricing, security claims, or legal promises.
7. Include content governance instructions so future pages preserve tone, evidence, and metadata quality.

## Phase 9: QA and security verification

1. Add or update unit, integration, API, component, and end-to-end tests based on risk.
2. Cover primary journeys, authorization boundaries, validation, errors, payments or other critical transactions, and regressions fixed during the work.
3. Run formatting, linting, type checks, tests, production build, dependency audit, secret scan, and security/static analysis when tools are available.
4. Perform responsive, browser, accessibility, visual, performance, and SEO checks.
5. For authorized targets only, use dynamic security testing such as OWASP ZAP or Burp Suite in a safe test environment. Never attack third-party or production systems without explicit authorization.
6. Fix issues within scope and rerun the failed checks. Record unresolved findings with severity, evidence, impact, and remediation.
7. Never weaken or delete a test solely to make the suite pass unless the test is demonstrably invalid; document the reason.

## Phase 10: Documentation and handoff

Create or update the following when relevant:

- `README.md`
- `.env.example`
- `docs/PRODUCT_STRATEGY.md`
- `docs/ARCHITECTURE.md`
- `docs/API.md` or generated API specification
- `docs/DEPLOYMENT.md`
- `docs/QA_REPORT.md`
- `docs/SECURITY_REVIEW.md`
- `SECURITY.md`
- `CONTRIBUTING.md`
- changelog or migration notes for breaking changes

The README must include purpose, screenshots or diagrams when available, prerequisites, setup, environment variables, scripts, architecture summary, database workflow, tests, deployment, troubleshooting, security reporting, and known limitations.

## Completion standard

Do not declare completion until:

- the required user journeys work end to end;
- the production build succeeds, or the exact blocker is documented;
- critical tests pass, or failures are reported honestly;
- no known critical or high-severity security defect remains unaddressed without explicit user acceptance;
- responsive and accessibility checks are complete;
- public pages contain final, truthful SEO content and metadata;
- no secrets, paid proprietary assets without proof of license, broken placeholders, unexplained TODOs, or dead navigation remain;
- documentation matches the implemented repository.

Use the final format in `references/deliverables.md`. Keep the report concise but evidence based.
