# code-tutor

A [Cursor](https://cursor.com) / [Claude Code](https://docs.anthropic.com/en/docs/claude-code) agent skill that turns every coding task into an interactive HTML lesson for beginners.

While the agent works, you read a lesson built from **this repo's actual files and plan** — not generic tutorials. Phase 1 opens before the first edit; Phase 2 updates the same page when the task finishes (quiz, try-it exercise, final code).

## Install

### Cursor (project skill)

```bash
git clone https://github.com/serafinsanchez/code-tutor.git .claude/skills/code-tutor
# or copy the folder into .cursor/skills/code-tutor for Cursor-native paths
```

Or download [`code-tutor.skill`](https://github.com/serafinsanchez/code-tutor/releases/latest/download/code-tutor.skill) and import it through Cursor's skill UI.

### Claude Code (personal or project)

```bash
# project-local
mkdir -p .claude/skills && git clone https://github.com/serafinsanchez/code-tutor.git .claude/skills/code-tutor

# personal (~/.claude/skills/)
git clone https://github.com/serafinsanchez/code-tutor.git ~/.claude/skills/code-tutor
```

### Make it automatic

Add to your project's `CLAUDE.md` or `AGENTS.md`:

```
At the start of any substantive coding task, use the code-tutor skill: generate and open the Phase 1 lesson before making edits, and complete Phase 2 when the task is done.
```

## What you get

- **Phase 1 (before coding):** Plan, concept walkthroughs with real code excerpts, prediction prompts, glossary — opened in your browser while the agent works.
- **Phase 2 (after coding):** Updated excerpts, answered predictions, quiz, and a safe "try it yourself" exercise in the repo.

Lessons are saved to `.lessons/` in the project root (add `.lessons/` to `.gitignore` if you don't want them committed).

## Contents

```
├── SKILL.md                    # Agent instructions
└── assets/
    └── lesson-template.html    # Self-contained lesson template (offline, no CDN)
```

## License

MIT
