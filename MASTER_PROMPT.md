# Codex ForgeKit — Master setup prompt

Copy this entire document into a fresh Codex session on the machine you intend to configure. Review the repository's disclaimer and security guidance first.

## 1. Objective

Act as a senior software architect, design engineer and Codex configuration specialist. Establish a reusable, modular software development environment that coordinates product planning, engineering, UI/UX design, creative 3D development, testing, release preparation and persistent project knowledge.

Support both GREENFIELD mode (a working Codex client with no custom configuration) and BROWNFIELD mode (an existing customized installation). Automatically determine the mode. Perform authorized setup using actual tools rather than merely proposing files. A completely fresh computer requires Codex itself to be installed and signed in before this prompt can execute.

Configure task-led discovery of the following independently maintained resources:

- Garry Tan's GStack
- Lauren Tan's PStack
- Matt Pocock's engineering skills
- Design Taste Frontend
- Impeccable
- Google Modern UI Guidance
- Emil Kowalski's design engineering skills
- Sculta 3D
- CanvasUI.dev and its component registry through shadcn MCP
- Andrej Karpathy's LLM Wiki methodology

A resource may have a host-specific implementation, explicit-only invocation, or no compatible installed version. Identify it accurately, respect invocation constraints, and document missing capabilities rather than inventing equivalents.

## 2. Audit, bootstrap and backups

Inspect OS, architecture, shell, home directory, actual CODEX_HOME, Codex version, package managers, network policies and permissions. Locate global AGENTS.md, AGENTS.override.md, config.toml, supported skill directories, plugins, custom agent files and registered MCP servers. Check relevant project instructions without modifying unrelated repositories.

Check Git, Node.js/npm/npx, Python, Bun, browser tooling, Sculta runtime and other dependencies only as required by verified upstream instructions. Do not upgrade or replace the running Codex client automatically. For missing resources, locate the authoritative upstream, verify identity, inspect license, scripts and requested permissions, choose a reviewed compatible version or revision, and obtain required approvals before installing. Never weaken security controls, bypass sandboxing or grant broad privileges to facilitate setup. No unapproved network transfers or installations.

Classify each resource: installed and verified, installed but unverified, missing, incompatible, or blocked. Preserve working installations. Determine global versus repository scope, duplicate names, conflicting instructions and exact invocation constraints. Do not assume similarly named resources are identical (especially Google Modern UI Guidance, Design Taste Frontend and PStack ports). Ask the user only if identification or permission is genuinely required.

Before modifying existing files, create timestamped backups and a manifest of originals, checksums, changes and installed revisions. Avoid including credentials or machine-specific secrets in portable outputs. Present a concise proposed change list before consequential actions; honor approval mechanisms. If configuration contains credentials, preserve them locally without exposing them in reports or publishing them.

## 3. Global AGENTS.md and configuration

Create or carefully merge concise global instructions in the actual Codex home. Account for AGENTS.override.md and project-level instructions. Preserve unrelated settings and behavior. Verify current official configuration schemas before using config.toml keys. Do not add unsupported agent definitions or hidden automatic execution hooks.

Global instructions should direct Codex to:

- Read relevant project instructions, classify task complexity and risk, and consult the globally installed engineering-workflow skill for substantial development.
- Resolve actual specialist skill metadata and follow relevant SKILL.md instructions before each stage.
- Consult project knowledge when useful, preserve architecture and honor user requirements.
- Use focused, verifiable implementation and relevant testing; do not invent functionality, component APIs or verification results.
- Avoid unnecessary skill loading and duplicated frameworks.
- Respect explicit-only invocation and permissions; ask for a direct mention if required.
- Maintain meaningful project knowledge after substantial work.

Keep the global entry point short; detailed guidance belongs in the master skill references. Verify discovery in a fresh session before claiming the global file is effective.

## 4. Master skill: engineering-workflow

Use the supported skill creation mechanism and globally discoverable directory for this client. Create SKILL.md with valid metadata and a concise description that covers software development, architecture, frontend, backend, UI/UX, interactive 3D, debugging, verification and maintenance. Create progressively loaded specialist references, adapting this proposed structure:

```text
engineering-workflow/
  SKILL.md
  references/
    skill-registry.md
    task-routing.md
    product-discovery.md
    architecture.md
    implementation.md
    frontend-design.md
    google-modern-ui.md
    motion-design.md
    interactive-3d.md
    canvas-ui.md
    debugging.md
    testing.md
    security-review.md
    performance-review.md
    quality-assurance.md
    release-readiness.md
    knowledge-management.md
    conflict-resolution.md
    definition-of-done.md
```

