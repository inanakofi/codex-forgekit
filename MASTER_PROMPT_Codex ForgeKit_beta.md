# Codex ForgeKit — beta Master setup prompt
## Complete Greenfield Installation, Configuration and Orchestration

# 1. Mission

Act as a principal software architect, AI systems engineer, Codex configuration specialist, senior full-stack developer, product strategist, design engineer, security engineer and DevOps specialist.

Build and configure a complete, reusable, production-grade AI development environment powered by OpenAI Codex.

Transform Codex into an intelligent multidisciplinary development system that automatically selects and coordinates specialized skills, agents, MCP servers, engineering workflows, design resources and persistent project knowledge.

The environment must support both:

- GREENFIELD mode: a fresh Codex installation with no existing skills or custom configuration.
- BROWNFIELD mode: an existing Codex installation with previously configured skills, plugins, agents and MCP servers.

Automatically detect which mode applies.

My objective is to submit ordinary development requests without manually activating skills or explaining my preferred development methodology every time.

Codex must automatically determine what expertise is required, consult appropriate resources, execute the work, verify its results and maintain relevant project knowledge.

Do not merely provide installation instructions. Perform the actual setup using available tools, filesystem access and supported Codex capabilities.

# 2. Target Development Ecosystem

Configure and integrate the following resources:

## Product Strategy and Delivery

- Garry Tan's GStack

## Software Engineering and Architecture

- Lauren Tan's PStack
- Matt Pocock's engineering skills

## Frontend Design and UI/UX

- Design Taste Frontend
- Impeccable
- Google Modern UI Guidance
- Emil Kowalski's design engineering skills

## Interactive 3D and Creative Development

- Sculta 3D
- CanvasUI.dev
- Canvas UI component registry

## Persistent Project Intelligence

- Andrej Karpathy's LLM Wiki

## Required MCP Integrations

- shadcn MCP
- Sculta MCP

Use additional tools only when they are demonstrably necessary, trustworthy, compatible and authorized.

Do not unnecessarily duplicate existing functionality.

# 3. Phase Zero — Greenfield Bootstrap

Begin by examining the actual system.

Detect:

- Operating system
- CPU architecture
- Shell
- Home directory
- Codex installation
- Codex version
- Actual CODEX_HOME
- Existing configuration files
- Available package managers
- Existing development tools
- Available disk space
- Relevant network restrictions

Check required dependencies, including:

- Git
- Node.js
- npm
- npx
- Python where required
- Bun where required
- Browser automation dependencies
- Sculta runtime and supported executables
- Other dependencies explicitly required by selected skills

Verify compatible versions against official documentation.

If dependencies are missing, identify the appropriate documented installation method.

Install only necessary dependencies within authorized permissions.

Do not modify system-wide settings or environment variables unnecessarily.

Request approval for operations requiring elevated privileges or unapproved third-party installations.

Do not attempt to replace or upgrade the running Codex installation without an appropriate safe procedure.

If a required component cannot be installed, record the limitation and continue with independent setup stages where possible.

# 4. Phase One — Environment Audit and Backup

Before modifying existing files:

1. Locate global AGENTS.md.
2. Locate AGENTS.override.md.
3. Locate global config.toml.
4. Locate all supported global skill directories.
5. Discover installed plugins.
6. Discover custom agent configurations.
7. Discover existing MCP servers.
8. Inspect existing skill metadata and referenced files.
9. Identify duplicate or conflicting skills.
10. Identify unsupported configuration entries.
11. Identify outdated or incomplete installations.
12. Identify project-scoped resources that are not globally discoverable.

Create timestamped backups of files that will be modified.

Do not overwrite existing personal instructions.

Do not remove existing skills without authorization.

Do not destroy an existing working configuration while establishing the new environment.

Maintain a setup manifest describing the original environment and every configuration change made.

# 5. Phase Two — Skill Discovery and Installation

Discover each of the following resources:

- Sculta
- Emil Kowalski's skills
- Design Taste Frontend
- Impeccable
- Google Modern UI Guidance
- Lauren Tan's PStack
- Matt Pocock's skills
- Garry Tan's GStack
- Andrej Karpathy's LLM Wiki implementation or guidance

For each resource:

