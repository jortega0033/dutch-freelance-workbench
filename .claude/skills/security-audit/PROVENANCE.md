# Provenance: security-audit

- Upstream: https://github.com/cloudflare/security-audit-skill, folder `skills/security-audit/`
- Licence: MIT, copyright (c) 2025-2026 Cloudflare, Inc. The `LICENSE` next to this file is upstream's root `LICENSE` at the commit below.
- Upstream commit: `c1c8a8c1471069fb0e188eeaff69b8e8db6564a8` (upstream `main` on 2026-12-01).
- Copied on 2026-12-01 with `gh api`, file by file at that commit. `skills/LOCK.json` holds the SHA-256 of each file; `kit.py check` compares them and `kit.py vendor-verify` compares them with upstream again (for `SKILL.md` against the upstream hash recorded under `adapted`).
- Why it is here: an agent review of the code for exploitable vulnerabilities, with evidence and the smallest fix. The kit's CI covers secrets and dependencies; nothing else reads the code for vulnerabilities. The owner chose it on 2026-12-01.
- Read before copying: every file was read in full on 2026-12-01 without running any of them. Nothing in it makes network calls, installs anything, sends telemetry or carries hidden text. It runs a target's code only inside an OS sandbox it requires (no network, empty environment, read-only target, scratch-only writes) but does not supply; without one it reads source only. A full audit writes its report under `~/security-audit-skill/<repo>/run-<N>`, outside the repository.

## What was copied

Every file in upstream `skills/security-audit/` except the two tests: `SKILL.md`, the 14 topic guides (`AI-AND-LLM.md` to `WEB-PROTOCOL-AND-AUTH.md`), `report-schema.json`, `validate-findings.cjs`, `validate-coverage-ledger.cjs`.

## Local changes

1. `SKILL.md`: added `disable-model-invocation: true` to the frontmatter, so it runs only when the owner starts `/security-audit` and adds no tokens to other sessions. Upstream loads it automatically on matching requests.
2. Left out: `validate-findings.test.cjs` and `validate-coverage-ledger.test.cjs` (upstream's tests; they spawn processes), and the repository `README.md` (install instructions).
3. Added: this file and `LICENSE`.

## Known limits

- The two validators refuse to run on Windows (they need `O_NOFOLLOW` and `O_NONBLOCK`). Validate a report under WSL, Linux or macOS.
- One run finds about half of what several runs find, by Cloudflare's own testing. A full audit can start many subagents; set a budget or start with the `quick` profile.
