# Decision: Self-Contained Skills Library in BrainRoot

**Date:** 2026-03-12  
**Status:** Implemented  

## Decision

Move all skill files into the BrainRoot repo instead of relying on global installs at `~/.gemini/` and `~/.antigravity/`. This makes the repo fully portable and eliminates external system dependencies.

## What Was Done

- Created `skills/agency-agents/` — 9 agency-agent skills, renamed to match routing convention (`engineering-*`, `design-*`, `marketing-*`, `testing-*`)
- Created `skills/core/` — 67 core skills extracted from `sickn33/antigravity-awesome-skills`
- Updated `GEMINI.md` paths: `./skills/agency-agents/` and `./skills/core/`
- Updated `_brain/skills-routing.md` paths to match
- Verified 0 missing skills, 0 stale external path references

## Sources

- Agency agents: [github.com/msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) — copied from local install at `C:\Users\enrom\.gemini\antigravity\skills\`
- Core skills: [github.com/sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) — cloned temporarily and deleted after extraction

## Naming Decision

Agency-agent destination folders use the routing convention from `skills-routing.md` (`engineering-frontend-developer`, not `agency-frontend-developer`). Core skills keep their original names unchanged.

## Tradeoffs

- Skills won't auto-update when upstream repos change — this is intentional (stability over freshness)
- To update a skill, manually copy the new version from source into the relevant subfolder

## Skills Included

**agency-agents (9):** engineering-frontend-developer, engineering-rapid-prototyper, design-brand-guardian, design-ui-designer, marketing-content-creator, marketing-twitter-engager, marketing-seo-specialist, marketing-growth-hacker, testing-reality-checker

**core (67):** All skills referenced in `_brain/skills-routing.md` including active routing rules and situational-use table.
