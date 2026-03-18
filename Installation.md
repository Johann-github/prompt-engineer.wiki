# Installation

## Option A: .skill File (Recommended)

The fastest method:

1. Download `prompt-engineer.skill` from the [latest release](../../releases/latest)
2. Open Claude at [claude.ai](https://claude.ai)
3. Go to **Settings > Profile > Skills**
4. Click **Add Skill** and upload the `.skill` file
5. Done. The skill is active immediately.

## Option B: As Project Skill

If you want the skill available only within a specific Claude Project:

1. Clone the repo: `git clone https://github.com/Johann-github/prompt-engineer.git`
2. Create a new Claude Project or open an existing one
3. Add the `prompt-engineer/` folder as a skill in the project settings

## Option C: Manual

If you only need specific parts:

- `SKILL.md` alone provides the full workflow
- The `references/` files are optional but significantly improve suggestion quality (roles, constraints, techniques are all drawn from these files)

## Requirements

- **Claude** with skill support (Claude.ai Pro, Team, or Enterprise; or Claude Code)
- No additional dependencies. The skill is pure markdown, no scripts required.

## Verify Installation

After installing, test with one of these phrases:

- "Help me write a prompt for a Python data pipeline"
- "Make this prompt better: 'Write me a good blog post about AI'"
- "Create a prompt for analyzing sales data"

If Claude responds with role suggestions and an interactive selection widget, the skill is working.