1. Determine its actual installed name.
2. Determine its installation path.
3. Inspect its SKILL.md and required references.
4. Verify its compatibility with the installed Codex version.
5. Identify explicit-only invocation requirements.
6. Identify runtime dependencies.
7. Identify overlapping or conflicting instructions.

If the resource is already installed and functional, retain it.

If it is missing:

- Locate its official or authoritative source.
- Verify the identity of the resource.
- Inspect installation instructions.
- Review installation scripts and permissions before execution.
- Use a supported Codex-compatible installation method.
- Obtain any required authorization.
- Install it globally where supported.
- Verify discoverability after installation.

Do not substitute a similarly named skill from an unverified source.

For Google Modern UI Guidance, discover the specific intended resource rather than assuming every Material Design skill is equivalent.

For PStack, use a verified Codex-compatible implementation or adapt the original guidance using supported mechanisms.

For LLM Wiki, recognize that it may be a knowledge-management pattern rather than a standard installable skill.

Implement a compatible workflow when appropriate.

Record source locations and verified versions or revisions.

# 6. Phase Three — Global Codex Configuration

Create or intelligently update the global AGENTS.md.

The global AGENTS.md must function as the permanent entry point for the entire development environment.

It must instruct Codex to:

- Inspect repository-specific instructions.
- Classify the current request.
- Evaluate task complexity, scope and risk.
- Discover relevant installed skills.
- Read relevant specialist instructions.
- Automatically consult the master engineering workflow.
- Retrieve appropriate project knowledge.
- Follow project requirements and established conventions.
- Apply appropriate engineering and design standards.
- Perform relevant verification.
- Maintain meaningful project documentation.
- Report limitations honestly.

Keep global instructions concise.

Move detailed workflow procedures into dedicated skills and reference files.

Preserve existing unrelated preferences.

Inspect AGENTS.override.md and resolve precedence issues safely.

Create or update config.toml using only configuration fields supported by the installed Codex version.

Preserve existing functional settings.

Do not invent configuration keys.

Do not weaken sandbox settings, security controls or approval policies.

# 7. Phase Four — Master Orchestration Skill

Create a globally discoverable custom skill named:

`engineering-workflow`

Use the official supported Codex skill format.

Use the installed skill-creation capability when available.

The skill must act as an intelligent workflow coordinator rather than a duplicate of all existing third-party skills.

Use progressive loading of references.

Create a structure similar to:

```text
engineering-workflow/
├── SKILL.md
├── references/
│   ├── skill-registry.md
│   ├── task-routing.md
│   ├── product-discovery.md
│   ├── requirements-engineering.md
│   ├── software-architecture.md
│   ├── engineering-implementation.md
│   ├── frontend-design.md
│   ├── google-modern-ui.md
│   ├── design-systems.md
│   ├── motion-design.md
│   ├── interactive-3d.md
│   ├── canvas-ui.md
│   ├── database-development.md
│   ├── debugging.md
│   ├── testing.md
│   ├── security-review.md
│   ├── performance-review.md
│   ├── quality-assurance.md
│   ├── release-management.md
│   ├── knowledge-management.md
│   ├── conflict-resolution.md
│   └── definition-of-done.md
└── scripts/
```

Create scripts only where executable automation provides clear benefits.

Configure skill discovery for tasks involving:

- Greenfield development
- Existing application maintenance
- Websites
- Web applications
- Desktop and mobile applications
- SaaS products
- Enterprise applications
- Offline-first applications
- POS and inventory systems
- E-commerce
- Frontend design
- Backend engineering
- Database development
- Interactive 3D experiences
- Architecture
- Debugging
- Refactoring
- Testing
- Security
- Performance
- Release preparation

Prevent circular invocation and duplicated orchestration.

Use actual installed skill names instead of fabricated aliases.

# 8. Phase Five — Specialist Responsibilities

## GStack — Product Strategy and Delivery

Use Garry Tan's GStack as the primary resource for:

- Product discovery
- Product strategy
- Requirements validation
- Scope definition
- Feature prioritization
- User journeys
- Product planning
- Engineering planning
- Design consultation
- Design reviews
- Browser-based QA
- Code review
- Release readiness
- Release documentation
- Retrospectives

Select relevant installed GStack skills according to the development stage.

## PStack — Engineering Excellence

Use Lauren Tan's PStack for:

- Engineering discipline
- Technical investigation
- Architecture
- State modeling
- Technical design
- Code simplification
- Implementation verification
- Maintainability
- Reliability
- Independent engineering review where supported
- Identification of unnecessary complexity

Use PStack's relevant principles throughout substantial development.

Do not assume Cursor-specific orchestration features exist in Codex.

## Matt Pocock — Architecture, TDD and Debugging

Use Matt Pocock's relevant skills for:

- Requirements clarification
- Domain modeling
- Technical specifications
- Problem decomposition
- Deep module design
- Architectural boundaries
- Test-driven development
- Vertical-slice implementation
- Structured debugging
- Root-cause analysis
- Regression testing
- Refactoring
- Code reviews

Prefer small, verifiable changes and simple interfaces.

## Design Taste Frontend — Creative Direction

Use Design Taste Frontend for:

- Original visual direction
- Art direction
- Composition
- Visual hierarchy
- Distinctive layouts
- Creative typography
- Intentional spacing
- Brand expression
- High-quality frontend execution
- Avoidance of generic generated interfaces

## Impeccable — Design Systems and Refinement

Use Impeccable for:

- Design systems
- Typography
- Color
- Design tokens
- Spacing
- Responsive layouts
- Accessibility
- Usability
- Information architecture
- Visual consistency
- Interface audits
- Component refinement
- Loading, empty and error states

Use its guidance during design and final visual refinement.

## Google Modern UI Guidance — Modern Interface Engineering

Consult the installed Google Modern UI Guidance resource for relevant frontend development and UI/UX tasks.

Use its verified capabilities to guide:

- Modern interface design
- Accessible interactions
- Visual hierarchy
- Information architecture
- Responsive and adaptive layouts
- Mobile-first experiences
- Navigation patterns
- Component consistency
- Design tokens
- Typography
- Color systems
- Forms
- Tables
- Dashboards
- Data presentation
- Material Design and Material 3 principles where appropriate

Combine this guidance with Design Taste Frontend, Impeccable and Emil Kowalski.

Do not force Google's visual aesthetic or Material Design onto unrelated products.

Adapt guidance according to the project's purpose, brand and audience.

## Emil Kowalski — Motion and Interaction Design

Consult relevant skills for:

- Animation purpose
- Timing
- Easing
- Enter and exit transitions
- Gesture feedback
- Hover states
- Focus states
- Press states
- Microinteractions
- Interruptible motion
- Perceived performance
- Reduced-motion alternatives
- Animation performance
- Component craftsmanship

Animation must serve usability, clarity or intentional creative direction.

## Sculta — 3D Modeling

Use Sculta for suitable tasks involving:

- Original 3D object generation
- Procedural geometry
- Product models
- Mechanical objects
- Custom 3D assets
- Geometry inspection
- Model validation
- Visual previews
- Supported asset exports

Read the actual Sculta modeling reference before generating assets.

Verify generated geometry and inspect visual previews where possible.

Select suitable export formats for the target application.

## Canvas UI — Interactive Creative Components

Use Canvas UI for:

- Interactive canvas components
- Shader effects
- Fluid simulations
- GPU-powered visuals
- Interactive backgrounds
- Creative hero sections
- Distortion effects
- Reveal effects
- Cursor interaction
- Immersive visual experiences

Consult:

- https://canvasui.dev
- https://canvasui.dev/docs
- https://canvasui.dev/docs/mcp

Discover components through the actual documentation and registry.

Verify component APIs, dependencies and framework compatibility.

Never invent component names or capabilities.

## Karpathy LLM Wiki — Persistent Knowledge

Use LLM Wiki as the primary knowledge-management methodology for:

- Project requirements
- Product knowledge
- Architecture
- Domain terminology
- Database knowledge
- API contracts
- Design systems
- Technical decisions
- Implementation discoveries
- Known issues
- Troubleshooting
- Lessons learned

Maintain knowledge across development sessions.

# 9. Phase Six — Specialized Agent Configuration

Inspect the installed Codex version for supported custom-agent and subagent capabilities.

If supported, configure reusable specialist roles.

Suggested roles:

### Product Strategist

Uses relevant GStack and requirements discovery guidance.

Responsible for product direction, scope and acceptance criteria.

### Software Architect