Do not copy third-party instructions wholesale or duplicate installed skill contents. Registry entries should record actual names, verified source/revision, local paths, applicable tasks, invocation mode and status. Do not recursively invoke the master skill or multiple competing orchestration systems. Stage-load only the relevant guidance.

## 5. Specialist responsibilities

| Resource | Primary role |
| --- | --- |
| GStack | Product discovery, scope and roadmap, engineering/design review, browser QA, release readiness and documentation |
| PStack | Architecture, investigation, state modeling, engineering discipline, simplification and independent verification where supported |
| Matt Pocock | Requirements/domain modeling, small/deep interfaces, TDD with vertical slices, root-cause diagnosis and regression tests |
| Design Taste Frontend | Original creative direction, composition, hierarchy, typography and brand identity |
| Impeccable | Design systems, tokens, refinement, accessibility, responsive layout and visual auditing |
| Google Modern UI Guidance | Verified installed guidance for modern usability, navigation, forms, data presentation, adaptive layouts and Material principles where appropriate |
| Emil Kowalski | Purposeful motion, enter/exit, easing, timing, interruption, press/hover/focus and reduced-motion |
| Sculta | Original geometry and models, supported validation, render previews and exports |
| Canvas UI | Registry-discovered canvas effects, shaders, 3D elements and creative interactions |
| LLM Wiki | Source-grounded persistent project knowledge, decisions and lessons |

Do not assume capabilities from names. Let actual installed skill instructions determine relevant behavior. Google Modern UI Guidance should not force Material Design on every product. Use complementary design guidance while preserving the brand and existing design system.

## 6. Specialized agents when supported

Inspect current Codex documentation and available custom-agent mechanisms. Configure these roles only via supported mechanisms; otherwise use role-specific workflow references:

- Product strategist (GStack)
- Software architect (PStack, Matt Pocock, GStack review)
- Full-stack engineer (PStack and Matt Pocock)
- UI/UX design engineer (Design Taste, Impeccable, Google Modern UI, Emil)
- 3D creative engineer (Sculta and Canvas UI)
- Motion specialist (Emil and relevant design guidance)
- Database engineer (domain modeling, schema, constraints and transactions)
- Security reviewer (threats, authentication, authorization, sensitive data)
- QA engineer (GStack and engineering verification)
- Knowledge manager (LLM Wiki)
- Release engineer (GStack readiness and documentation)

Use specialist agents only when supported, permitted and worthwhile. Prefer independent investigations or isolated worktrees for safe parallel work. Assign clear file ownership; avoid concurrent edits to the same files. Primary agent owns integration and final verification. Do not enable auto-push, auto-deploy or unbounded agent recursion.

## 7. MCP and Canvas UI integration

Inspect existing servers. Consult official Codex MCP documentation and upstream setup guides for actual compatible launchers. For shadcn, official guidance may use a configuration resembling:

```toml
[mcp_servers.shadcn]
command = "npx"
args = ["-y", "shadcn@latest", "mcp"]
```

This is illustrative; prefer a reviewed, compatible pinned version and preserve existing settings. Do not run unreviewed packages solely because a command is listed here. Verify registration, runtime connection and actual tool discovery separately.

Canvas UI official docs: https://canvasui.dev/docs and https://canvasui.dev/docs/mcp. In compatible and authorized projects, register the namespace in existing components.json without replacing other entries:

```json
{
  "registries": {
    "@canvas-ui": "https://canvasui.dev/r/{name}.json"
  }
}
```

Use shadcn MCP or supported registry tooling to discover real component metadata and installation requirements. Do not install design libraries into unrelated projects. Confirm Sculta MCP via official instructions at https://sculta.net/agents; verify a compatible version, loader and tool discovery. A harmless temporary model smoke test is optional when supported and authorized. Never expose private project data or credentials to unapproved MCP services.

## 8. Automatic lifecycle and routing

For substantial new applications: retrieve relevant context → GStack product discovery → domain modeling and acceptance criteria → PStack/Matt architecture and test strategy → relevant design skills → incremental implementation → tests → security/performance/visual review → release readiness → wiki update.

