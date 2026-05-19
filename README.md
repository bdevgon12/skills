# skills

A collection of [Claude Code](https://docs.claude.com/en/docs/claude-code) skills.

## Skills in this repo

| Skill | Description |
|---|---|
| [`human-in-loop-feedback-review`](./human-in-loop-feedback-review/SKILL.md) | Agent implements changes, commits, human reviews and edits, agent learns from all feedback. |

## Installing a skill

Claude Code auto-discovers any skill placed under `~/.claude/skills/<skill-name>/` (user-level, available in every project) or `<project>/.claude/skills/<skill-name>/` (project-level). Each skill in this repo is a self-contained directory that you copy or symlink into one of those locations.

### One-time setup

```bash
# 1. Clone this repo somewhere on your machine
git clone https://github.com/<your-org>/skills.git ~/code/skills
cd ~/code/skills

# 2. Make sure the user-level skills directory exists
mkdir -p ~/.claude/skills
```

Then pick one of the two install styles below for each skill you want.

### Option A — Symlink (recommended)

Edits in the cloned repo show up immediately in Claude Code, and `git pull` updates the skill in place.

```bash
ln -s "$(pwd)/human-in-loop-feedback-review" ~/.claude/skills/human-in-loop-feedback-review
```

### Option B — Copy

A frozen snapshot. You have to recopy whenever the skill changes upstream.

```bash
cp -R human-in-loop-feedback-review ~/.claude/skills/
```

### Verify

```bash
ls ~/.claude/skills/human-in-loop-feedback-review/SKILL.md
```

Start a fresh Claude Code session and ask:

> *"Which skills are available?"*

`human-in-loop-feedback-review` should be listed. Invoke it with:

> *"Use the human-in-loop-feedback-review skill to add JWT auth to the API."*

### Uninstall

```bash
rm ~/.claude/skills/human-in-loop-feedback-review   # removes the symlink or copy
```

### Project-only install (instead of user-wide)

If you only want a skill active inside one specific project:

```bash
cd /path/to/your/project
mkdir -p .claude/skills
ln -s ~/code/skills/human-in-loop-feedback-review .claude/skills/human-in-loop-feedback-review
# Commit .claude/skills/ if the whole team should pick it up automatically
```

## Notes on skills vs. slash commands

Skills (`.claude/skills/<name>/SKILL.md`) and slash commands (`.claude/commands/<name>.md`) are **different** Claude Code features:

- **Skills** are invoked by Claude via the `Skill` tool when your request matches the skill's description, or when you explicitly name the skill.
- **Slash commands** are typed by you with a leading `/` in the Claude Code prompt.

The skills in this repo are skills, not slash commands. Do not place them in `.claude/commands/`.

## Adding a new skill to this repo

1. Create a new directory at the repo root named after the skill (kebab-case).
2. Add a `SKILL.md` inside it with at minimum this frontmatter:
   ```markdown
   ---
   name: your-skill-name
   description: One-line description used by Claude to decide when to invoke this skill.
   ---
   ```
3. The directory name **must match** the `name:` field — Claude Code uses the directory name as the skill identifier.
4. Add the skill to the table at the top of this README.