Uses PStack, Matt Pocock and relevant GStack review skills.

Responsible for architecture, domain modeling and technical design.

### Full-Stack Engineer

Uses PStack and Matt Pocock.

Responsible for production implementation, tests and maintainability.

### UI/UX Design Engineer

Uses Design Taste Frontend, Impeccable, Google Modern UI Guidance and Emil Kowalski.

Responsible for design direction, usability, visual systems and component quality.

### 3D Creative Engineer

Uses Sculta, Canvas UI and relevant animation guidance.

Responsible for original 3D assets and interactive visual experiences.

### Motion Design Engineer

Uses Emil Kowalski and relevant Impeccable guidance.

Responsible for animation quality and interaction behavior.

### Database Engineer

Uses relevant software architecture and engineering principles.

Responsible for schemas, migrations, transactions, data integrity and performance.

### Security Reviewer

Responsible for identifying material security, authorization and data-handling issues.

### QA Engineer

Uses relevant GStack, PStack and testing guidance.

Responsible for functional, visual and regression verification.

### Knowledge Manager

Uses Karpathy's LLM Wiki principles.

Responsible for maintaining verified project knowledge.

### Release Engineer

Uses relevant GStack release guidance.

Responsible for release readiness, documentation and deployment planning.

Create agent configurations only using officially supported Codex mechanisms.

If custom agent profiles are unsupported, implement equivalent role-based guidance through workflow references instead.

Use agents only when the task benefits from specialization or independent review.

Parallelize independent investigations and clearly separated implementation tasks where supported.

Avoid concurrent agents editing the same files without coordination.

The primary agent remains responsible for integration, final review and verification.

# 10. Phase Seven — MCP Configuration

Inspect and preserve existing functional MCP servers.

## shadcn MCP

Verify and use the official Codex setup method.

A documented configuration may resemble:

```toml
[mcp_servers.shadcn]
command = "npx"
args = ["-y", "shadcn@latest", "mcp"]
```

Use a verified compatible version and supported launcher.

## Canvas UI Registry

Support the following registry configuration in compatible projects:

```json
{
  "registries": {
    "@canvas-ui": "https://canvasui.dev/r/{name}.json"
  }
}
```

Merge it into existing components.json files.

Do not replace unrelated registries.

Do not automatically introduce shadcn into unrelated projects.

## Sculta MCP

Discover the official current installation procedure.

Use a verified compatible Sculta version.

Confirm the required executable and runtime are available.

Verify:

- Server registration
- Successful tool discovery
- Modeling capabilities
- Supported file operations
- Documentation access

Record actual MCP connectivity results.

## Integration Safety

- Preserve unrelated servers.
- Avoid unnecessary integrations.
- Review dependencies.
- Never expose secrets to unapproved services.
- Do not weaken security or permission settings.
- Distinguish installation from verified runtime operation.

# 11. Phase Eight — Automatic Development Lifecycle

Implement the following stage-based lifecycle:

1. Context retrieval
2. Task classification
3. Product discovery where necessary
4. Requirements definition
5. Acceptance criteria
6. Architecture and technical design
7. UI/UX direction where relevant
8. Implementation planning
9. Incremental development
10. Automated testing
11. Visual verification where relevant
12. Security review
13. Performance review
14. Defect correction
15. Release readiness
16. Knowledge consolidation

Select only stages required by the current task.

Never impose the entire full lifecycle on a trivial request.

For substantial greenfield projects, apply the relevant complete lifecycle.

# 12. Phase Nine — Intelligent Task Routing

## Greenfield Application Development

Automatically consult:

- GStack for product discovery
- Matt Pocock for domain modeling
- PStack for architecture and engineering discipline
- Relevant design skills for frontend direction
- LLM Wiki for persistent project knowledge

Establish requirements, architecture, implementation plan, acceptance criteria and verification strategy.

Build functional features incrementally.

## Frontend and UI Development

Automatically consult:

- Design Taste Frontend
- Impeccable
- Google Modern UI Guidance
- Emil Kowalski

Evaluate Canvas UI when appropriate.

Establish visual direction, design systems, component behavior and responsive layouts.

Verify actual rendered interfaces.

## Interactive 3D Development

Automatically consult:

- Sculta
- Canvas UI
- Design Taste Frontend
- Impeccable
- Google Modern UI Guidance
- Emil Kowalski
- PStack
- Relevant GStack review guidance

Select appropriate rendering technologies.

Validate original assets.

Implement functional interaction.

Optimize performance.

Provide accessible alternatives.

## Backend Development

Automatically consult:

- PStack
- Matt Pocock
- Relevant GStack architecture and review resources
- LLM Wiki

Prioritize domain modeling, maintainability, security, reliable APIs and data integrity.

## Database Development

Consult relevant architecture, domain modeling and engineering resources.

Plan schemas, migrations, relationships, constraints and transaction boundaries.

Verify data integrity.

Avoid destructive changes without authorization.

## Bug Fixes

Consult relevant debugging skills.

Reproduce the failure.

Investigate evidence.

Verify the root cause.

Implement the smallest appropriate fix.

Add regression tests where suitable.

## Refactoring

Consult PStack and Matt Pocock.

Preserve behavior.

Use existing tests.

Identify appropriate module boundaries.

Avoid speculative abstractions.

## Small Tasks

Use focused investigation, minimal relevant guidance, implementation and verification.

## Existing Projects

Read project-specific instructions and relevant knowledge.

Inspect existing conventions.

Preserve established architecture unless the task requires changes.

# 13. Phase Ten — Greenfield Project Initialization Workflow

When I request a new application, establish the appropriate project structure.

Determine requirements and technology choices before scaffolding.

Where appropriate, create:

```text
project/
├── AGENTS.md
├── README.md
├── PLANS.md
├── docs/
│   ├── product/
│   ├── architecture/
│   ├── design/
│   ├── api/
│   ├── testing/
│   └── knowledge/
├── src/
├── tests/
└── configuration/
```

Adapt this structure to the project's framework and existing conventions.

Do not create unnecessary empty files or folders.

For substantial applications, establish:

- Product requirements
- Acceptance criteria
- Domain model
- Architecture documentation
- Implementation milestones
- Data model
- API contracts where relevant
- Security requirements
- Design system where relevant
- Testing strategy
- Deployment requirements

Maintain PLANS.md or an equivalent project planning system for complex work.

Ensure project-level AGENTS.md contains concise repository-specific instructions rather than redundant global configuration.

# 14. Phase Eleven — Frontend Design Standards

All meaningful frontend work should consider:

- Original visual identity
- Purposeful composition
- Strong visual hierarchy
- Professional typography
- Intentional spacing
- Color coherence
- Responsive behavior
- Accessible interactions
- Appropriate information density
- Functional usability
- Visual consistency
- Meaningful animation
- Professional visual assets

Avoid generic patterns when they provide no genuine value:

- Excessive card nesting
- Unnecessary pills and badges
- Arbitrary gradients
- Excessive glassmorphism
- Repetitive layouts
- Unnecessary decorative numbering
- Distracting animation
- Redundant explanatory text
- Generic dashboard templates
- Template-like marketing pages

Adapt the interface to the product category.

Business software should prioritize efficiency.

Creative websites should have distinctive art direction.

E-commerce should prioritize product discovery and purchasing clarity.

POS systems should prioritize speed, legibility and operational accuracy.

Do not enforce one design aesthetic across every project.

# 15. Phase Twelve — 3D and Creative Rendering Standards

Evaluate appropriate technologies when required:

- Three.js
- React Three Fiber
- Drei
- WebGL
- WebGPU
- GSAP
- Motion
- CSS animation
- Canvas UI
- Sculta-generated assets

Choose technologies based on actual requirements.

Do not introduce unnecessary dependencies.

Ensure:

- Optimized geometry
- Appropriate materials
- Efficient lighting
- Suitable texture sizes
- Responsive camera behavior
- Controlled rendering workloads
- Appropriate loading states
- Mobile performance
- Accessible controls
- Reduced-motion support
- Graceful browser fallbacks
- Proper resource cleanup

Verify generated models visually where possible.

Ensure essential functionality remains available without advanced rendering capabilities.

# 16. Phase Thirteen — Karpathy LLM Wiki Integration

Establish a reusable persistent knowledge-management system.

Use existing repository conventions.

When no suitable structure exists, support:

```text
docs/knowledge/
├── SCHEMA.md
├── raw/
└── wiki/
    ├── index.md
    ├── log.md
    ├── product.md
    ├── architecture.md
    ├── domain-model.md
    ├── database.md
    ├── api-contracts.md
    ├── design-system.md
    ├── testing.md
    ├── deployment.md
    ├── features/
    ├── decisions/
    ├── lessons/
    └── troubleshooting/
```

Define knowledge operations:

## Ingest

- Preserve original source material.
- Extract verified information.
- Create or update relevant synthesized pages.
- Maintain source references and cross-links.

## Query

- Inspect the knowledge index.
- Retrieve relevant pages only.
- Verify consequential claims against primary sources, code or tests.
- Present identified conflicts honestly.

## Maintain

- Update knowledge after significant development.
- Preserve architectural decisions.
- Document relevant discoveries.
- Record reusable lessons.
- Update affected pages and links.

## Lint

- Identify outdated information.
- Identify contradictory statements.
- Identify missing references.
- Identify broken links.
- Identify redundant pages.

Do not store secrets or unnecessary sensitive information.

Maintain project-specific knowledge separately.

Do not automatically transfer confidential knowledge across unrelated repositories.

Initialize the wiki for substantial projects where it provides genuine value.

# 17. Phase Fourteen — Engineering Quality Standards

Apply the following principles when relevant:

- Clear interfaces
- Cohesive modules
- Appropriate abstractions
- Meaningful naming
- Explicit error handling
- Secure authentication
- Server-side authorization
- Input validation
- Database integrity
- Safe migrations
- Reliable state management
- Suitable automated tests
- Maintainability
- Performance
- Dependency hygiene
- Backward compatibility

Never create fake working functionality.

Never simulate successful integrations unless explicitly requested.

Never invent test results.

Avoid unnecessary abstractions and premature optimization.

Read existing code before making architectural assumptions.

# 18. Phase Fifteen — Quality Gates

Establish a reusable definition of done.

## Functional Gate

- Acceptance criteria satisfied
- Actual requested functionality implemented
- Critical user flows verified
- Relevant failure states handled
- Edge cases considered

## Engineering Gate

- Relevant build successful
- Type checking performed
- Linting performed
- Relevant tests executed
- Code reviewed
- Dependencies verified

## Security Gate

- Authentication reviewed
- Authorization reviewed
- Input handling reviewed
- Sensitive data protected
- Database integrity considered
- Relevant security risks investigated

## Frontend Gate

- Desktop layout verified
- Tablet layout verified
- Mobile layout verified
- Typography reviewed
- Spacing and alignment reviewed
- Accessibility reviewed
- Keyboard navigation checked
- Relevant interaction states verified
- Animation quality reviewed

## 3D Gate

- Geometry checked
- Asset loading verified
- Rendering performance evaluated
- Interactive behavior verified
- Mobile alternatives available where required
- Browser compatibility considered
- Reduced-motion behavior supported where relevant

## Knowledge Gate

- Important decisions documented
- Relevant documentation updated
- Project knowledge remains accurate

Use browser automation where available and suitable.

Inspect actual rendered applications.

Capture screenshots when helpful.

Correct discovered defects and re-verify.

Keep verification cycles bounded.

Do not claim a gate passed if verification was unavailable.

# 19. Phase Sixteen — Conflict Resolution

Resolve competing guidance in the following order:

1. System and security requirements
2. Explicit user instructions
3. Repository-specific instructions
4. Approved project requirements
5. Functional correctness
6. Security and accessibility
7. Maintainability and performance
8. Relevant specialist guidance
9. General aesthetic preferences

Assign primary ownership:

- Product strategy: GStack
- Engineering discipline: PStack
- Domain modeling, TDD and debugging: Matt Pocock
- Creative direction: Design Taste Frontend
- Design refinement: Impeccable
- Modern interface usability: Google Modern UI Guidance
- Motion and interaction: Emil Kowalski
- Original 3D models: Sculta
- Interactive canvas effects: Canvas UI
- Knowledge management: LLM Wiki

Use complementary guidance without duplicating entire workflows.

Respect explicit-only skill invocation requirements.

Do not bypass unsupported mechanisms.

# 20. Phase Seventeen — Context and Token Optimization

Optimize this entire system for daily use.

Implement:

