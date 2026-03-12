# Skills Routing Reference
> This document tells the agent which skills to load for which tasks.
> Lives in `_brain/` — read this before starting any build or content task.

---

## Two Skill Libraries

### Library 1 — Agency Agents
**Local path:** `./skills/agency-agents/`
Specialist personas with defined processes and deliverables.
Skills extracted from [github.com/msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)

### Library 2 — Core Skills (Antigravity Awesome Skills)
**Local path:** `./skills/core/`
Community-curated technical skills covering frameworks, tools, and workflows.
Skills extracted from [github.com/sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills)

---

## Routing Rules — Load These Automatically

### Brainstorming / Designing Frontend UI
```
agency-agents/engineering-frontend-developer
antigravity-awesome-skills/frontend-design
antigravity-awesome-skills/frontend-dev-guidelines
antigravity-awesome-skills/web-design-guidelines
```

### Frontend / UI Builds
```
agency-agents/engineering-frontend-developer
antigravity-awesome-skills/nextjs-best-practices
antigravity-awesome-skills/react-best-practices
antigravity-awesome-skills/tailwind-patterns
antigravity-awesome-skills/frontend-design
antigravity-awesome-skills/frontend-dev-guidelines
```

### Client Website
```
agency-agents/engineering-frontend-developer
agency-agents/design-brand-guardian
antigravity-awesome-skills/nextjs-best-practices
antigravity-awesome-skills/frontend-design
antigravity-awesome-skills/scroll-experience
antigravity-awesome-skills/web-design-guidelines
Check _brain/playbooks/ for [client-name]-design-system.md before writing any UI code
```

### App Build from Scratch (MVP / Full Stack)
```
agency-agents/engineering-rapid-prototyper
antigravity-awesome-skills/app-builder
antigravity-awesome-skills/micro-saas-launcher
antigravity-awesome-skills/nextjs-supabase-auth
antigravity-awesome-skills/backend-dev-guidelines
antigravity-awesome-skills/database-design
antigravity-awesome-skills/postgres-best-practices
Follow ICM stages: Stage 01 → 02 → 03
```

### n8n Automation / Workflow
```
antigravity-awesome-skills/workflow-automation
antigravity-awesome-skills/zapier-make-patterns
antigravity-awesome-skills/api-patterns
antigravity-awesome-skills/email-systems
```

### Supabase / Auth / Database
```
antigravity-awesome-skills/nextjs-supabase-auth
antigravity-awesome-skills/postgres-best-practices
antigravity-awesome-skills/database-design
```

### Deployment
```
antigravity-awesome-skills/vercel-deployment  (swap for your platform if different)
antigravity-awesome-skills/verification-before-completion
antigravity-awesome-skills/deployment-procedures
agency-agents/testing-reality-checker
antigravity-awesome-skills/lint-and-validate
```

### Debugging / Bug Fixing
```
antigravity-awesome-skills/systematic-debugging
agency-agents/testing-reality-checker
antigravity-awesome-skills/verification-before-completion
After fixing: log solution to _brain/patterns/
```

### Code Review Before Deploy
```
agency-agents/testing-reality-checker
antigravity-awesome-skills/code-review-checklist
antigravity-awesome-skills/production-code-audit
antigravity-awesome-skills/verification-before-completion
```

### Complex Architectural Decision
```
antigravity-awesome-skills/software-architecture
antigravity-awesome-skills/senior-architect
antigravity-awesome-skills/senior-fullstack
Follow ICM Stage 02 (Spec/Planning) before Stage 03
Log decision to _brain/decisions/
```

### Performance Optimization
```
antigravity-awesome-skills/web-performance-optimization
antigravity-awesome-skills/performance-profiling
antigravity-awesome-skills/react-best-practices
```

### SEO
```
antigravity-awesome-skills/seo-fundamentals
antigravity-awesome-skills/seo-audit
antigravity-awesome-skills/schema-markup
antigravity-awesome-skills/programmatic-seo
agency-agents/marketing-seo-specialist
```

### Content Writing / Social Posts / Copywriting
```
agency-agents/marketing-content-creator
antigravity-awesome-skills/content-creator
antigravity-awesome-skills/copywriting
antigravity-awesome-skills/social-content
```

