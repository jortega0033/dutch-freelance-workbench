---
name: tech-spec
description: Owner-started. Writes or updates the end-to-end technical specification (architecture, infra, backend, data, DevOps, frontend, security, privacy, observability, cost) in docs/TECHNICAL-SPEC.md, with one specialist per section and a fresh-eyes review, before ticket work starts.
disable-model-invocation: true
---

# /tech-spec

Run once before the first ticket, and again before a change that moves a boundary, a data model, a deployment or a cost. Starting it is the owner's request for this run. It writes documents only: no product code, no issues, no pull request unless the owner asks.

## Steps

1. **Read first.** `CLAUDE.md`, `README.md`, every product document under `docs/` (PRD, stories, plans, decisions) and the code if any. Write down what is already decided, with file and line. Do not decide it again.
2. **Brief.** With the Elephant-Goldfish plugin on, run `/egm:egm-brainstorm` with the owner; without it, ask the owner the open questions in one message. The result is a short brief: goal, users, constraints (budget, region, deadlines), what is out of scope.
3. **Draft by section.** Copy the outline below into `docs/TECHNICAL-SPEC.md` (or update the existing file in place). Give each section to its specialist as a subagent with the brief, the section heading and the files that section needs, nothing else. Use the role in `.claude/agents/` when it exists; otherwise a fresh general-purpose subagent told the role's focus from the table. Model: Haiku for reading and inventory, Sonnet for routine sections, Opus only for sections that decide something hard to reverse (architecture, data model, security, cost).
4. **Stitch.** Read the sections together and fix every gap between them: an API with no owner, a job with no CI step, a stored field with no retention rule, a service with no alert, a cost with no budget. Each section names its interfaces to the others.
5. **Fresh-eyes review.** With Elephant-Goldfish on, run `/egm:egm-review docs/TECHNICAL-SPEC.md`; otherwise two fresh general-purpose subagents that did not write it, one for design and one for implementation readiness. Fix what they find or record why not.
6. **Decisions.** Each hard-to-reverse choice gets an ADR in `docs/adr/NNNN-<slug>.md` (context, decision, consequences, alternatives). Each question only the owner can answer goes to `docs/owner-decisions.md` with the default you assumed.
7. **Hand over.** Report to the owner: sections written, decisions taken, open owner questions, and the delivery slices in section 12. Tickets are created only when the owner asks; then each slice becomes a tracking issue with 1 to 4 hour sub-issues.

After each milestone, `/egm:egm-drift-report docs/` (when the plugin is on) checks the spec against the code; fix the document or open a ticket.

## Sections and specialists

| # | Section | Specialist | Must state |
|---|---|---|---|
| 1 | Context and goals | Software Architect | Users, goals, non-goals, constraints, quality targets with numbers |
| 2 | Architecture | Software Architect | Components, boundaries, data flow, what is frozen, a diagram in Mermaid |
| 3 | Infrastructure | Cloud Security Architect | Hosting, regions, networks, environments (preview, staging, production), infra as code |
| 4 | Backend and API | Backend Architect, API Platform Engineer | Services, endpoints or contracts, auth, errors, versioning, limits |
| 5 | Data | Database Optimizer | Schema, migrations, backups and restore test, retention |
| 6 | Frontend and UX | Frontend Developer, UX Architect | Routes, state, design tokens (start with `ui-ux-pro-max`), accessibility target, i18n |
| 7 | DevOps and release | DevOps Automator | CI jobs, deploy, rollback, secrets, feature flags |
| 8 | Security | Security Architect | Threat model, trust boundaries, input validation, dependency and secret scanning |
| 9 | Privacy | Privacy Engineer | Personal data map, lawful basis, consent, retention, export and deletion (GDPR for EU users), processors |
| 10 | Observability | SRE (Site Reliability Engineer) | Logs (no personal data), metrics, traces, health checks, alerts, SLOs |
| 11 | Cost | FinOps Engineer | Monthly estimate per environment, budget alarms, the most expensive path |
| 12 | Delivery slices | Senior Project Manager | Thin end-to-end slices in order, each with an exit condition and the sections it depends on |

A section that does not apply says so in one line and why. No section invents a requirement the brief does not give; it lists it as an owner question.