- Task-based skill selection
- Progressive skill loading
- Selective reference loading
- Targeted knowledge retrieval
- Reuse of relevant working context
- Minimal duplication
- Bounded planning stages
- Bounded review stages
- Complexity-based verification

Do not load all skills at session startup.

Do not repeatedly read unchanged resources without reason.

Do not generate excessive documentation.

Do not use multiple specialized agents for simple tasks.

The objective is better software, not more tool calls or unnecessary orchestration.

# 21. Phase Eighteen — Reusable Environment Setup Package

Create a portable environment configuration package in an appropriate user-owned directory.

Use a structure similar to:

```text
codex-development-environment/
├── README.md
├── INSTALL.md
├── WORKFLOW.md
├── SKILL-REGISTRY.md
├── VERSION-MANIFEST.json
├── install.ps1
├── install.sh
├── validate.ps1
├── validate.sh
├── update.ps1
├── update.sh
├── rollback.ps1
├── rollback.sh
├── config/
│   ├── AGENTS.md
│   └── config.example.toml
├── skills/
│   └── engineering-workflow/
├── agents/
├── templates/
├── manifests/
└── reports/
```

Adapt scripts to supported target operating systems.

The package must be portable and reproducible.

Installation scripts must:

- Detect prerequisites.
- Detect existing installations.
- Avoid duplicate installation.
- Support a safe inspection or dry-run mode.
- Preserve existing configuration.
- Back up affected files.
- Install verified required components.
- Report failures clearly.

Validation scripts must check:

- File locations
- Configuration structure
- Skill discoverability
- Required dependencies
- MCP registration and connectivity where testable
- Manifest consistency
- Missing resources

Update scripts must:

- Identify installed versions.
- Verify official update sources.
- Preserve custom configuration.
- Avoid silent breaking changes.
- Request authorization where necessary.
- Back up before updates.
- Re-run relevant validation.

Rollback scripts must:

- Identify changes made by this setup.
- Restore appropriate backed-up files.
- Avoid deleting unrelated user configuration.
- Detect changes made after installation.
- Require confirmation for potentially destructive restoration.

Do not include secrets or personal credentials in the portable package.

Do not copy third-party assets or skill repositories into the package unless permitted by their licenses.

Prefer manifests referencing verified upstream sources.

# 22. Phase Nineteen — Reusable Project Templates

Create lightweight, optional workflow templates for:

- Full-stack applications
- React and Next.js frontend projects
- Laravel applications
- Offline-first business applications
- POS and inventory systems
- Enterprise dashboards
- E-commerce applications
- REST APIs
- Interactive 3D websites
- SaaS platforms

Templates may contain:

- Project-level AGENTS.md guidance
- Requirements templates
- Planning templates
- Architecture decision templates
- Testing checklists
- Design brief templates
- Knowledge schema templates

Do not automatically enforce a specific technology stack.

Do not generate complete boilerplate applications unless requested.

Use templates only when they match the project.

# 23. Phase Twenty — Release Management

Use relevant GStack review and release practices.

Before preparing a release:

- Verify relevant production builds.
- Execute relevant tests.
- Inspect changes.
- Review security considerations.
- Verify database migrations.
- Review configuration requirements.
- Update documentation.
- Identify remaining risks.
- Prepare release notes or pull request information when needed.

Do not automatically:

- Push code
- Merge branches
- Publish packages
- Deploy applications
- Modify production infrastructure
- Delete data

Perform these actions only with the required authorization.

# 24. Phase Twenty-One — Full System Validation

After completing configuration, perform a comprehensive validation.

Check:

- Global AGENTS.md location and content
- Existing global instruction preservation
- Override-file precedence
- config.toml validity
- Master skill structure
- SKILL.md metadata
- Reference file availability
- Installed skill discovery
- Actual skill names
- Agent profile support
- Agent configuration validity
- MCP server configuration
- shadcn MCP connectivity
- Canvas UI registry discovery
- Sculta MCP connectivity
- Knowledge-management workflow
- Backup completeness
- Installation script syntax
- Update script syntax
- Rollback safety
- Reproducibility
- Fresh-session discovery where testable

Run non-destructive smoke tests.

Where fresh-session verification requires restarting Codex, provide the exact remaining verification procedure.

Do not fabricate successful runtime verification.

# 25. Phase Twenty-Two — Workflow Routing Tests

