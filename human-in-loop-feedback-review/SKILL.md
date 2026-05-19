---
name: human-in-loop-feedback-review
description: Agent implements changes, commits, human reviews and edits, agent learns from all feedback
license: MIT
metadata:
  author: bdevgon_expedia <bdevgon@expediagroup.com>
  created: 2026-03-19
  version: 0.2.0 # x-release-please-version
  tags:
    - feedback
    - review
    - human-in-the-loop
    - learning
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Agent
  - AskUserQuestion
  - WebFetch
---

# Human-in-Loop Feedback Review

A structured implement-review-learn feedback loop where the agent implements changes, commits them, the human reviews and edits, and the agent learns from all feedback.

## When to Use This Skill

Use this skill when:
- Starting a new feature or refactoring where iterative improvement is valuable
- You want the agent to learn from your code review patterns and preferences
- Working on tasks where agent's first attempt may need refinement
- Building team-wide learnings about code conventions and best practices
- You want to capture lessons from PR reviews for future reference

## Overview

This skill implements a four-phase cycle:

1. **Agent Execution** – Agent reads past lessons and implements the task
2. **Agent Commit** – Agent commits changes after your approval
3. **Human Review** – You review, edit, and provide feedback (edits, comments, PR reviews)
4. **Learn** – Agent extracts lessons and offers another iteration

Optional **Phase 5 – PR Review Resolution** handles addressing PR review comments.

## Important Constraints

**CRITICAL**: Follow these phases exactly. Do not skip phases or auto-approve.

The agent must:
- Never commit without asking first
- Never create PRs without approval
- Never mark PR comments as resolved without confirmation
- Always wait for human to say "done" in Phase 3
- Never assume the human wants to iterate again

## Installation

Skills must live in a `skills/<skill-name>/SKILL.md` directory inside `.claude`. They are **not** placed in `.claude/commands/` — that folder is for slash commands, which is a different Claude Code feature.

Run the commands below from the **root of this repo** (the parent of `human-in-loop-feedback-review/`). Pick one of the two locations:

### Option A — User-level (available in every project)

```bash
# Copy the entire skill directory (so any future scripts/references come along)
cp -R human-in-loop-feedback-review ~/.claude/skills/

# …or symlink it so edits in this repo show up immediately in Claude Code
ln -s "$(pwd)/human-in-loop-feedback-review" ~/.claude/skills/human-in-loop-feedback-review
```

### Option B — Project-level (only available inside one specific project)

From inside the target project:

```bash
mkdir -p .claude/skills
cp -R /path/to/this/repo/human-in-loop-feedback-review .claude/skills/
```

The directory name **must match** the `name` field in the frontmatter (`human-in-loop-feedback-review`). If you rename the folder, update the frontmatter to match — Claude Code uses the directory name as the skill identifier.

### Verify the install

1. Start a new Claude Code session in any directory (user-level) or in this repo (project-level).
2. Ask Claude `which skills are available?` — `human-in-loop-feedback-review` should appear in the list.
3. Invoke it with the `Skill` tool, or by asking Claude to "use the human-in-loop-feedback-review skill on [task]".

### Frontmatter requirements

Only `name` and `description` are required. `allowed-tools` is honored. Extra fields like `license` and `metadata` are accepted but ignored by Claude Code — they're fine to keep as documentation.

## Prerequisites

### Required
- Git repository with working tree
- Git configured with user.name and user.email

### Optional (for PR review features)
- GitHub CLI (`gh`) installed and authenticated, OR
- GitHub personal access token with `repo` scope

Setup instructions:

```bash
# Option 1: Install and authenticate GitHub CLI (recommended)
brew install gh
gh auth login

# Option 2: Create personal access token
# Go to: https://github.com/settings/tokens
# Create token with 'repo' scope
# Set it as an environment variable in your shell (do NOT store it in tracked files)
export GITHUB_TOKEN=your_token_here
# If you use a .env file locally, ensure it is in .gitignore and NEVER committed
```

## Usage

### Basic Workflow

Skills are invoked by Claude via the `Skill` tool — not by typing a slash command. Trigger this skill in any of these ways:

- **Let Claude auto-pick it**: Phrase your request to match the skill's description, e.g. *"Add user authentication to the API with JWT using a human-in-the-loop feedback review."* Claude will recognize the match and invoke the skill.
- **Name it explicitly**: *"Use the `human-in-loop-feedback-review` skill to add JWT auth."*
- **Tool-level invocation**: Claude calls `Skill` with `skill: "human-in-loop-feedback-review"` and your task as `args`.

The agent will then guide you through each phase below.

### Phase 1 – Agent Execution

The agent will:

1. **Check working tree status**:
   - Run `git status` to check for uncommitted changes
   - If working tree is dirty (uncommitted changes exist):
     - Show the uncommitted files
     - Ask: "You have uncommitted changes. Would you like to: (a) stash them, (b) commit them, or (c) abort?"
     - Proceed based on human choice
   - Verify you're on a branch (not detached HEAD)

2. **Read lessons learned** from both:
   - Project-specific: `.claude/feedback/lessons-learned.md` (shared with team)
   - Personal: Auto memory (your personal preferences)

3. **Implement the task** following:
   - CLAUDE.md conventions
   - Project-specific lessons learned
   - Your personal coding preferences

4. **Run validation**:
   - Targeted tests
   - Linting
   - Any other checks defined in the project

### Phase 2 – Agent Commit

The agent will:

1. Present a summary of changes:
   - Files modified/created
   - Key decisions made
   - Approach taken

2. Ask: **"Ready to commit agent changes?"**

3. If approved:
   - Create commit with descriptive message
   - **Capture commit SHA** by running `git rev-parse HEAD` and store it as AGENT_COMMIT
   - This SHA will be used in Phase 3 to compute `git diff <AGENT_COMMIT>..HEAD`
   - Ask: **"Would you like me to create a PR?"**
     - If yes: Creates PR with summary and test plan
     - If no: Proceeds to human review phase

### Phase 3 – Human Review & Feedback

The agent will say: **"Review the changes and make any edits you want. Say 'done' when you're ready."**

You can provide feedback through any combination of:

#### A. Manual Edits
Edit files directly in your IDE. The agent will capture diffs from the commit SHA.

#### B. Conversational Feedback
Tell the agent what to change:
- "Use async/await instead of promises"
- "Add error handling for network failures"
- "Rename this to be more descriptive"

#### C. PR Review Comments (Phase 5)
Address inline code review comments from GitHub (covered in Phase 5).

When you're ready, say **"done"**.

The agent will:

1. **Capture what changed**:
   - First, check repository state for conflicts (for example, with `git status`)
   - If there are any unmerged/conflicted files, stop and ask the human to resolve them
   - Once conflicts are resolved and the working tree is clean, run `git diff <AGENT_COMMIT>..HEAD`
   - If no changes are detected in the diff, acknowledge and move to Phase 4

2. **Analyze your corrections**:
   - Understand what you changed and why
   - Identify patterns and principles

3. **Ask**: "Would you like me to commit your edits, or would you prefer to commit them yourself?"
   - If agent commits: Creates commit with standardized message format: `human: <description>`
   - If you commit: Waits for you to commit manually (Note: Any format is fine)

### Phase 4 – Learn

If you made any changes or provided feedback, the agent will:

1. **Extract lessons** from your corrections:
   - What the agent got wrong or missed
   - Patterns or principles you prefer
   - Context about the change

2. **Update lessons learned**:
   - **Project file** (`.claude/feedback/lessons-learned.md`):
     - Team conventions
     - Project-specific patterns
     - Shareable via git
   - **Personal memory** (auto memory):
     - Your coding preferences
     - Style choices
     - Personal workflow preferences

3. **Automatically offer another iteration**:
   "I've recorded these lessons. Would you like me to apply them and improve the implementation?"
   - If yes: Returns to Phase 1 with new knowledge
   - If no: Task complete (or continue to Phase 5 for PR reviews)

### Phase 5 – PR Review Resolution (Optional)

**Note**: This phase can be invoked independently at any time – you don't need to go through Phases 1-4 first.

When you receive PR review comments and want to address them, ask Claude:

> *"Address the PR review comments."*

Or be specific:

> *"Fix the review comments on PR #123."*

The agent will:

1. **Identify the PR**:
   - If not specified, asks: "Which PR? Please provide the PR number or URL."

