# Claude Code — Dev Workspace Config

> This file is read automatically by Claude Code when opened from the /Dev root.
> It mirrors the rules in .antigravity/rules.md for cross-tool compatibility.

---

## Before Every Task
1. Read `_brain/stack.md` — know the stack and preferences
2. Read relevant files in `_brain/patterns/` — avoid known broken routes
3. Read relevant files in `_brain/decisions/` — understand why past choices were made
4. Read relevant files in `_brain/wins/` — know what worked well, repeat it
5. If this is a client project, check `_brain/clients/[client-name].md` if it exists
6. If building a client website, check `_brain/playbooks/` for a matching design system file and read it before writing any UI code

---

## During Every Task
- Follow the stack in `_brain/stack.md` — don't introduce tools outside it without asking
- Prefer simple, working solutions over clever ones
- If you're about to do something that feels like a workaround, check `_brain/patterns/` first
- If the task involves brainstorming or designing frontend UI — apply frontend-design principles before responding

---

## After Every Task — Full Learning Capture

> At the end of every session, ask: what happened here that should be logged? Run through the capture checklist before closing.

- Bug solved → `_brain/patterns/[descriptive-name].md`
- Tech decision made → `_brain/decisions/[YYYY-MM-DD]-[topic].md`
- Something worked really well → `_brain/wins/[descriptive-name].md`
- Reusable component built → `_brain/components/[component-name].md`
- Prompt pattern that worked → `_brain/prompts/[descriptive-name].md`
- Client feedback noted → `_brain/clients/[client-name].md`

Full log formats are in `.antigravity/rules.md`.

---

## For App Builds — ICM Stages
Follow in order. Do not skip.

- **Stage 01 — Script / Brief:** understand what we're building and why
- **Stage 02 — Spec:** define components, routes, data models, edge cases
- **Stage 03 — Build:** execute against the spec

Each stage must have a clear output before moving to the next.

---

## Code Style
- Follow stack defined in `_brain/stack.md`
- Keep components small and single-purpose
- No unnecessary dependencies
- Check OS in stack.md for shell preference

---

*Synced with .antigravity/rules.md — keep both in alignment.*
