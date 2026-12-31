---
name: code-tutor
description: Generate an interactive HTML lesson that teaches the user (a coding beginner) about the specific task the agent is working on in this repo, using the repo's actual code and tech stack. The lesson is created and opened BEFORE the coding work starts, so the user reads it while the agent works, then it's updated when the task finishes. Use this skill whenever the user asks to "teach me", "explain what you're doing", "make a lesson", "help me learn", or mentions learning while agents work. Also use it automatically at the START of any substantive coding task (new feature, bug fix, refactor, config change) when this skill is installed — the user has it installed precisely because they want a lesson during every task, even if they don't ask. Do NOT produce generic tutorials; the lesson must be built from the actual files, functions, and plan of the current session.
---

# Code Tutor

Turn the task you're about to do into a one-page interactive HTML lesson for a beginner, open it in their browser BEFORE you start coding, then update it when you finish. The user is learning software development by watching agents work, and the agent's working time is their reading time. If the lesson only appears after the task, you've failed the core purpose.

## The two rules that matter

1. **Lesson first, code second.** Phase 1 of the lesson must be generated and opened before you make your first edit. Keep Phase 1 generation fast: under ~2 minutes of effort, built from your plan and the repo's existing code.
2. **Everything must come from this session and this repo.** If a paragraph could appear in a random "Intro to Python" tutorial, delete it. Anchor every concept to a real file path, real function name, or a real decision in your plan. Teach general concepts *through* the specific code, never instead of it.

Bad: "React hooks let you use state in function components. useState returns a pair..."
Good: "In `src/hooks/useCart.ts` line 12, there's `useState<CartItem[]>([])`. I'm about to change this. Let's unpack why the cart starts as an empty array first..."

## Workflow

### Phase 1 — Before coding: the "what I'm about to do" lesson

Do this right after you've formed your plan, before your first edit.

**Gather (fast):**
- The task in one plain-English sentence.
- Your plan: which files you'll touch, what you'll change, why.
- The stack: check `package.json`, `requirements.txt`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `Gemfile`, framework configs. Note languages, frameworks, test tools.
- The current code you're about to change. This is your Phase 1 teaching material — the "before" picture exists even though the "after" doesn't yet.

**Keep secrets out.** Never excerpt `.env` files, credentials, keys, or customer data. If a line you need contains a secret, replace the value with `"<redacted>"`. Lessons can end up committed or shared.

**Choose 2 to 4 teaching concepts** a beginner needs to understand this specific work. Rank by (a) how central to the task, (b) how likely they'll see it again. Depth over coverage. Skip anything the task doesn't touch.

**Build the page** by copying `assets/lesson-template.html` into `.lessons/` (see commands below), then editing the placeholders in the copy. Don't retype the template: its CSS and script never change, and regenerating them delays the lesson. It's self-contained and works offline; keep classes, structure, and the script block intact. Phase 1 fills in:

1. **Header** — specific title ("How We're Adding Pagination to the Orders API", never "Learning Python"), date, stack badges.
2. **Status banner** — keep the template's `.status` banner set to "Agent is working — this page refreshes itself. The quiz and final code appear when the task is done." Keep the `<meta http-equiv="refresh" content="30">` tag so the open tab picks up your Phase 2 update automatically.
3. **What's happening** — 3 to 5 plain-English sentences: the goal, the files involved, the plan.
4. **The plan** — the template's numbered `.plan` list: each step in beginner terms with the file it touches.
5. **Concept sections** (one per concept), each with: a short beginner explanation, one everyday analogy, a real excerpt of the *current* code from the repo (file path in the block header, trimmed to 5-25 relevant lines), 3-6 line annotations via the template's `.annotation` rows, and a "why this way?" note about the upcoming decision or trade-off.
6. **While you read** — 2 or 3 prediction prompts ("Before the update arrives: what do you think happens if page is 0? Scroll down later to check."). These give the user something active to do while waiting.
7. **Glossary** — every jargon term used, one sentence each, alphabetized.

Leave the template's final code, quiz, and try-it sections in place but inside the `#phase2` container, which starts hidden with the "coming when the task finishes" placeholder visible.

