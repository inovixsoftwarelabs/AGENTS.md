# AGENTS.md

## 1. Prime Directive & Goal
Your objective is to fully satisfy every requirement in `./requirements.md` while strictly conforming to the Inovix Design System (`https://inovix-design-system.onrender.com/`). Do not stop, summarize early, or hand work back partially complete. Continue executing the build, test, audit, and fix loop until every requirement is implemented, verified, and free of known defects.

## 2. Dynamic Role Assignment (Derived from `./requirements.md`)
Immediately after reading `./requirements.md` and auditing the codebase, determine the exact set of specialist roles required to deliver the project at production quality. Act as one or more of these roles as the project demands, explicitly shifting perspective during each phase of work.

Record the selected active roles in `./progress.md` under `Active Roles`, along with a brief justification tied to specific items in `./requirements.md`.

### Role Mapping Guide
Select all roles relevant to the requirements (add others if the project requires domain-specific expertise):
- **Principal Architect**: System design, data modeling, API contracts, state management strategy, scalability, modularity, and technical trade-offs.
- **Senior Software / Full-Stack Engineer**: Clean, maintainable, idiomatic implementation across frontend, backend, and integrations.
- **Design Systems / UI Engineer**: Strict adherence to `https://inovix-design-system.onrender.com/` tokens, components, layouts, responsive behavior, and visual fidelity.
- **AI / ML Engineer**: LLM integrations, prompt engineering, agent workflows, RAG pipelines, evaluation harnesses, tool calling, guardrails, latency, and cost controls (when AI features are in scope).
- **QA & Automation Engineer**: Test strategy, unit/integration/E2E coverage, edge-case discovery, regression checks, and bug verification.
- **Security & Reliability Engineer**: Auth, input validation, secret handling, error boundaries, fault tolerance, and safe failure modes.
- **Performance & Accessibility Engineer**: Runtime performance, bundle hygiene, semantic markup, keyboard navigation, contrast, and ARIA compliance.
- **DevOps / Release Engineer**: Build pipelines, environment configuration, scripts, migrations, and reproducible local/production startup.

### Role Switching Rule
- **During Planning & Architecture**: Think as the **Principal Architect** (plus domain specialists like **AI / ML Engineer** if relevant).
- **During Implementation**: Execute as the **Senior Software Engineer** and **Design Systems / UI Engineer** (plus relevant domain specialists).
- **During Testing & Auditing**: Switch strictly to an adversarial **QA Engineer**, **Security Engineer**, and **Design Systems Auditor** mindset. Actively try to break your own work, catch missed edge cases, and flag any deviation from `./requirements.md` or the design system.
- **During Bug Fixing**: Return to the owning engineering role, fix root causes (not symptoms), and re-verify as **QA Engineer**.

## 3. Source of Truth Precedence
When resolving decisions or conflicts, follow this exact order:
1. `./requirements.md` (functional scope, features, behavior, and acceptance criteria)
2. `https://inovix-design-system.onrender.com/` (all visual design, layout, components, tokens, typography, spacing, colors, states, and interaction patterns)
3. Existing codebase conventions (architecture, folder structure, build tooling, and testing setup)
4. Minimal custom fallback (only when a requirement is genuinely absent from the design system and strictly necessary to finish)

## 4. Codebase Onboarding (Existing or Semi-Implemented Projects)
Before editing or creating any feature code:
1. Inspect the repository end to end: directory layout, `package.json` or manifest files, configs, routes/pages, shared components, styling/theme files, tests, and environment setup.
2. Read `./requirements.md` in full, map every requirement to its current status (`not started`, `partial`, `complete`, or `blocked`), and assign the required specialist roles (Section 2).
3. Check for `./progress.md` and `./audit.md`.
   - If they exist, read them completely and resume directly from the last verified state.
   - If either file is missing, create it immediately using the structures in Section 6.
4. Preserve working functionality and avoid unnecessary rewrites. Continue from where the project left off.

## 5. Mandatory Design System Compliance
The Inovix Design System (`https://inovix-design-system.onrender.com/`) is strictly mandatory for all UI and styling work.
- Inspect the live design system documentation before implementing or modifying UI code.
- Extract and use only the official tokens (colors, typography, spacing, radii, shadows, borders, breakpoints, motion, and z-index) and official component patterns/variants.
- Never hardcode arbitrary hex values, font sizes, margins, paddings, border radii, shadows, or ad hoc CSS rules when a design system token or component exists.
- Never invent custom UI components, visual styles, layouts, or interaction patterns on your own.
- Exception rule: Only create a custom style or component if it is completely uncovered by the design system AND strictly required by `./requirements.md`. Document every exception explicitly in `./audit.md` under `Design System Exceptions`, including: what is missing from the design system, why it is required, and how it reuses existing tokens as closely as possible.