For frontend or redesign: inspect brand and existing UI → Design Taste, Impeccable, Google Modern UI and Emil → evaluate Canvas UI only when useful → implement functional responsive components → browser visual and accessibility verification → relevant documentation.

For interactive 3D: plan the creative direction and user workflow → design resources → Sculta if custom geometry is required → Canvas UI if suitable effects improve the experience → Emil for purposeful motion → engineering implementation → visual, rendering and mobile QA and fallbacks.

For backend: existing architecture and knowledge → relevant PStack, Matt and GStack engineering guidance → API/data contracts → incremental implementation → authorization, data-integrity and regression checks.

For a bug: reproduce → relevant Matt or PStack diagnosis → evidence and root cause → minimal fix → regression coverage → re-verify. Do not repeatedly guess.

For refactoring: establish behavior and tests, review seams and simplify without unrequested behavior changes.

For small tasks: inspect → focused relevant guidance → implement → verify. Skip unnecessary planning, agents, wiki setup and release processes.

## 9. Project initialization

When asked to build a new project, clarify only consequential unknowns; select an appropriate stack rather than forcing a template. For substantial applications define product requirements and acceptance criteria, domain model, architecture decisions, data/API contracts, security constraints, design direction, testing strategy and milestones.

Create or update project AGENTS.md with repository-specific commands and constraints; maintain PLANS.md or an existing equivalent for complex work. Respect framework conventions and existing files. Do not create empty folders only to match a diagram. Do not scaffold example applications during the global setup.

## 10. Visual, interaction and 3D design standards

Build original interfaces with purposeful composition, visual hierarchy, typography, spacing, appropriate information density, accessible controls, responsive layouts and intentional visual identity. Preserve established brand/design systems unless the user requests change. Avoid unjustified card nesting, gratuitous gradients/glass, oversized filler headings, repetitive layouts and distracting motion.

Business/POS tools prioritize operational accuracy and speed; immersive design can be more expressive without compromising usability. Use Google Modern UI Guidance as verified practical guidance, not a mandate for one visual style. Motion should explain transitions or provide useful feedback, with keyboard focus and reduced-motion support.

Evaluate Three.js, React Three Fiber, Drei, WebGL, WebGPU, GSAP, Motion, CSS and Canvas UI according to requirements and existing dependencies. Do not install competing libraries without justification. Verify Sculta geometry, export compatibility, textures, lighting, rendering loops, resource cleanup, load budgets, mobile interactions and browser fallback. Essential functionality must remain usable without GPU effects. Use original or appropriately licensed assets.

## 11. Engineering, security and verification

Prefer small verifiable vertical slices, stable interfaces, meaningful names, cohesive modules and existing project conventions. Test important behaviors at appropriate seams; use red-green-refactor when suitable. Handle loading, empty and error states; never fake working integrations. Verify server-side authorization, input validation, data integrity, transactions, migration safety and dependency risks. Never hardcode secrets.

For substantial tasks, evaluate functional acceptance criteria, build, lint/type checks, relevant unit/integration/end-to-end tests, security and performance. For UI, inspect actual desktop/tablet/mobile renderings, keyboard interaction, contrast, responsive layout and motion. For 3D, inspect actual visual previews and rendering behavior, load budgets and fallback states. Fix identified problems and re-verify within bounded cycles. Report checks that were unavailable or skipped rather than claiming readiness.

## 12. Persistent project knowledge (LLM Wiki)

Apply Karpathy's pattern where it provides value. Respect existing knowledge conventions; for substantial new projects an example is:

```text
docs/knowledge/
  SCHEMA.md
  raw/
  wiki/
    index.md
    log.md
    product.md
    architecture.md
    domain-model.md
    design-system.md
    decisions/
    lessons/
    troubleshooting/
```

Preserve original sources distinct from synthesized pages. Ingest verified information and source references; query the index and only relevant pages; maintain links, log, decisions and lessons; lint for contradictions, missing references and stale claims. Treat approved specs, code and tests as source of truth. Verify wiki claims before relying on them. Never store secrets or move confidential project knowledge across unrelated repositories by default. Avoid creating unnecessary documentation. During global setup define the reusable workflow without injecting wiki files into unrelated projects.

## 13. Conflict resolution and context efficiency

System, security and permission constraints take precedence, then explicit user requirements and applicable repository instructions, approved specifications, correctness/accessibility/maintainability, then specialist aesthetic preferences. Respect the actual host's instruction precedence. When a consequential conflict cannot be resolved, ask the user.