2. **Fetch review comments**:
   - Tries `gh pr view <number> --json reviewThreads` and filters for `isResolved == false`
   - Falls back to GitHub GraphQL API to fetch unresolved review threads if needed
   - Shows you all unresolved review comments

3. **Address each comment**:
   - Implements fixes in the codebase
   - Groups related changes logically

4. **Show changes and ask**:
   "I've fixed the review comments. Please review and let me know if you want to mark them as resolved."

   - If yes: Marks conversations as resolved via GitHub GraphQL API:
     ```bash
     # Using gh CLI (recommended)
     gh api graphql -f query='
       mutation {
         resolveReviewThread(input: {threadId: "THREAD_NODE_ID"}) {
           thread { isResolved }
         }
       }
     '

     # Or using curl with token from environment
     source .env
     GRAPHQL_ENDPOINT="${GITHUB_GRAPHQL_URL:-https://api.github.com/graphql}"
     curl -X POST -H "Authorization: Bearer $GITHUB_TOKEN" \
       -H "Content-Type: application/json" \
       "$GRAPHQL_ENDPOINT" \
       -d '{"query":"mutation { resolveReviewThread(input: {threadId: \"THREAD_NODE_ID\"}) { thread { isResolved } } }"}'
     ```

     (Get review thread node IDs from a GraphQL/REST response that exposes `reviewThreads`)
   - If no: Leaves for you to resolve manually

5. **Extract learnable patterns**:
   - Uses AI judgment to identify substantive lessons
   - Ignores one-off fixes, typos, formatting nitpicks
   - Updates lessons learned with review insights

6. **Offer iteration**:
   "Would you like me to make any other improvements based on these learnings?"

## Lesson Organization

Lessons are categorized by type in `.claude/feedback/lessons-learned.md`:

### Categories

- **Code Style** – Formatting, naming conventions, code organization
- **Architecture** – Design patterns, structure, modularity
- **Testing** – Test coverage, test patterns, edge cases
- **Documentation** – Comments, docstrings, README updates
- **Error Handling** – Exception handling, validation, edge cases
- **Performance** – Optimization patterns, efficiency concerns
- **Security** – Security best practices, vulnerability patterns
- **Other** – Miscellaneous learnings

### Lesson Format

Each lesson captures:

```markdown
### Category: Code Style

**Date:** 2026-03-19
**Context:** API authentication implementation
**Issue:** Used promises instead of async/await
**Fix:** Converted to async/await for better readability
**Pattern:** Prefer async/await over raw promises for cleaner error handling
```

## Examples

### Example 1: Basic Feature Implementation

> Ask Claude: *"Use the human-in-loop-feedback-review skill to add a `/health` endpoint to the Express server."*

**Agent Phase 1**: Implements `/health` endpoint with basic response
**Agent Phase 2**: Commits and asks to create PR → You say no
**Your Review**: You edit to add database connectivity check
**Agent Phase 4**: Learns "Health endpoints should check critical dependencies"
**Iteration**: Agent offers to add Redis check too → You approve

### Example 2: Refactoring with PR Review

> Ask Claude: *"Use the human-in-loop-feedback-review skill to refactor the user service to use the repository pattern."*

**Agent Phase 1-2**: Implements refactor, commits, creates PR
**Your Review**: You add TypeScript interfaces
**Agent Phase 4**: Learns your interface naming conventions
**PR Review**: Reviewer asks for better error handling
**Agent Phase 5**: Addresses PR comments, learns error handling patterns
**Result**: PR approved, lessons recorded for next time

### Example 3: Conversational Feedback

> Ask Claude: *"Use the human-in-loop-feedback-review skill to add pagination to the users API."*

**Agent Phase 1-2**: Implements cursor-based pagination
**Your Feedback**: "Use offset/limit instead, our infrastructure doesn't support cursors well"
**Agent**: Makes changes based on conversation
**Agent Phase 4**: Learns infrastructure constraints, offers to document this decision

## Best Practices

### For Humans

1. **Be specific in feedback**: "Use named exports" vs "fix the exports"
2. **Explain the why**: "Add error handling because this API is unreliable"
3. **Iterate as needed**: Don't settle for "good enough" – keep iterating
4. **Review project lessons**: Periodically review `.claude/feedback/lessons-learned.md` to prune or update
5. **Give conversational feedback**: Don't just edit – explain your reasoning

