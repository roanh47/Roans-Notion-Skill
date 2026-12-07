# Roans-Notion-Skill

Standalone fork of the **`notion`** skill from
[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent).

Upstream moved the skill out of the built-ins into `optional-skills/` and then removed it
from `main`, so it can no longer be installed with
`hermes skills install official/productivity/notion`. This repository keeps that skill
alive as a normal, installable skill.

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
