# Roans-Notion-Skill

Standalone fork of the **`notion`** skill from
[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent).

Upstream moved the skill out of the built-ins into `optional-skills/` and then removed it
from `main`, so it can no longer be installed with
`hermes skills install official/productivity/notion`. This repository keeps that skill
alive as a normal, installable skill.

## Why it exists

Notion's official MCP server is only available to **workspace members** — their docs say
so directly: *"Only workspace members can connect Notion MCP."* Guests are free but cannot
connect it, and member seats are billed per member (roughly **$20 per member per month** on
the Business tier). For a student who is a guest in someone else's workspace, or who cannot
pay for a seat, that rules the MCP out entirely.

This skill takes the other road: the Notion **REST API with an internal integration token**
(plus the `ntn` CLI when installed). No OAuth client, no seat upgrade, works on a free plan
— you create one integration and share the pages and databases it may touch with it.
Trade-offs are listed in the `Why this skill exists` section of `SKILL.md`.

## Attribution

| | |
|---|---|
| Upstream repository | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) |
| Source file | `optional-skills/productivity/notion/SKILL.md` |
| Source revision | tag `v0.22.7`, commit `183b5ddd5f` (2026-10-28) |
| Removed upstream | `8112254f8a` — *chore(skills): drop optional skills that catalog MCPs, plugins and vendor repos cover* |
| Original author | Hermes Agent contributors (`author: community`) |
| License | MIT — see [LICENSE](LICENSE) |

The guidance in `SKILL.md` is upstream's, unchanged. What this fork adds is the
repository layout (`SKILL.md` in the root), the attribution block, and the packaging.

## Layout

```
SKILL.md                  the skill itself, frontmatter + instructions
references/block-types.md Notion block type reference used by SKILL.md
LICENSE                   MIT, original copyright the Hermes Agent contributors
```

## Install

```bash
git clone https://github.com/roanh47/Roans-Notion-Skill.git
mkdir -p ~/.hermes/skills
cp -r Roans-Notion-Skill ~/.hermes/skills/notion
```

Then set the token the skill expects, in `~/.hermes/.env`:

```
NOTION_API_KEY=ntn_...
```

The `ntn` CLI path in the skill needs Notion's CLI installed; without it the skill falls
back to the HTTP + `curl` path, which works everywhere.

Note: the skill is named `notion`, so it collides with any existing
`~/.hermes/skills/notion` directory. Back that up first or install this one under a
different directory name.
