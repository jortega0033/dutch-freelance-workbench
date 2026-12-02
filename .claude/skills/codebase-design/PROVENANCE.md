# Provenance: codebase-design

- Upstream: https://github.com/mattpocock/skills, folder `skills/engineering/codebase-design/`
- Licence: MIT, copyright (c) 2026 Matt Pocock. The `LICENSE` next to this file is upstream's `LICENSE` at the commit below.
- Upstream commit: `fe3b143d813e0d9f0b22531e4e4c5f239745d643` (upstream `main` on 2026-12-01).
- Copied on 2026-12-01 with `gh api`, file by file at that commit. `skills/LOCK.json` holds the SHA-256 of each file; `kit.py check` compares them and `kit.py vendor-verify` compares them with upstream again.
- Why it is here: shared words for module interfaces and seams (deep modules), used when a ticket changes a boundary. It is part of the kit's full profile (`SDLC-KIT-SPEC.md` section 23); the owner chose it on 2026-12-01 as the one tool for this job.

## What was copied

- `DEEPENING.md`
- `DESIGN-IT-TWICE.md`
- `SKILL.md`

## Local changes

1. Left out: `agents/openai.yaml` (Codex metadata, not read by Claude Code).
2. No file content was changed.
3. Added: this file and `LICENSE`.
