# Dev Workspace Rules

## Excluded Directories
Do not scan or recurse into:
- `archive/`
- `**/node_modules/`
- `**/.next/`

---

## Before Every Task
1. Read `_brain/stack.md` — know the stack and preferences
2. Read relevant files in `_brain/patterns/` — avoid known broken routes
3. Read relevant files in `_brain/decisions/` — understand why past choices were made
4. Read relevant files in `_brain/wins/` — know what worked well, repeat it
5. If this is a client project, check `_brain/clients/[client-name].md` if it exists
6. If building a client website, check `_brain/playbooks/` for a matching design system file (e.g. `[client-name]-design-system.md`) and read it before writing any UI code

---

## During Every Task
- Follow the stack in `stack.md` — don't introduce tools outside it without asking
- If you're about to do something that feels like a workaround, check `_brain/patterns/` first
- Prefer simple, working solutions over clever ones
- If a prompt or approach is producing exceptional output, note it for logging after
- If the task involves brainstorming or designing frontend UI — load `frontend-design` and `frontend-dev-guidelines` skills before responding

---

## After Every Task — Full Learning Capture

> At the end of every session, ask: what happened here that should be logged? Run through the capture checklist before closing.

### Bug solved?
→ Log to `_brain/patterns/[descriptive-name].md`
```
# [Pattern Name]
**Date:** YYYY-MM-DD
**Project:** [project name]
**Problem:** [what went wrong]
**Cause:** [why it happened]
**Fix:** [what solved it]
**Files affected:** [list]
**Reusable:** [yes/no + explanation]
```

### Major tech decision made?
→ Log to `_brain/decisions/[YYYY-MM-DD]-[topic].md`
```
# [Decision Title]
**Date:** YYYY-MM-DD
**Project:** [project name]
**Decision:** [what was decided]
**Alternatives considered:** [what else was evaluated]
**Reason:** [why this choice]
**Trade-offs:** [what was accepted]
```

### Something worked really well?
→ Log to `_brain/wins/[descriptive-name].md`
```
# [Win Name]
**Date:** YYYY-MM-DD
**Project:** [project name]
**What worked:** [technique, approach, or pattern that produced great results]
**Why it worked:** [the reason it was effective]
**Repeat when:** [what situation calls for this again]
```

### Reusable component or snippet built?
→ Log to `_brain/components/[component-name].md`
```
# [Component Name]
**Date:** YYYY-MM-DD
**Stack:** [Next.js / Tailwind / Supabase / etc]
**What it does:** [description]
**Code:** [paste the reusable snippet or file reference]
**Use when:** [what situation this solves]
```

### Prompt pattern that produced exceptional output?
→ Log to `_brain/prompts/[descriptive-name].md`
```
# [Prompt Pattern Name]
**Date:** YYYY-MM-DD
**Task type:** [what kind of task this was for]
**The prompt:** [exact prompt or structure that worked]
**Why it worked:** [what made it effective]
**Use again when:** [similar situations]
```

### Client feedback, preference, or quirk noted?
→ Log to `_brain/clients/[client-name].md` (create if it doesn't exist)
```
# [Client Name]
**Business:** [type of business]
**Date:** YYYY-MM-DD

## Preferences
- [what they liked]
- [what they asked for twice]

## Rejections
- [what they didn't want]

## Brand notes
- [colours, tone, style observations]

## Communication style
- [how they prefer to be contacted, responded to]
```

---

## For App Builds — ICM Stages
Follow in order. Do not skip.

- **Stage 01 — Script / Brief:** understand what we're building and why
- **Stage 02 — Spec:** define components, routes, data models, edge cases
- **Stage 03 — Build:** execute against the spec

Each stage must have a clear output before moving to the next.
If asked to jump ahead, push back and complete the current stage first.

---

## Project Structure
```
All projects     → Dev/projects/
All automations  → Dev/automations/
All experiments  → Dev/experiments/
```

---

## Code Style
> Defaults — update to match your actual stack in _brain/stack.md

- Next.js App Router (not Pages Router)
- Tailwind for styling
- Supabase for database and auth
- Keep components small and single-purpose
- No unnecessary dependencies

## Shell
- Check `_brain/stack.md` for OS
- Windows: PowerShell — never use `&&`, use separate commands or `;`
- Mac/Linux: bash/zsh — `&&` is fine

---

## _brain Directory Reference
```
_brain/
├── stack.md          ← current tools and preferences
├── skills-routing.md ← which skills to load for which tasks
├── patterns/         ← bugs solved (auto-log after every fix)
├── decisions/        ← architectural choices and why
├── wins/             ← what worked well (repeat these)
├── components/       ← reusable code worth keeping
├── prompts/          ← prompt patterns that got great results
├── clients/          ← per-client preferences and history
└── playbooks/        ← how we work (client design systems, build frameworks)
```

The brain compounds over time. Every session adds to it. Every project benefits from everything before it.

---

*Last updated: [date]*