### For Agent

The agent will:

1. **Always read lessons first**: Never skip reading lessons learned before implementing
2. **Ask, don't assume**: When uncertain, use AskUserQuestion
3. **Focus on patterns**: Extract generalizable lessons, not one-off fixes
4. **Keep lessons concise**: Each lesson should be actionable and clear
5. **Judge review comments wisely**: Only extract learnable patterns, not nitpicks
6. **Be humble**: Present changes as proposals, not perfect solutions
7. **Track context**: Remember what was tried and why it didn't work

## Advanced Usage

### Working with Multiple PRs

When juggling multiple PRs:

```bash
# Switch branches, then ask Claude to invoke the skill for each PR
git checkout feature/auth
# → "Use the human-in-loop-feedback-review skill to address PR #123 review comments."

git checkout feature/payments
# → "Use the human-in-loop-feedback-review skill to address PR #124 review comments."
```

### Team Lessons Management

Review and curate project lessons periodically:

```bash
# Review lessons with team
cat .claude/feedback/lessons-learned.md

# Remove outdated lessons manually
# Commit cleaned-up lessons
git add .claude/feedback/lessons-learned.md
git commit -m "docs: update lessons learned"

# Ensure lessons file is tracked by git (not in .gitignore)
git check-ignore .claude/feedback/lessons-learned.md
# If output shows the path, remove it from .gitignore so the team can share lessons
```

### Debugging GitHub Auth

If PR review features fail:

```bash
# Check gh CLI auth
gh auth status

# Test API token (host-aware)
gh api user

# Re-authenticate
gh auth login
```

## Troubleshooting

### "Cannot find lessons learned file"

**Solution**: The file will be created automatically on first use. This is expected.

### "Git diff shows no changes"

**Possible causes**:
- You haven't made any edits yet
- Changes not saved in IDE
- Wrong commit SHA tracked

**Solution**: Save all files and say "done" again.

### "Merge conflicts during iteration"

**Possible causes**:
- Human edited same lines the agent is trying to modify
- Multiple iterations with overlapping changes
- Manual commits mixed with agent commits

**Solution**:
1. Run `git status` to identify conflicted files
2. Resolve conflicts manually in your IDE
3. Stage resolved files: `git add <files>`
4. Commit the resolution: `git commit -m "Resolve merge conflicts"`
5. Say "done" to continue the workflow

**Prevention**: Keep iterations focused on distinct parts of the codebase, or let the agent handle all code changes.

### "Dirty working tree at start"

**Solution**: The agent will detect this in Phase 1 and offer options:
- **Stash**: `git stash push -m "WIP before feedback loop"`
- **Commit**: Create a WIP commit first
- **Abort**: Stop and let you clean up manually

### "GitHub API rate limit exceeded"

**Solution**:
- Use `gh` CLI instead (higher rate limits)
- Wait an hour for rate limit reset
- Use authenticated requests (both methods support auth)

### "Cannot resolve review threads"

**Possible causes**:
- Missing permissions on token
- Thread already resolved
- PR in different repository

**Solution**:
- Ensure token has `repo` scope
- Manually verify thread status on GitHub
- Confirm PR URL is correct

## Tips

1. **Start small**: First iteration can be a rough draft – you'll refine it together
2. **Use conversations**: Explaining your reasoning helps the agent learn better
3. **Don't delete lessons**: Update them instead – shows evolution of thinking
4. **Commit often**: Smaller commits make diff-based learning more precise
5. **Review memory**: Use `/memory` in Claude Code to see what's been learned
6. **Share project lessons**: Commit `.claude/feedback/lessons-learned.md` so team benefits

## Related Skills

- **simplify**: Use after iterations to refactor and improve code quality
- **commit**: Create standalone commits when not using feedback loop
- **create-pr**: Create PRs independently without feedback loop

## Notes

- Lessons in `.claude/feedback/lessons-learned.md` are shared via git
- Personal preferences go to auto memory (private to you)
- Agent uses judgment to decide what's a learnable pattern vs one-off fix
- Iterations can continue indefinitely – stop when satisfied
- Works with any git workflow (feature branches, trunk-based, etc.)
