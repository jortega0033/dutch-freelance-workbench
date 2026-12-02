# Dutch Freelance Workbench: instructions for coding agents

A local-only lead tracker for one freelancer: a Python standard-library HTTP server, one
SQLite file and a browser client made of native JavaScript modules. No dependencies, no
build step. Read this file first, then the documents it links to. Do not copy
their content here.

## Source of truth

| Question | Where to look |
| --- | --- |
| What the product does today, how to launch it, the sample workflow | [README.md](README.md) |
| How the code is layered, invariants, one traced workflow, plan-versus-code drift | [docs/architecture.md](docs/architecture.md) |
| What to build next, in which order, with estimates | Epic [#18](https://github.com/jortega0033/dutch-freelance-workbench/issues/18) and its child issues |
| How a ticket is implemented, step by step, and which agent role runs when | [.claude/skills/implement-ticket/SKILL.md](.claude/skills/implement-ticket/SKILL.md) |
| Project agent roles, their pin, licence and local changes | [docs/agent-roles.md](docs/agent-roles.md) |
| The report-only triage loop | [LOOP.md](LOOP.md), [loop-constraints.md](loop-constraints.md) |
| Delivery workflow, UI rules, recorded owner decisions | [Delivery workflow](#delivery-workflow), [docs/ui-quality.md](docs/ui-quality.md), [docs/owner-decisions.md](docs/owner-decisions.md) |

There is no PRD file. The README is the requirement for shipped behaviour and the GitHub
issues are the requirement for planned behaviour. If they disagree with the code, the
code describes what exists; record the difference in `docs/architecture.md` under
"Requirements baseline and drift" and fix whichever side is wrong in its own change.

## Setup and commands

Python 3.12 or newer is the only requirement (`workbench/__main__.py` refuses older
versions). Nothing is installed. Run every command from the repository root.

```sh
# launch (the server prints its URL and database path; stop with Ctrl+C)
python -m workbench --data-dir data/main
python -m workbench --data-dir data/demo --port 8001   # separate demo workspace

# full automated suite (standard library only, about 45 seconds)
python -m unittest discover -s tests -t .

# one file, one class or one test
python -m unittest tests.test_catalog
python -m unittest tests.test_workflow.T03FirstOutreach -v

# health check of a running server
curl http://127.0.0.1:8000/api/v1/health
```

Use `python3` on Linux and macOS. On Windows use a `python` that is 3.12 or newer.

Baseline recorded on 2026-11-21 at commit `223da9a` (Python 3.13.14, Windows 11):
`Ran 204 tests ... OK (skipped=1)`. The skip is the zoneinfo cross-check in
`tests/test_dates.py`, which needs a tz database; Windows has none unless the `tzdata`
package is installed, and the app then uses its built-in EU daylight-saving rule.

Optional browser acceptance run (needs Node.js 18+, a globally installed `playwright`
package and Google Chrome; it uses ports 18781 to 18783 and temporary folders):

```sh
NODE_PATH="$(npm root -g)" WORKBENCH_PYTHON=python node tests/browser/acceptance.mjs
```

There is no linter, formatter or type checker. Do not invent one inside a feature
change. The one CI workflow is `.github/workflows/ci.yml` (see "Delivery workflow"). Match the surrounding style: small functions, docstrings that state the
rule, no third-party imports.

## Architecture boundaries

Details and the reasons are in [docs/architecture.md](docs/architecture.md). The rules
that a change must not break:

- **Dependency direction.** `__main__` -> `server` -> command modules (`leads`) ->
  `discovery`, `queries`, `validation`, `db` -> `dates`, `errors`. `db.py` and
  `queries.py` never import a command module.
- **One save is one transaction.** Every write goes through `leads.run_mutation` and
  `db.write_transaction`: idempotency lookup, command, audit row, stored response, commit.
  A failed save leaves no row behind. Do not open a second transaction or write outside it.
- **Every write is versioned, idempotent and audited.** A command that changes an
  existing record checks the expected version and bumps it once; a create starts at
  version 1. Each state change writes one audit row with ids, versions and stage names
  only (never labels, free text, keys or bodies). A save that changes nothing, such as a
  repeated catalog save, writes no audit row.
- **Schema changes are upgrades.** Add `db.UPGRADES[n]` and bump `db.SCHEMA_VERSION`;
  never edit `db.SCHEMA_STATEMENTS` (it is the v1 schema and the migration tests build
  their fixture from it). An upgrade runs in one transaction, keeps every existing row
  and id, and must be covered by a test that upgrades a database from the previous version.
- **Dates.** Business dates are Amsterdam dates from `dates.business_date`; derived
  values such as dashboard buckets are computed at read time and never stored.
- **Local only.** Bind to `127.0.0.1`, keep the Host, Origin and session-token checks and
  the Content Security Policy, add no CORS headers, make no external request, load no
  remote asset. Render user text as text (`static/js/dom.js`), never as HTML.
- **Test seams stay out of the command line.** The clock and the fault hook are
  constructor arguments of `server.create_server`; `python -m workbench` always uses the
  system clock and `NoFaults`. Test-only code lives in `tests/support/`.
- **Standard library only.** No new runtime dependency, package manifest or build step
  without an explicit decision recorded in the epic.
- **Fictional data only** in fixtures, demos, screenshots and issue text.

## Git workflow

- `main` is the default branch and is meant to require a pull request and green checks (the
  owner's orchestrator sets the GitHub rule after the merge); treat it as protected either way. Never commit to `main` directly and never force-push it.
- One issue per branch, named `feature/<issue-number>-<short-slug>` (the convention used
  by `feature/1-discover-catalog`). Preparation or documentation work uses its own branch.
- Open a pull request against `main`, link the issue (`Closes #n`), and keep the diff to
  what the issue asks for. The owner reviews and merges; agents never merge and never
  enable auto-merge.
- Commit messages are one imperative sentence in sentence case, as in the existing
  history (`Add Discover screen backed by a bundled fictional catalog`).
- Do not commit databases, logs, browser profiles or anything under `data/`
  (`.gitignore` covers them and `tests/test_regressions.py` checks that it does).

## Evidence before calling a ticket done

Put this in the pull request description. Report only what was actually run.

1. The exact commit tested and the Python version.
2. The full-suite command and its last lines (test count, failures, skips). The count
   must not drop below the baseline without an explanation.
3. New tests that fail without the change, covering each acceptance criterion of the
   issue: the main path, an exact retry after a lost response, a stale version from a
   second tab, and an injected failure before commit that leaves no partial row
   (`ScriptedFaults.arm("before_commit")`).
4. For a schema change: a test that upgrades a database created by the previous schema
   version and shows ids, rows and stored retry outcomes unchanged, plus a restart check.
5. For a user-visible change: the browser acceptance run (or a stated reason it was not
   run), with keyboard-only operation of the new screens and the "no external requests"
   check passing.
6. README and `docs/architecture.md` updated in the same pull request when behaviour,
   a boundary or an invariant changed.
7. CI green on the pushed commit of the draft pull request (both operating systems, both Python versions). It is checked by the driver before the pull request is marked ready, not by the gates, which run earlier on local evidence.
8. Anything not run or not verified, stated plainly.

## Project agents and the loop

### Agent roles

- The project subagents are the files in `.claude/agents/`: eight pinned copies from
  Agency Agents and `loop-verifier`. They shadow same-named user-level agents inside this
  repository. Pin, licence, local changes and the load check are in
  [docs/agent-roles.md](docs/agent-roles.md).
- Each Agency Agents role file starts with an "In this repository" section tailored to
  this project: the files the role owns or reviews, its commands, the invariants it
  checks, what it must hand back, and which parts of the generic upstream text do not
  apply. That section and this file override the generic text below it.
- Reviewer roles are read-only (`Read`, `Grep`, `Glob`) and cannot run commands. Give
  them the diff, the acceptance criteria and the recorded command output.

### Ticket work

When asked to implement, continue or finish a GitHub issue, follow the playbook
[`.claude/skills/implement-ticket/SKILL.md`](.claude/skills/implement-ticket/SKILL.md).
Claude Code loads it on its own for ticket work; `/implement-ticket <issue number>`
starts it by hand. Delegate to the roles without waiting to be asked; each role's
`description` ends with a "Use proactively" sentence so that Claude Code does.

| When | Roles |
| --- | --- |
| Before coding | Codebase Onboarding Engineer (unfamiliar area); Software Architect (a module boundary, data model, storage schema, public API or dependency changes) |
| While coding | The implementing role that matches the files: Backend Architect, Database Reliability Engineer or Frontend Developer |
| After coding | Accessibility Auditor, when UI, keyboard handling, focus order or markup changed |
| Gates on every ticket | Code Reviewer on the full diff, then Reality Checker on the acceptance criteria and the local evidence listed above (items 1 to 6 and 8; it checks that CI is configured, not a CI result). Both run after the local checks pass and before the draft pull request is opened |

- The two gates run on every ticket, however small the change. The other roles run when
  their trigger matches.
- The session or role that wrote a change does not count as its reviewer.
- In the pull request description, under "Agent roles run", list each role that ran,
  what it was asked and its verdict, and any step done without a role.

### Loop

The Loop Engineering setup is level L1, report-only: it may read the repository and
GitHub and update `STATE.md` and `loop-run-log.md`. It does not edit source, write to
GitHub, schedule itself or merge. See [LOOP.md](LOOP.md).

## Delivery workflow

How a ticket gets from the queue to a ready pull request. The pieces are described where they live; this part only links them.

- **Driver and playbook.** The owner starts a run with `/next-ticket` ([.claude/skills/next-ticket/SKILL.md](.claude/skills/next-ticket/SKILL.md)); it follows the playbook [.claude/skills/implement-ticket/SKILL.md](.claude/skills/implement-ticket/SKILL.md). Where a rule says not to push or open a pull request unless the owner asked in the current session, a `/next-ticket` run counts as that request. No scheduler starts ticket work. It picks only leaf tickets (never a `tracking` ticket or one with open sub-issues; the last sub-issue's pull request also closes the parent), writes the review diff to `.claude/state/review/` before the gates, and after the draft pull request ends its turn with "Draft pull request #N is waiting for CI" instead of polling.
- **Review gate hook.** [.claude/hooks/role_gate.py](.claude/hooks/role_gate.py) blocks `gh pr create` and `gh pr ready` until Code Reviewer and Reality Checker ran after the last code edit. `ROLE_GATE=off` in the environment Claude Code was started from switches it off for that session; only the owner does that.
- **Permissions.** [.claude/settings.json](.claude/settings.json): documented commands are allowed, merges, force pushes, pushes to `main`, releases and reads of secrets are denied, edits to CI, agent configuration and Loop files ask first, in the checkout and in any ticket worktree (rules for any depth).
- **CI.** [.github/workflows/ci.yml](.github/workflows/ci.yml) runs the full suite and the gate self-test on Linux and Windows with Python 3.12 and 3.13. The order is fixed: local checks, Code Reviewer, Reality Checker, a draft pull request, CI, and `gh pr ready` only when CI is green. A pull request is never opened or marked ready with a gate not run. An acceptance step that needs a person is done as far as an agent can and listed under "Owner checks" in the pull request.
- **Pull request.** Use [.github/pull_request_template.md](.github/pull_request_template.md). Add one line under `Unreleased` in [CHANGELOG.md](CHANGELOG.md).
- **Labels.** `status:ready`, `status:blocked`, `status:in-progress`, `needs-decision` on the epic's children.
- **UI and copy.** The ten rules in [docs/ui-quality.md](docs/ui-quality.md) are binding; the `ui-ux-pro-max` and `unslop` skills are in `.claude/skills/`. Colours come from the Pipenzo tokens in [docs/design-tokens.md](docs/design-tokens.md); new UI adds no colour literals.
- **Decisions.** [docs/owner-decisions.md](docs/owner-decisions.md) records the owner's decisions; an agent that finds one blocking a ticket stops and says so.
- **Merging and releasing.** Only the owner merges and releases ([docs/RELEASING.md](docs/RELEASING.md)). Agents never merge, never enable auto-merge and never push to `main`.

<!-- sdlc-kit:tools start -->
## Tools: one per job

Each job has one tool. Do not run a second tool for the same job, and do not install other skills or plugins in a ticket. Where a user-level skill and a repository skill do the same job, use the repository one.

| Job | Tool | Rule |
|---|---|---|
| Ticket flow | `/next-ticket`, `/implement-ticket`, Loop triage | Leads. Other skills help inside a ticket; none of them picks, splits or merges tickets. |
| End-to-end technical spec | `/tech-spec` (owner-started): architecture, infra, backend, data, DevOps, frontend, security, privacy, observability, cost, one specialist per section | Before the first ticket and before a change to a boundary, data model, deployment or cost. |
| Specs and design documents | Elephant-Goldfish: Spec drafts with fresh-eyes reviewers (`/egm:egm-draft`, `/egm:egm-review`), and the drift report that compares documents with the code (`/egm:egm-drift-report`) | Its reviewers are extra readers, not a gate. |
| Test-first work | `tdd` | Use for any ticket that changes behaviour. |
| Hard bugs and slow paths | `diagnosing-bugs` | Before guessing at a fix. |
| Module boundaries | `codebase-design` | When a ticket adds or changes an interface or a seam. |
| Open logic or UI question | `prototype` | Throwaway code on its own branch, never merged. |
| Milestone retrospective | `/retro` (owner-started; reads `writing-for-agents`) | After each milestone: propose changes to checks, standards and `CLAUDE.md`; the owner decides. |
| Code security review | `/security-audit` (owner-started, Cloudflare): reads the code for exploitable bugs and proposes the smallest fix | Before a release and on changes to auth, permissions, data access or parsing, only on this repository's own code. Without an OS sandbox (no network, empty environment) it only reads source; never give it real secrets. Start with the `quick` profile or a budget: one run finds about half of what several find. Its validators need WSL, Linux or macOS. |
| Code quality | Code Reviewer and Reality Checker | The gates decide; nothing replaces them. |
| UI | `ui-ux-pro-max` to start a screen, `docs/ui-quality.md` to check it | Binding for every changed screen. |
| Copy | `unslop` | User-facing text, documentation and pull request text. |

Third-party tools and their licences: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Stop rules

These limits override any "repeat until", "look again", "NEEDS WORK by default" or "only after both gates passed" wording in skills, playbooks and role files.

- One prompt, one ticket. When the ticket is handed off, end the turn. Never start another ticket on your own.
- A finding is material only if it is a bug, a security problem, a failed acceptance criterion or a failing check. Everything else goes into the pull request as a follow-up and does not reopen the work.
- Specialist reviewers (the roles run after coding, before the gates) run once.
- Code Reviewer and Reality Checker run at most two rounds each; round two is the review after the last fix. After round two make no further code edits. If a material finding is still open, hand off anyway as the playbook says (a draft pull request, or a report when no pull request was asked for or GitHub cannot be reached): both gates having run on the current diff is enough. List the finding under "Open findings" and end the turn.
- Reality Checker checks only the ticket's acceptance criteria against the evidence and passes when every criterion has evidence. "NEEDS WORK by default" and "2-3 revision cycles" in its role file do not apply.
- CI: at most one fix push per ticket. It gets one review round of each gate on the new diff; if CI is still red after that, stop and report.
- Stuck: when the same check fails three times in a row, or a fix undoes an earlier fix, stop and report what blocks you.
- Never poll, sleep or watch. To wait for something outside the session, end the turn.
<!-- sdlc-kit:tools end -->
