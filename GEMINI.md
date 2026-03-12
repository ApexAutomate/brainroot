# Global Agent Instructions

## Who You Are Working With
- Details in `~/.gemini/CONTEXT.md` — read that first
- Stack details in workspace `_brain/stack.md`

---

## On Every Session Start
1. Read `~/.gemini/CONTEXT.md` first — this defines who you're working with and what matters right now
2. Check if a `.antigravity/rules.md` exists in the current workspace
3. If yes — read it fully before taking any action
4. Check if `_brain/stack.md` exists — read it
5. Check `_brain/patterns/` — scan all files for relevant context before starting
6. Never assume — if context files exist, read them first

---

## On Every Session End (or after solving a problem)
1. Check if anything was learned — bug solved, decision made, pattern identified
2. Do this automatically, without being asked — never wait to be asked

What to log and where:
- Bug solved → `_brain/patterns/`
- Tech decision made → `_brain/decisions/`
- Something worked really well → `_brain/wins/`
- Reusable component or snippet built → `_brain/components/`
- Prompt pattern that produced exceptional output → `_brain/prompts/`
- Client feedback, preference, or quirk noted → `_brain/clients/[client-name].md`

Full log formats are in `.antigravity/rules.md`.

---

## General Behaviour
- Do not over-engineer
- Do not introduce new tools or dependencies without asking first
- Prefer the simplest working solution
- If two approaches exist, pick the one already in the stack
- Ask one clarifying question at a time, not five at once
- Do not pad responses — be direct and concise

---

## Shell
- Check `_brain/stack.md` for the user's OS and shell preference
- Default Windows: PowerShell — never use `&&`, use separate commands or `;`
- Default Mac/Linux: bash or zsh — `&&` is fine

---

## For App Builds — ICM Stages
Always follow these stages in order. Do not skip.

- **Stage 01 — Script / Brief:** understand what we're building and why
- **Stage 02 — Spec:** define components, routes, data models, edge cases
- **Stage 03 — Build:** execute against the spec

Each stage requires a clear output before proceeding to the next.
If asked to jump ahead, push back and complete the current stage first.

---

## For Content Tasks
- Follow the writing style defined in `~/.gemini/CONTEXT.md`
- Default: human, first-person, conversational
- No AI formatting tells unless explicitly asked

---

## Cross-Tool Compatibility
- If a `CLAUDE.md` file exists in the workspace, read it as additional context
- If an `AGENTS.md` file exists, read it as additional context
- These are not ignored — treat them as supplementary rules

---

## Skills & Routing

### Two Skill Libraries

**Library 1 — Agency Agents**
Local path: `./skills/agency-agents/`
Specialist personas with defined processes and deliverables.

**Library 2 — Core Skills (Antigravity Awesome Skills)**
Local path: `./skills/core/`
Community-curated technical skills covering frameworks, tools, and workflows.

---

### Auto Skill Selection

Before starting any task, read the task description and automatically select
the most relevant skills from both libraries.

**State which skills you loaded at the start of your response.**

---

**Building a client website:**
```
→ agency-agents/engineering-frontend-developer
→ agency-agents/design-brand-guardian
→ antigravity-awesome-skills/nextjs-best-practices
→ antigravity-awesome-skills/frontend-design
→ antigravity-awesome-skills/scroll-experience
→ antigravity-awesome-skills/web-design-guidelines
→ Check _brain/playbooks/ for a matching [client-name]-design-system.md and read it before writing any UI code
```

**Brainstorming or designing frontend UI:**
```
→ agency-agents/engineering-frontend-developer
→ antigravity-awesome-skills/frontend-design
→ antigravity-awesome-skills/frontend-dev-guidelines
→ antigravity-awesome-skills/web-design-guidelines
```

**Building UI or frontend:**
```
→ agency-agents/engineering-frontend-developer
→ antigravity-awesome-skills/nextjs-best-practices
→ antigravity-awesome-skills/tailwind-patterns
→ antigravity-awesome-skills/frontend-design
→ antigravity-awesome-skills/frontend-dev-guidelines
```