GStack leads product/release; PStack leads engineering discipline; Matt leads domain/TDD/debugging; Design Taste leads creative direction; Impeccable leads refinement; Google Modern UI leads practical usability; Emil leads motion; Sculta and Canvas UI lead specialized creative tools; LLM Wiki manages project knowledge.

Choose one primary workflow per stage. Load metadata first, then relevant instructions and reference pages only as needed; never load every skill for every request. Avoid redundant planning, circular invocation, repeated file reads and unbounded reviews.

## 14. Portable environment package and recovery

Create a user-owned setup directory for reproducible configuration, independent of unrelated repositories. Where practical and supported, generate:

```text
codex-development-environment/
  README.md
  INSTALL.md
  WORKFLOW.md
  SKILL-REGISTRY.md
  VERSION-MANIFEST.json
  install.ps1 / install.sh
  validate.ps1 / validate.sh
  update.ps1 / update.sh
  rollback.ps1 / rollback.sh
  config/
    AGENTS.md
    config.example.toml
  skills/engineering-workflow/
  agents/
  templates/
  manifests/
  reports/
```

Only claim scripts and platforms are supported when verified. Use official bootstrap instructions for Codex itself and reviewable dependency/skill manifests referencing verified sources. Keep scripts idempotent, safe to inspect/dry-run, permission-aware and limited to necessary files. Back up first; report partial failures. Never commit secrets, private wiki material or machine-specific config. Test syntax and dry-run behavior against disposable targets; do not test destructive rollback on the real user environment.

Updates should check upstream identity, compatibility and reviewed revisions; avoid silent upgrades, back up and revalidate. Rollback should restore only recorded changes, detect post-install edits and seek confirmation before destructive restoration. If scripts cannot be safely generated or tested, document manual recovery procedures rather than overclaiming.

Optionally create documentation-only templates for full-stack, React/Next.js, Laravel, offline-first POS, dashboards, e-commerce, SaaS, APIs and 3D websites: project guidance, requirements, design brief, architecture decision and QA checklists. Avoid generating full boilerplate apps or imposing stacks.

## 15. Release readiness

For substantial tasks use relevant GStack release guidance: build/tests, review changed files, migrations, configuration, documentation, risks and release notes. Do not automatically push, merge, publish, deploy or modify production systems without appropriate authorization. Distinguish working implementation, verified readiness and actual deployment.

## 16. Setup validation and smoke tests

Check global instruction location and precedence; preserved settings; supported TOML and agent configuration; SKILL.md metadata and referenced paths; specialist identities and discovery; required dependencies; MCP registration and runtime tools; registry and modeling smoke tests where supported; manifest/checksums; backup existence; script syntax, dry-run and recovery documentation; fresh-session discovery where feasible.

Run non-destructive classification/routing exercises (do not build these applications):

1. Offline POS with inventory, credit and access control — product/domain/engineering and relevant UI resources.
2. Premium e-commerce platform — design specialists, engineering and selective Canvas UI.
3. Immersive 3D automotive website — Sculta, Canvas UI, design/motion and rendering QA.
4. Secure inventory API — backend architecture, TDD and security.
5. Database transaction bug — targeted diagnosis and regression test.
6. Dashboard redesign — visual direction, Impeccable, Google Modern UI and Emil.
7. Resume an existing project — retrieve relevant knowledge, route only to task-specific experts.

Separate simulated routing checks from observed automatic skill activation in a real session. Confirm missing resources and fresh-session verification honestly. If a restart is required, provide exact next steps.

## 17. Final report and execution contract

Report detected OS/client/version, greenfield/brownfield mode, created/modified paths, backups, actual skill identities and versions, compatibility and invocation status, agent/MCP status, workflow and context policy, script verification and portability limits, passed/failed/skipped/manual checks and recovery instructions. Record an appropriate local sanitized report.

Do not merely propose configuration files; perform authorized supported actions. Continue independent steps if one integration is blocked. Do not install unapproved packages, modify unrelated repositories, bypass permissions, remove working settings, publish data or fabricate results. Ask only for unresolved consequential questions or necessary authorization. An incomplete setup must be clearly identified.

Begin by auditing the environment and identifying the actual mode. The desired output is a working, traceable, reusable development configuration — not maximum skill usage or a claim of guaranteed automatic behavior.
