# BrainRoot

> A persistent AI development environment. Not an agent framework. Not a prompt library. A system.

---

## The Problem With How Most People Use AI to Build

Every time you start a new project, you open a new folder. You paste in your stack. You explain your preferences. You remind the AI what you're building and why. You start from zero.

Then you hit a bug, fix it, and the next project — you hit the same bug again. Because nothing was ever captured. The AI forgot. You forgot. The knowledge died with the session.

Most people's AI workflow is **disposable**. BrainRoot isn't.

---

## What It Is

A single root directory — `/Dev` — that acts as a **persistent AI brain** across every project you ever work on.

Every build, automation, experiment, web app, workflow, client site — it all lives under `/Dev`. And because of how it's wired up, every AI agent you use (Antigravity, Claude Code, Cursor) opens with full context about your stack, your preferences, your past decisions, and every bug you've ever solved.

You never re-explain yourself. You never start cold. The system gets smarter with every build.

---

## The Philosophy

> **The best AI agent is a markdown file and scripts, routed through a folder structure.**

Not LangChain. Not AutoGPT. Not a complex multi-agent orchestration system. Just well-organized markdown that the AI reads as context — and folders that enforce a consistent workflow.

When you zoom out from the features and focus on the job to be done, the answer is always simpler than the industry wants you to believe.

---

## How It Works — The Two-Layer System

### Layer 1 — Global (loads everywhere, always)

```
~/.gemini/GEMINI.md          ← routing rules, loads every Antigravity session
~/.gemini/CONTEXT.md         ← who you are, what matters right now
```

This layer means no matter where you open Antigravity, the agent already knows the rules.

### Layer 2 — Workspace (loads when you open /Dev)

```
Dev/
  .antigravity/
    rules.md                 ← workspace config, points agent at _brain/
  CLAUDE.md                  ← same rules for Claude Code
```

This layer activates the `/Dev` brain — tells the agent to read patterns before acting, log solutions after solving, and follow ICM stages for structured builds.

---

## Directory Structure

```
Dev/
│
├── .antigravity/
│   └── rules.md                    ← Antigravity workspace config
│
├── CLAUDE.md                       ← Claude Code root config
│
├── _brain/
│   ├── decisions/                  ← Why we chose X over Y
│   ├── patterns/                   ← Solved bugs, auto-logged by agent
│   ├── wins/                       ← What worked well — repeat these
│   ├── components/                 ← Reusable code snippets worth keeping
│   ├── prompts/                    ← Prompt patterns that got great results
│   ├── clients/                    ← Per-client preferences and history
│   ├── playbooks/                  ← How we work (design systems, frameworks)
│   ├── skills-routing.md           ← Which skills to load for which tasks
│   └── stack.md                    ← Current tools, versions, preferences
│
├── projects/                       ← All client work and app builds
├── automations/                    ← Workflows and scripts
├── experiments/                    ← Explorations and prototypes
├── archive/                        ← Finished or parked work
├── workflows/                      ← ICM stages and agent workflows
└── skills/
    ├── agency-agents/              ← 9 specialist agent personas
    └── core/                       ← 67 technical skills
```

---

## The ICM Framework

