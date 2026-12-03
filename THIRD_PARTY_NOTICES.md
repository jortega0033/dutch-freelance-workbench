# Third-party notices

This repository copies or switches on the tools below (jortega0033/sdlc-kit, written on 2026-12-02). Each copied folder keeps its upstream licence; `PROVENANCE.md` in a skill folder says what was copied and from which commit.

## Copied into this repository

| Tool | Upstream | Licence | Where |
|---|---|---|---|
| Loop Engineering files | https://github.com/cobusgreyling/loop-engineering | MIT | `LOOP.md`, `loop-*.md`, `.claude/skills/loop-*`, `.claude/skills/issue-triage`, `.claude/agents/loop-verifier.md` (adapted), licence text below and in each Loop skill's `LICENSE` |
| ui-ux-pro-max skill | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | MIT | `.claude/skills/ui-ux-pro-max/`, licence in its `LICENSE` |
| unslop skill | https://github.com/theclaymethod/unslop | MIT | `.claude/skills/unslop/`, licence in its `LICENSE` |
| security-audit skill (Cloudflare) | https://github.com/cloudflare/security-audit-skill | MIT | `.claude/skills/security-audit/`, licence in its `LICENSE`; made owner-started, see its `PROVENANCE.md` |
| Matt Pocock skills: tdd, diagnosing-bugs, codebase-design, prototype, retro, writing-for-agents | https://github.com/mattpocock/skills | MIT | `.claude/skills/<name>/`, licence in each `LICENSE` |

## Switched on, not copied

Claude Code installs these plugins from upstream when a person who opens this repository accepts them (`.claude/settings.json`, `enabledPlugins`). Nothing of them is in this repository.

| Plugin | Upstream | Licence | Version the kit tested |
|---|---|---|---|
| `egm@egm` | https://github.com/google/elephant-goldfish-model | Apache-2.0 | 0.1.1 |

## Written for this repository

The SDLC kit's own files are by the repository owner and are under this repository's MIT licence ([LICENSE](LICENSE)): `.claude/skills/implement-ticket/`, `.claude/skills/next-ticket/`, `.claude/skills/tech-spec/`, `.claude/hooks/role_gate.py`, `.claude/settings.json`, `.claude/sdlc-kit.json`. Each of those skill folders and `.claude/hooks/` also carries a copy as `LICENSE`.

## Loop Engineering licence

From https://github.com/cobusgreyling/loop-engineering at `dc4807a6d5c83d1d1b97dab30284b25cca3a7030`:

```text
MIT License

Copyright (c) 2026 Cobus Greyling and contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