### X / Twitter Strategy
```
agency-agents/marketing-twitter-engager
antigravity-awesome-skills/social-content
```

### Product Launch Strategy
```
antigravity-awesome-skills/launch-strategy
antigravity-awesome-skills/free-tool-strategy
antigravity-awesome-skills/marketing-psychology
antigravity-awesome-skills/pricing-strategy
agency-agents/marketing-content-creator
agency-agents/marketing-growth-hacker
```

### Email Sequences / Outreach
```
antigravity-awesome-skills/email-sequence
antigravity-awesome-skills/email-systems
antigravity-awesome-skills/copywriting
```

### Brand Consistency
```
agency-agents/design-brand-guardian
agency-agents/design-ui-designer
antigravity-awesome-skills/web-design-guidelines
antigravity-awesome-skills/mobile-design
```

### Documentation / README Writing
```
antigravity-awesome-skills/writing-skills
antigravity-awesome-skills/documentation-templates
antigravity-awesome-skills/api-documentation-generator
```

### MCP / Tool Building
```
antigravity-awesome-skills/mcp-builder
antigravity-awesome-skills/agent-tool-builder
antigravity-awesome-skills/api-patterns
```

### Git / Version Control
```
antigravity-awesome-skills/git-pushing
antigravity-awesome-skills/finishing-a-development-branch
antigravity-awesome-skills/github-workflow-automation
```

---

## Quick Reference Table

| Task | Primary Skill | Supporting Skills |
|---|---|---|
| Brainstorm UI | `frontend-design` | `engineering-frontend-developer`, `web-design-guidelines` |
| Client website | `design-brand-guardian` | `engineering-frontend-developer`, `scroll-experience` |
| Build frontend / UI | `engineering-frontend-developer` | `nextjs-best-practices`, `tailwind-patterns` |
| Build full app | `engineering-rapid-prototyper` | `app-builder`, `nextjs-supabase-auth` |
| Automation | `workflow-automation` | `api-patterns`, `email-systems` |
| Debug a bug | `systematic-debugging` | `testing-reality-checker` |
| Pre-deploy check | `testing-reality-checker` | `production-code-audit`, `lint-and-validate` |
| Architecture decision | `senior-architect` | `software-architecture` |
| Write content | `marketing-content-creator` | `content-creator`, `social-content` |
| Product launch | `launch-strategy` | `marketing-psychology`, `pricing-strategy` |
| Cold outreach | `copywriting` | `email-sequence` |
| SEO work | `seo-fundamentals` | `seo-audit`, `schema-markup` |
| Brand check | `design-brand-guardian` | `web-design-guidelines` |
| Write docs | `writing-skills` | `documentation-templates` |
| Deploy | `vercel-deployment` | `verification-before-completion` |

---

## Skills That Exist — Use Situationally

These are in the library but not part of default routing. Load manually when needed.

| Skill | When to use |
|---|---|
| `stripe-integration` | Adding payments to any app |
| `clerk-auth` | Auth alternative to Supabase |
| `browser-automation` | Scraping, automated testing |
| `discord-bot-architect` | Building a community bot |
| `telegram-bot-builder` | Telegram bots / mini apps |
| `analytics-tracking` | Adding analytics layer |
| `i18n-localization` | Multi-language support |
| `react-ui-patterns` | Complex UI component patterns |
| `llm-app-patterns` | Building AI-powered features |
| `rag-implementation` | Adding RAG to an app |
| `prompt-engineering` | Writing better system prompts |
| `context-window-management` | Managing long AI sessions |
| `ab-test-setup` | CRO / conversion testing |
| `scroll-experience` | Scroll-based animations |
| `3d-web-experience` | Three.js / 3D web builds |
| `remotion-best-practices` | Programmatic video with Remotion |
| `algorithmic-art` | Generative art builds |

---

## Rule — After Every Task
- Bug solved → log to `_brain/patterns/[descriptive-name].md`
- Architecture decision made → log to `_brain/decisions/[date]-[topic].md`
- New skill discovered that works well → add it to this routing doc

---

*Last updated: 2026-03-12*
*The master routing lives here. GEMINI.md references this — keep them in sync.*
*Skills are self-contained in `./skills/` — no external repo dependencies.*
