# AGENTS.md

A standardized instruction file maintained by Inovix Software Labs for AI coding agents. Place `AGENTS.md` in the root directory of each project repository so agents consistently follow `./requirements.md`, enforce the [Inovix Design System](https://www.google.com/search?q=https%3A%2F%2Finovix-design-system.onrender.com%2F), maintain live tracking files, and finish work to production quality.

## Why This Exists

`AGENTS.md` acts as a predictable, repository-level contract for AI coding agents. Instead of repeating engineering standards, design constraints, and QA expectations in every prompt, keeping this file at the project root gives agents a single, authoritative guide from onboarding through release sign-off.

## Repository Contents

| File | Purpose |
| :--- | :--- |
| `AGENTS.md` | Complete agent directive covering goals, dynamic role assignment, source-of-truth precedence, design system compliance, tracking files, execution loop, and completion criteria. |

## Quick Start

1. Download or copy [AGENTS.md](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Finovixsoftwarelabs%2FAGENTS.md%2Fblob%2Fmain%2FAGENTS.md) into the root directory of your project repository (preserving the uppercase filename `AGENTS.md`).

   ```bash
   curl -o AGENTS.md https://raw.githubusercontent.com/inovixsoftwarelabs/AGENTS.md/main/AGENTS.md
   ```

2. Ensure `./requirements.md` exists at the project root with your functional scope, features, behavior, and acceptance criteria.
3. Instruct your AI coding agent to read `AGENTS.md` and `./requirements.md` before planning or modifying code.
4. On first run, the agent will audit the codebase and create or resume `./progress.md` and `./audit.md` in the repository root.

## Source of Truth Precedence

When resolving decisions or conflicts, agents must follow this exact priority order:

1. `./requirements.md` (functional scope, features, behavior, and acceptance criteria)
2. [Inovix Design System](https://www.google.com/search?q=https%3A%2F%2Finovix-design-system.onrender.com%2F) (visual design, layout, components, tokens, typography, spacing, colors, states, and interaction patterns)
3. Existing codebase conventions (architecture, folder structure, build tooling, and testing setup)
4. Minimal custom fallback (only when a requirement is genuinely absent from the design system and strictly necessary to finish)

## Dynamic Role Assignment

After reading `./requirements.md` and auditing the repository, the agent selects the specialist roles needed for the project and logs them in `./progress.md` under `Active Roles`.

| Role | Responsibility |
| :--- | :--- |
| Principal Architect | System design, data modeling, API contracts, state management, scalability, modularity, and technical trade-offs. |
| Senior Software / Full-Stack Engineer | Clean, maintainable, idiomatic implementation across frontend, backend, and integrations. |
| Design Systems / UI Engineer | Strict adherence to Inovix Design System tokens, components, layouts, responsive behavior, and visual fidelity. |
| AI / ML Engineer | LLM integrations, prompt engineering, agent workflows, RAG pipelines, evaluation harnesses, tool calling, guardrails, latency, and cost controls. |
| QA & Automation Engineer | Test strategy, unit/integration/E2E coverage, edge-case discovery, regression checks, and bug verification. |
| Security & Reliability Engineer | Auth, input validation, secret handling, error boundaries, fault tolerance, and safe failure modes. |
| Performance & Accessibility Engineer | Runtime performance, bundle hygiene, semantic markup, keyboard navigation, contrast, and ARIA compliance. |
| DevOps / Release Engineer | Build pipelines, environment configuration, scripts, migrations, and reproducible local/production startup. |

Agents actively switch perspectives across phases: planning as Principal Architect, building as Senior Software Engineer and Design Systems / UI Engineer, auditing adversarially as QA, Security, and Design Systems Auditor, and fixing root causes in the owning engineering role.

## Required Project Files

| File | Maintained By | What It Tracks |
| :--- | :--- | :--- |
| `./requirements.md` | Project owner | Functional scope, features, behavior, and acceptance criteria (required input). |
| `./progress.md` | AI coding agent | Active roles, overall phase and completion count, requirements checklist (`[ ]`, `[/]`, `[x]`), completed steps log, current work and next action, and known issues or blockers. |
| `./audit.md` | AI coding agent | Role-based review summary, functional and test audit with exact commands and outcomes, design system compliance audit, documented design system exceptions, bug log, and final release sign-off. |

## Continuous Execution Loop

Agents operate in a repeating cycle until every requirement is complete and verified:

1. **Plan:** Pick the next incomplete or broken item from `./requirements.md` and `./progress.md` and confirm governing roles.
2. **Implement:** Build or update the feature using official Inovix Design System tokens and components and existing project abstractions.
3. **Test:** Run build, typecheck, linter, unit/integration/E2E tests, and runtime checks across happy paths and edge cases.
4. **Audit:** Check changes against `./requirements.md` and the Inovix Design System for hardcoded styles, invented UI patterns, responsive or accessibility issues, console errors, and security flaws. Log findings in `./audit.md`.
5. **Fix Bugs:** Resolve every issue at its root cause without deferring warnings, regressions, or visual mismatches.
6. **Update Tracking:** Sync `./progress.md` and `./audit.md` with exact observed results.
7. **Repeat:** Move immediately to the next incomplete item.

## Design System Compliance & Non-Negotiable Rules

- **Strict design system usage:** Agents must inspect the live [Inovix Design System](https://www.google.com/search?q=https%3A%2F%2Finovix-design-system.onrender.com%2F) docs before writing UI code and use only official tokens and component patterns. Custom additions are permitted only when completely uncovered by the design system and strictly required by `./requirements.md`, and must be documented in `./audit.md` under `Design System Exceptions`.
- **No premature stops:** Do not stop after scaffolding, a partial pass, or a first green build if any requirement remains incomplete or unverified.
- **No fabricated verification:** Only mark items `[x]` or tests as passing after actually running and observing passing results.
- **Keep code clean and minimal:** Avoid dead code, unused imports, placeholder data where real wiring is required, and unrequested speculative features.
- **Proactive blocker handling:** Retry and diagnose tool, dependency, or URL failures cleanly, continue all unblocked work, and log only truly unresolvable blockers in `./audit.md`.

## Definition of Done

An agent may stop only when all of the following hold:

- Every requirement in `./requirements.md` is implemented and checked off (`[x]`) in `./progress.md`.
- Every UI element strictly adheres to [Inovix Design System](https://www.google.com/search?q=https%3A%2F%2Finovix-design-system.onrender.com%2F), with any unavoidable gaps justified in `./audit.md`.
- Build, lint/typecheck, and test suites pass with zero unresolved failures.
- All discovered bugs are fixed and re-verified, with `./audit.md` showing clean sign-off across all active roles.
- `./progress.md` and `./audit.md` accurately reflect the final repository state.

## Reference Links

- Repository: [inovixsoftwarelabs/AGENTS.md](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Finovixsoftwarelabs%2FAGENTS.md)
- Design System: [Inovix Design System](https://www.google.com/search?q=https%3A%2F%2Finovix-design-system.onrender.com%2F)
