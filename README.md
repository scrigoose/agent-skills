# agent-skills
Agent skills for generic software development with AI.

| Skill | Purpose |
|---|---|
| [`/interview`](skills/interview/SKILL.md) | Settle the decisions behind an idea, problem or design, and record them |
| [`/create-spec`](skills/create-spec/SKILL.md) | Create or update a spec based on those decisions |

Both run only when you type them, and keep a domain glossary and ADRs up to date.

## Install

For Claude Code, from the root of this repository:

```sh
mkdir -p ~/.claude/skills
cp -RL skills/* ~/.claude/skills/
```

Copy, don't symlink: Claude Code treats files behind a symlink as outside the allowed directories. Run the command again after changing a skill.