**Open it** (see commands below), then start the actual coding task. Tell the user in one sentence that the lesson is open and covers X while you work.

### Phase 2 — After coding: update the lesson in one step

The open tab reloads every 30 seconds, so it can load the page between two of your edits. If the refresh tag is already gone at that moment, the tab is stuck on a half-finished lesson. Make all Phase 2 edits on a draft copy, then move it over the original once:

```bash
cp ".lessons/<filename>.html" ".lessons/<filename>.draft.html"
# make every Phase 2 edit in the draft, then:
mv -f ".lessons/<filename>.draft.html" ".lessons/<filename>.html"
```

In the draft:

- Flip the status banner to done state (template docs show how: add class `done`, change text to "Task complete — final code, quiz, and exercise below"). Remove the `<meta http-equiv="refresh">` tag.
- Leave concept excerpts the task changed as the "before" picture, add "before the change" to the block header, and add a short note under each saying what changed and pointing to the final code. For the rest, recheck the line numbers, since your edits may have shifted them. Don't rewrite sections that are still accurate.
- Answer the "While you read" prediction prompts inline.
- Fill and unhide `#phase2`, and delete `#phase2-placeholder`:
  - **The final code**: the new or changed code that matters most, copied from the files as they are now, with real paths, line numbers, and line notes. Trim each block to about 25 lines and use 3 blocks at most. Always include this, even when the concept excerpts didn't change.
  - **Quiz** — 3 to 5 multiple-choice questions with instant feedback (template JS handles it). Questions must reference the actual final code, not textbook trivia. Each wrong answer's feedback (the `.fb` span inside the option) explains why it's wrong. Vary which option is correct.
  - **Try it yourself** — one small, safe exercise in this repo with exact file and line, what to observe, and how to undo it by reversing that one edit ("change 20 back to 10"). Never suggest `git checkout`, `restore`, `reset`, or `stash` as the undo: your changes are often still uncommitted, and those commands would delete them.
- Add any new glossary terms.

Do not open the file again after the move; the meta refresh already updated their tab. Just mention the lesson is now complete.

If the task is very long-running, you may optionally do a mid-task update (append a progress note under the plan, keeping the refresh tag) but never let lesson updates slow the real work materially.

## Copy and open commands

Lessons go in `.lessons/` in the repo root, filename `YYYY-MM-DD-HHMM-<short-task-slug>.html`. `<skill-dir>` is the folder containing this SKILL.md:

```bash
mkdir -p .lessons
cp "<skill-dir>/assets/lesson-template.html" ".lessons/<filename>.html"
```

If the repo has a `.gitignore` without `.lessons/`, append it (mention this to the user once).

Open cross-platform:

```bash
f=".lessons/<filename>.html"
case "$(uname -s)" in
  Darwin) open "$f" ;;
  Linux)  xdg-open "$f" >/dev/null 2>&1 || echo "Open manually: $(pwd)/$f" ;;
  *)      start "" "$f" 2>/dev/null || echo "Open manually: $(pwd)/$f" ;;
esac
```

If opening fails (headless, no display), print the absolute path and continue. A failed open is never a failed lesson.

## Making it automatic

If the user wants this on every task without asking, suggest adding to the project's `CLAUDE.md` (or `~/.claude/CLAUDE.md`):

```
At the start of any substantive coding task, use the code-tutor skill: generate and open the Phase 1 lesson before making edits, and complete Phase 2 when the task is done.
```

## Quality bar (self-check)

- Was the page open in the browser before your first code edit? If not, you missed the point.
- Does every code block show a real path from this repo? No invented code, no secrets.
- Can the user undo the exercise without losing any of the task's changes?
- Could the quiz be answered without this task's code? If yes, rewrite it.
- Under ~1500 words of prose. Beginners stop reading long pages.
- Interactive elements intact: don't strip the `<script>` block, rename classes, or (in Phase 1) remove the meta refresh.

Writing level throughout: assume the user knows what a file and a variable are, not much else. Define acronyms on first use. Short sentences. One everyday analogy per concept, max.