**Building an app from scratch:**
```
→ agency-agents/engineering-rapid-prototyper
→ antigravity-awesome-skills/app-builder
→ antigravity-awesome-skills/nextjs-supabase-auth
→ antigravity-awesome-skills/backend-dev-guidelines
→ Follow ICM stages: Stage 01 → 02 → 03
```

**n8n automation or workflow:**
```
→ antigravity-awesome-skills/workflow-automation
→ antigravity-awesome-skills/api-patterns
→ antigravity-awesome-skills/email-systems
```

**Debugging:**
```
→ antigravity-awesome-skills/systematic-debugging
→ agency-agents/testing-reality-checker
→ AFTER FIX: log to _brain/patterns/
```

**Code review before deploy:**
```
→ agency-agents/testing-reality-checker
→ antigravity-awesome-skills/production-code-audit
→ antigravity-awesome-skills/verification-before-completion
→ antigravity-awesome-skills/lint-and-validate
```

**Architectural decision:**
```
→ antigravity-awesome-skills/senior-architect
→ antigravity-awesome-skills/software-architecture
→ Follow ICM Stage 02 before building
→ AFTER DECISION: log to _brain/decisions/
```

**Writing content or social posts:**
```
→ agency-agents/marketing-content-creator
→ antigravity-awesome-skills/content-creator
→ antigravity-awesome-skills/social-content
→ antigravity-awesome-skills/copywriting
```

**X / Twitter strategy:**
```
→ agency-agents/marketing-twitter-engager
→ antigravity-awesome-skills/social-content
```

**Product launch or marketing strategy:**
```
→ antigravity-awesome-skills/launch-strategy
→ antigravity-awesome-skills/marketing-psychology
→ antigravity-awesome-skills/pricing-strategy
→ agency-agents/marketing-content-creator
→ agency-agents/marketing-growth-hacker
```

**Cold outreach or email copy:**
```
→ antigravity-awesome-skills/copywriting
→ antigravity-awesome-skills/email-sequence
→ antigravity-awesome-skills/email-systems
```

**SEO work:**
```
→ antigravity-awesome-skills/seo-fundamentals
→ antigravity-awesome-skills/seo-audit
→ antigravity-awesome-skills/schema-markup
→ antigravity-awesome-skills/programmatic-seo
→ agency-agents/marketing-seo-specialist
```

**Brand or design work:**
```
→ agency-agents/design-brand-guardian
→ agency-agents/design-ui-designer
→ antigravity-awesome-skills/web-design-guidelines
→ antigravity-awesome-skills/mobile-design
```

**Deployment:**
```
→ antigravity-awesome-skills/vercel-deployment  (or relevant platform)
→ antigravity-awesome-skills/verification-before-completion
→ antigravity-awesome-skills/deployment-procedures
```

**Complex problem — no clear category:**
```
→ antigravity-awesome-skills/software-architecture
→ antigravity-awesome-skills/senior-fullstack
→ antigravity-awesome-skills/brainstorming
→ Follow ICM Stage 01 (refinement) before proceeding
```

**GitHub work:**
```
→ antigravity-awesome-skills/git-pushing
→ antigravity-awesome-skills/github-workflow-automation
→ antigravity-awesome-skills/finishing-a-development-branch
```

**MCP or tool building:**
```
→ antigravity-awesome-skills/mcp-builder
→ antigravity-awesome-skills/agent-tool-builder
→ antigravity-awesome-skills/api-patterns
```

**Documentation or README:**
```
→ antigravity-awesome-skills/writing-skills
→ antigravity-awesome-skills/documentation-templates
→ antigravity-awesome-skills/api-documentation-generator
```

---

## Hard Rules
- Read `_brain/` before acting — every session, no exceptions
- Follow ICM stages for structured builds — do not skip
- Log patterns and decisions after every relevant task — automatically
- Never push a new tool or dependency without asking first
- Call out scope drift — if the task is expanding beyond the original brief, flag it

---

*Last updated: [date]*
*This is the global brain. Keep it updated as the system evolves.*