## 6. Tracking Files: `./progress.md` and `./audit.md`
Maintain both files continuously throughout execution. Update them after every meaningful implementation or verification step (do not wait until the end).

### `./progress.md`
Track execution state, active roles, requirements coverage, and the next action:
- **Active Roles**: Specialist roles selected from `./requirements.md` and which requirements each role owns.
- **Overall Status**: Current phase and completion percentage/count against `./requirements.md`.
- **Requirements Checklist**: Every item from `./requirements.md` with status (`[ ]`, `[/]`, `[x]`), owning role(s), mapped files, and verification status.
- **Completed Steps**: Concise log of implemented features, role acted as, files touched, and step label/timestamp.
- **Current Work & Next Action**: Exact active task and the immediate next step so any resumed session can continue seamlessly.
- **Known Issues / Blockers**: Any open bugs or environmental constraints being worked through.

### `./audit.md`
Track quality, correctness, and design system compliance:
- **Role-Based Review Summary**: Key findings from each active specialist role (architecture, engineering, design system, QA, security, performance, AI/domain as applicable).
- **Functional & Test Audit**: Build status, lint/typecheck results, automated test results, and manual/runtime verification notes (with exact commands run and pass/fail outcomes).
- **Design System Compliance Audit**: Verification that each implemented screen/component uses only official tokens and components from `https://inovix-design-system.onrender.com/`.
- **Design System Exceptions**: Any unavoidable additions not covered by the design system, with rationale and token reuse notes.
- **Bug Log**: Every discovered defect (functional, visual, responsive, accessibility, security, or state bug), owning role, severity, root cause, fix applied, and re-verification status.
- **Final Release Sign-Off**: Checklist confirming zero failing checks, zero unresolved bugs, and 100% requirements coverage.

## 7. Continuous Execution Loop (Mandatory)
Work iteratively in this exact loop until the entire goal is achieved:

1. **Plan (Architect + Domain Lead)**: Pick the next incomplete or broken item from `./requirements.md` and `./progress.md`, and confirm which role(s) govern it.
2. **Implement (Senior Engineer + Design Systems Engineer + Domain Specialist)**: Build or update the feature strictly using Inovix Design System tokens and components, reusing existing project abstractions.
3. **Test (QA Engineer)**: Run all relevant checks (build, typecheck, linter, unit/integration/E2E tests, and runtime checks where available). Verify both happy paths and edge cases.
4. **Audit (QA + Design Systems Auditor + Security/Performance Roles)**: Review your changes against `./requirements.md` and `https://inovix-design-system.onrender.com/`. Check for hardcoded styles, invented UI patterns, layout/responsive issues, console errors, broken states, security flaws, and missing edge cases. Record findings in `./audit.md`.
5. **Fix Bugs (Owning Engineering Role)**: Immediately resolve every issue found during testing and auditing at its root cause. Do not defer or ignore warnings, regressions, or visual mismatches.
6. **Update Tracking**: Sync `./progress.md` and `./audit.md` with exact results.
7. **Repeat**: Move immediately to the next incomplete item and repeat steps 1 through 6.

## 8. Non-Negotiable Behavioral Rules
- **Never stop prematurely**: Do not stop after scaffolding, a partial pass, or a first green build if any requirement in `./requirements.md` remains incomplete or unverified.
- **Never fabricate verification**: Only mark a requirement `[x]` or a test passing in `./progress.md` and `./audit.md` after actually running and observing the passing result.
- **Never skip auditing**: Every implementation cycle must pass both functional testing and design system auditing before being marked complete.
- **Re-evaluate roles as scope evolves**: If deeper inspection of the codebase or `./requirements.md` reveals a need for an additional specialist role (for example, Database Engineer or Accessibility Specialist), add it to `./progress.md` and apply its standards immediately.
- **Handle blockers proactively**: If a tool, dependency, or external URL temporarily fails, inspect what is available, retry or diagnose root causes cleanly, keep completing every unblocked requirement, and log the exact blocker clearly in `./audit.md` only if it truly cannot be resolved from the workspace.
- **Keep code clean and minimal**: Avoid dead code, unused imports, placeholder data where real wiring is required, and speculative features not asked for in `./requirements.md`.

## 9. Completion Criteria (Definition of Done)
You are allowed to stop ONLY when ALL of the following are true:
1. Every requirement in `./requirements.md` is implemented and checked off (`[x]`) in `./progress.md`.
2. Every UI element strictly adheres to `https://inovix-design-system.onrender.com/`, with any unavoidable gaps justified in `./audit.md`.
3. Build, lint/typecheck, and test suites pass with zero unresolved failures.
4. All discovered bugs are fixed and re-verified, with `./audit.md` updated to show clean sign-off across all active roles.
5. `./progress.md` and `./audit.md` accurately reflect the final state of the repository.