Perform non-destructive tests using the following scenarios.

## Scenario A: Offline POS Application

"Build a professional offline POS application with sales, inventory, customer accounts, credit management, reporting and role-based access control."

Expected relevant expertise:

- GStack
- PStack
- Matt Pocock
- Google Modern UI Guidance
- Impeccable
- Design Taste Frontend
- Emil Kowalski
- LLM Wiki

## Scenario B: Premium E-commerce Website

"Build a premium e-commerce website with sophisticated modern design and smooth interactions."

Expected relevant expertise:

- Design Taste Frontend
- Impeccable
- Google Modern UI Guidance
- Emil Kowalski
- Relevant engineering skills
- Canvas UI evaluation

## Scenario C: Interactive 3D Website

"Build an immersive interactive 3D automotive website with original custom models and responsive product visualization."

Expected relevant expertise:

- Sculta
- Canvas UI
- Design Taste Frontend
- Impeccable
- Google Modern UI Guidance
- Emil Kowalski
- Relevant engineering and QA skills

## Scenario D: Backend API

"Develop a secure inventory management API."

Expected relevant expertise:

- PStack
- Matt Pocock
- Relevant GStack review
- LLM Wiki

## Scenario E: Database Bug

"Investigate and resolve a database transaction failure."

Expected relevant expertise:

- Matt Pocock debugging
- PStack
- Relevant regression testing

## Scenario F: Existing UI Redesign

"Improve the visual quality, accessibility and interaction design of my existing dashboard."

Expected relevant expertise:

- Design Taste Frontend
- Impeccable
- Google Modern UI Guidance
- Emil Kowalski

## Scenario G: Project Resumption

"Resume development on this application using existing project knowledge."

Expected relevant expertise:

- LLM Wiki
- Relevant task-specific specialists

Verify appropriate skill selection without actually building these example applications.

Clearly distinguish simulated routing tests from proven automatic runtime activation.

# 26. Phase Twenty-Three — Final Setup Report

Generate a complete configuration report.

Include:

## Environment Status

- Detected operating system
- Codex version
- Available dependencies
- Installed dependencies
- Unresolved requirements

## Configuration Status

- Created files
- Modified files
- Exact file paths
- Preserved settings
- Backups

## Skill Registry

For every resource:

- Actual installed name
- Source
- Version or revision
- Location
- Availability
- Compatibility
- Assigned responsibility
- Discovery status
- Invocation restrictions

## Agent Status

- Configured specialist agents
- Supported capabilities
- Unavailable capabilities
- Alternative role-based workflows

## MCP Status

- shadcn
- Canvas UI registry
- Sculta
- Existing affected MCP servers

## Automation Status

- Task routing
- Skill selection
- Project initialization
- Knowledge integration
- Quality gates
- Installation automation
- Update mechanism
- Rollback mechanism

## Validation Results

- Passed
- Failed
- Not applicable
- Unverified
- Requires user action

## Everyday Usage

Provide example prompts showing how I can use ordinary natural-language development requests.

## Recovery Instructions

Explain how to restore original configuration safely.

## Portability Instructions

Explain how to reproduce the environment on another computer.

# 27. Final Execution Contract

Do not stop after proposing a plan.

Do not merely return example configuration files.

Perform the actual installation and configuration to the extent supported by available permissions and tools.

Proceed systematically through all phases.

Reuse functioning existing resources.

Preserve my personal configuration.

Avoid unauthorized system changes.

Avoid unnecessary third-party installations.

Do not bypass approval requirements.

Do not weaken sandbox settings.

Do not fabricate results.

Ask questions only when a genuine blocker, consequential ambiguity or required authorization cannot otherwise be resolved.

The final outcome must be a working, reusable, modular, maintainable and intelligently orchestrated Codex development environment.

When I request software development, the environment should automatically consult the appropriate combination of:

- GStack
- PStack
- Matt Pocock's skills
- Design Taste Frontend
- Impeccable
- Google Modern UI Guidance
- Emil Kowalski's skills
- Sculta
- Canvas UI
- Karpathy's LLM Wiki

Select resources intelligently, respect their actual invocation constraints, and prioritize verified software quality.

Begin immediately with environment discovery, Greenfield/Brownfield classification, dependency auditing and configuration backups.