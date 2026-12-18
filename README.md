# Codex ForgeKit

**One prompt. A coordinated development workflow.**

Codex ForgeKit is an independent, community-oriented educational project that helps you configure OpenAI Codex into a reusable development environment. It brings together product planning, software engineering, UI/UX design, creative 3D development, testing and persistent project knowledge through task-based skill selection.

> [!IMPORTANT]
> This repository contains a master configuration prompt and documentation, not a tested installer or bundled third-party skills. It is an experimental starting point. Review every proposed system change before authorizing it. Use it at your own risk; see [Disclaimer](DISCLAIMER.md).

## Start here

1. Install and sign in to [Codex](https://developers.openai.com/codex/) using the official instructions for your operating system.
2. Open [MASTER_PROMPT.md](MASTER_PROMPT.md) and copy the entire prompt into a fresh Codex session on the machine you want to configure.
3. Have Codex audit the environment, identify missing resources, propose changes and create backups.
4. Review the proposed third-party installations and configuration changes. Approve only those you trust.
5. Allow Codex to carry out supported configuration steps and generate a validation report.
6. Restart Codex if necessary and verify discovery of the master workflow, skills and MCP servers in a fresh session.
7. Start a real development task and check which resources were actually consulted.

No need to manually create a global `AGENTS.md` first. Existing configuration should be merged, not replaced. For a completely fresh computer, install Codex before running the prompt; the prompt may subsequently generate a reusable setup package.

## Why ForgeKit?

A large collection of skills is not automatically a coherent workflow. ForgeKit gives Codex a framework for selecting the right expertise at the right moment, avoiding duplicated planning, unnecessary context loading and unrelated tools.

- **Greenfield and brownfield:** start from a clean Codex configuration or improve an existing one.
- **Specialist routing:** choose relevant resources by task, risk and development stage.
- **Design and engineering together:** deliberate visual direction, maintainable implementation and practical verification.
- **Creative experiences:** selectively integrate custom 3D assets, canvas effects and motion.
- **Persistent project knowledge:** source-grounded decisions and lessons that survive individual sessions.
- **Safe configuration management:** inventories, backups, reviewable changes and truthful validation reports.

## The proposed skill stack

| Resource | Intended role |
| --- | --- |
| Garry Tan's GStack | Product discovery, planning, reviews, QA and release readiness |
| Lauren Tan's PStack | Engineering discipline, architecture, state modeling and verification |
| Matt Pocock's skills | Domain modeling, TDD, modular architecture and diagnosis |
| Design Taste Frontend | Original visual direction and composition |
| Impeccable | UI refinement, design systems and accessibility |
| Google Modern UI Guidance | Modern usability and interface conventions; exact installed resource must be verified |
| Emil Kowalski's skills | Motion, interaction and component craftsmanship |
| Sculta | Custom 3D geometry, modeling and inspection |
| Canvas UI | GPU-powered effects and creative interactive components |
| Andrej Karpathy's LLM Wiki | Persistent, source-grounded project knowledge |

All are independently maintained resources; availability and capabilities vary by version, host and installed edition. ForgeKit does not redistribute them. See [Third-party resources](THIRD_PARTY.md) for attribution and source verification.

## How the proposed workflow fits together

```mermaid
flowchart TD
    A[Your development request] --> B[Global AGENTS.md]
    B --> C[Engineering workflow skill]
    C --> D[Classify task and retrieve relevant knowledge]
    D --> E{Select relevant specialists}
    E --> F[Product and architecture]
    E --> G[Frontend and motion]
    E --> H[3D and creative effects]
    E --> I[Backend and debugging]
    F --> J[Incremental implementation]
    G --> J
    H --> J
    I --> J
    J --> K[Relevant tests and visual QA]
    K --> L[Release readiness and knowledge update]
```

Skills are selected according to need, not all loaded at once. Explicit-only invocation requirements, repository guidance and permissions remain in effect.

## What the prompt asks Codex to create

```text
$CODEX_HOME/
  AGENTS.md
  config.toml
  ...existing configuration

<supported global skills directory>/
  engineering-workflow/
    SKILL.md
    references/
      skill-registry.md
      task-routing.md
      frontend-design.md
      interactive-3d.md
      quality-assurance.md
      knowledge-management.md
      ...other relevant references

<user-owned setup directory>/
  manifests/
  reports/
  templates/
  installer and validation scripts (where supported)
  backup and recovery instructions
```

Paths are examples, not hardcoded locations. Custom agent profiles, scripts and MCP integrations depend on verified host support. The generated local environment is not part of this repository and must not be published with secrets, machine-specific data or third-party assets.

## Example requests after setup

```text
Build an offline-first point-of-sale application with inventory,
customer credit, role-based access control and accurate reports.
```

```text
Design an immersive automotive product website with original 3D assets,
responsive interactions and accessible fallback experiences.
```

```text
Investigate this database transaction failure, reproduce the bug,
implement the smallest correct fix and add a regression test.
```

```text
Redesign this application using its existing brand system, improve
accessibility, and inspect the final interface on desktop and mobile.
```

## Compatibility and limitations

- A working Codex client is required to execute the prompt. Installing Codex itself on a completely fresh machine is a separate initial step.
- Global settings apply to the client and home directory that loads them. Remote or cloud sandboxes may not share local skills or MCP configuration.
- Automatic skill selection is agent-guided and not deterministic. Use explicit skill mentions when necessary and permitted.
- Some resources were originally written for other agent hosts; a supported port or manual adaptation may be needed.
- Network restrictions, credentials, version changes, permissions and package availability may prevent steps from running.
- MCP servers execute third-party code. Inspect package provenance, pin reviewed versions where possible and grant only necessary permissions.
- No tested installer, supported-platform matrix, security audit, or guaranteed production-readiness claim is provided by this repository.

## Verification checklist

After setup, verify in a fresh Codex session:

- [ ] Global instructions load without unintentionally overriding existing preferences.
- [ ] The master workflow skill is discoverable and relevant specialist skills can be resolved.
- [ ] MCP servers connect, expose expected tools and use only authorized access.
- [ ] Canvas UI registry discovery works in a compatible test project.
- [ ] Sculta tool discovery and a harmless modeling smoke test work, if available.
- [ ] A frontend task routes to relevant design skills and a backend task does not unnecessarily load them.
- [ ] Backup and rollback procedures are documented and verified in a disposable environment.
- [ ] Unavailable, skipped or simulated checks are clearly identified.

See [Security](SECURITY.md) before running or sharing generated setup scripts.

## Repository files

| File | Purpose |
| --- | --- |
| [MASTER_PROMPT.md](MASTER_PROMPT.md) | Complete setup prompt for fresh or existing Codex installations |
| [DESCRIPTION.md](DESCRIPTION.md) | Suggested GitHub name, description and topics |
| [DISCLAIMER.md](DISCLAIMER.md) | Educational-use notice, assumptions of risk and limitations |
| [THIRD_PARTY.md](THIRD_PARTY.md) | Credits, source verification and license boundaries |
| [LICENSE.md](LICENSE.md) | MIT license for original repository material |
| [SECURITY.md](SECURITY.md) | Safe usage and vulnerability reporting |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contribution guidelines |

## Contributing

Suggestions, compatibility findings and carefully scoped improvements are welcome. Please include reproduction details, never upload credentials or private configuration, and distinguish tested changes from proposed ones. See [Contributing](CONTRIBUTING.md).

## License and disclaimer

Original repository materials are offered under the [MIT License](LICENSE.md). This project is published for educational and experimental purposes; MIT does not restrict commercial use. Third-party materials remain subject to their own terms. Use and configuration decisions are your responsibility; see the separate [Disclaimer](DISCLAIMER.md).

Codex ForgeKit is an independent, unofficial project. It is not affiliated with, endorsed by, or sponsored by OpenAI, Google, or the named third-party creators.

Maintained by [@inanakofi](https://github.com/inanakofi).