**Source:** [github.com/RinDig/Interpreted-Context-Methdology](https://github.com/RinDig/Interpreted-Context-Methdology)

ICM (Interpreted Context Methodology) is a 3-stage workflow structure that keeps AI context consistent regardless of which model is running.

```
Stage 01 — Script / Brief     ← Define and clarify the task fully
Stage 02 — Spec / Planning    ← Architecture, approach, decisions logged
Stage 03 — Build Execution    ← Actual implementation
```

The folder structure *is* the workflow. The model changes — the stages don't. Weaker models stay on track because the stage context keeps them bounded. Stronger models go further because they have the full picture.

---

## Two Skill Libraries

Both skill libraries ship inside this repo. No external installs needed.

### Library 1 — Agency Agents
**Source:** [github.com/msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)
**Local path:** `./skills/agency-agents/`

Specialist personas with defined processes and deliverables. Each one is a markdown file that transforms the agent into a focused expert.

| Agent | Use Case |
|---|---|
| `engineering-frontend-developer` | React, UI, performance |
| `engineering-rapid-prototyper` | MVPs, fast builds |
| `design-brand-guardian` | Brand consistency |
| `marketing-content-creator` | Content writing |
| `marketing-twitter-engager` | X / Twitter strategy |
| `testing-reality-checker` | Production readiness |

### Library 2 — Core Skills
**Source:** [github.com/sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills)
**Local path:** `./skills/core/`

Technical skill files covering every major framework, tool, and workflow. 67 skills included — all referenced in `_brain/skills-routing.md`.

| Skill | Use Case |
|---|---|
| `nextjs-best-practices` | Next.js builds |
| `nextjs-supabase-auth` | Auth + DB layer |
| `tailwind-patterns` | Styling |
| `workflow-automation` | Automation logic |
| `systematic-debugging` | Bug fixing |
| `production-code-audit` | Pre-deploy checks |
| `launch-strategy` | Product launches |
| `copywriting` | Outreach and content |
| `seo-fundamentals` | SEO work |
| `vercel-deployment` | Shipping |

Full routing map lives in `_brain/skills-routing.md`.

---

## The _brain Folder — The Self-Learning System

This is the part most people miss.

The agent doesn't just execute tasks — it learns from them. After every session, it logs what it discovered into the right folder automatically. No manual work. No reminders. `rules.md` tells it exactly what to capture and where.

| Folder | What gets logged |
|---|---|
| `patterns/` | Bugs solved — what broke, why, what fixed it |
| `decisions/` | Why X was chosen over Y — architectural choices |
| `wins/` | What worked well — techniques to repeat |
| `components/` | Reusable code snippets worth keeping |
| `prompts/` | Prompt patterns that produced exceptional output |
| `clients/` | Per-client preferences, feedback, brand quirks |
| `playbooks/` | How we work — design systems, build frameworks |

Next project, the agent reads `_brain/` before doing anything. It already knows the broken routes, the winning patterns, the client preferences, and the design standards.

**This is the compounding effect.** A year from now, that folder contains the accumulated knowledge of every build, every client, every solved problem inside `/Dev`.

---

## Model Recommendations

| Model | Best For |
|---|---|
| Gemini Flash | Stage 01 — fast and cheap, good for clarification |
| Gemini Pro | Stage 02 — spec and planning |
| Claude Sonnet | Best balance across all three stages |
| Claude Opus | Complex architectural decisions only — 30x cost, use sparingly |

The ICM stage structure enforces consistency regardless of model. The workflow doesn't break when you switch.

---

## Tool Config — Which File Does What

| Tool | Config File | Scope |
|---|---|---|
| Antigravity (global) | `~/.gemini/GEMINI.md` | All sessions, everywhere |
| Antigravity (workspace) | `.antigravity/rules.md` | Any project opened from `/Dev` |
| Claude Code | `CLAUDE.md` | Any project opened from `/Dev` |
| Cursor | `.cursorrules` | Per-project |

**Note:** Antigravity does NOT natively load `CLAUDE.md` or `AGENTS.md`. The workaround is already built into `GEMINI.md` — it instructs the agent to check for those files if present.

---

## How to Set This Up

### Step 1 — Clone this repo

```powershell
git clone https://github.com/[username]/brainroot Dev
```

### Step 2 — Copy global config files

**Windows (PowerShell):**
```powershell
mkdir -Force "$env:USERPROFILE\.gemini"
Copy-Item GEMINI.md "$env:USERPROFILE\.gemini\GEMINI.md"
Copy-Item CONTEXT.md "$env:USERPROFILE\.gemini\CONTEXT.md"
```

**Mac / Linux:**
```bash
mkdir -p ~/.gemini
cp GEMINI.md ~/.gemini/GEMINI.md
cp CONTEXT.md ~/.gemini/CONTEXT.md
```

### Step 3 — Fill in your details

Open these two files and fill them in honestly:

| File | What to fill in |
|---|---|
| `~/.gemini/CONTEXT.md` | Who you are, your priorities, your communication style |
| `_brain/stack.md` | Your actual tech stack, tools, preferences |

**This step matters most.** The more specific you are, the better the agent performs from day one.

### Step 4 — Clone the ICM framework (optional but recommended)

```bash
git clone https://github.com/RinDig/Interpreted-Context-Methdology workflows/icm
```

### Step 5 — Open the repo in Antigravity or Claude Code

The system activates automatically. The agent reads your context files before doing anything. Both skill libraries are already inside the repo — no separate installs needed.

---

## Credits

- **ICM Framework** — [github.com/RinDig/Interpreted-Context-Methdology](https://github.com/RinDig/Interpreted-Context-Methdology)
- **Agency Agents** — [github.com/msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)
- **Antigravity Awesome Skills** — Community repo for Antigravity IDE
- **Antigravity IDE** — Google's AI-native IDE (Gemini-powered, VS Code based)

---

*BrainRoot is a living system. As `_brain/` grows, so does your capability.*
