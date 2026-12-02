# Third-party notices

This repository copies or switches on the tools below (jortega0033/sdlc-kit, written on 2026-12-02). Each copied folder keeps its upstream licence; `PROVENANCE.md` in a skill folder says what was copied and from which commit.

## Copied into this repository

| Tool | Upstream | Licence | Where |
|---|---|---|---|
| ui-ux-pro-max skill | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | MIT | `.claude/skills/ui-ux-pro-max/`, licence in its `LICENSE` |
| unslop skill | https://github.com/theclaymethod/unslop | MIT | `.claude/skills/unslop/`, licence in its `LICENSE` |
| security-audit skill (Cloudflare) | https://github.com/cloudflare/security-audit-skill | MIT | `.claude/skills/security-audit/`, licence in its `LICENSE`; made owner-started, see its `PROVENANCE.md` |
| Matt Pocock skills: tdd, diagnosing-bugs, codebase-design, prototype, retro, writing-for-agents | https://github.com/mattpocock/skills | MIT | `.claude/skills/<name>/`, licence in each `LICENSE` |

## Switched on, not copied

Claude Code installs these plugins from upstream when a person who opens this repository accepts them (`.claude/settings.json`, `enabledPlugins`). Nothing of them is in this repository.

| Plugin | Upstream | Licence | Version the kit tested |
|---|---|---|---|
| `egm@egm` | https://github.com/google/elephant-goldfish-model | Apache-2.0 | 0.1.1 |
