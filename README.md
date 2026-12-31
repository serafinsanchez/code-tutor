# code-tutor

A [Cursor](https://cursor.com) / [Claude Code](https://docs.anthropic.com/en/docs/claude-code) agent skill that turns every coding task into an interactive HTML lesson for beginners.

While the agent works, you read a lesson built from **this repo's actual files and plan** — not generic tutorials. Phase 1 opens before the first edit; Phase 2 updates the same page when the task finishes (quiz, try-it exercise, final code).

## Install

### In one project (Claude Code or Cursor)

Run this from your project's root:

```bash
mkdir -p .claude/skills/code-tutor && curl -fsSL https://github.com/serafinsanchez/code-tutor/archive/refs/heads/main.tar.gz | tar -xz --strip-components=1 -C .claude/skills/code-tutor
```

This copies plain files, so you can commit the skill and your teammates get it too. Don't `git clone` into a project: git treats the clone as an embedded repository, and teammates end up with an empty folder. For Cursor's own path, use `.cursor/skills/code-tutor` instead. Run the command again to update.

In Cursor, you can also download [`code-tutor.skill`](https://github.com/serafinsanchez/code-tutor/releases/latest/download/code-tutor.skill) and import it through the skill UI.

### In all your projects (Claude Code)

```bash
git clone https://github.com/serafinsanchez/code-tutor.git ~/.claude/skills/code-tutor
```

### Make it automatic

Add to your project's `CLAUDE.md` or `AGENTS.md`:

```
At the start of any substantive coding task, use the code-tutor skill: generate and open the Phase 1 lesson before making edits, and complete Phase 2 when the task is done.
```

## What you get

- **Phase 1 (before coding):** Plan, concept walkthroughs with real code excerpts, prediction prompts, glossary — opened in your browser while the agent works.
- **Phase 2 (after coding):** The final code with line notes, answered predictions, quiz, and a safe "try it yourself" exercise in the repo.

- **Lesson memory:** Concepts you've already covered get a one-line reminder instead of a full explanation, and come back later as review questions.

Lessons are saved to `.lessons/` in the project root (the skill adds `.lessons/` to your `.gitignore` if the project has one).

### Lesson memory

`.lessons/memory.md` lists what you've learned in this project. The agent can't see your quiz answers, so tell it when something didn't click ("I missed the question on default arguments") and it will teach that concept again. Edit the file whenever you like, or delete it to start over.

## Contents

```
├── SKILL.md                    # Agent instructions
└── assets/
    └── lesson-template.html    # Self-contained lesson template (offline, no CDN)
```

## License

MIT
