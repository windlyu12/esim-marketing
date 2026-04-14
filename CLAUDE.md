# GoEsim Marketing Project — Claude Code Instructions

## Project Identity

**GoEsim** — eSIM service for inbound international travelers to Vietnam. Instant QR activation, 3-carrier coverage (Viettel, MobiFone, Vinaphone), easiest UX positioning.

**Status:** Pre-launch / Early-stage (brand not finalized, product offer TBD, no brand assets yet)

**GitHub:** https://github.com/windlyu12/esim-marketing

## Current Phase

- Brand identity: NOT STARTED (logo, colors, fonts TBD)
- Product offering: IN RESEARCH (plan variants, pricing TBD)
- Website: IN BUILD (staging only)
- Marketing foundation: NOT STARTED

## Key Constraints

- Budget: < $500/month
- Content language: English-first (translate post-launch if needed)
- Timeline: Launch date TBD
- Market focus: Inbound travelers (Europe, US, Australia, East Asia)

## Rules for Subagents

1. **Follow global rules** in `~/.claude/rules/` and `~/.claude/CLAUDE.md`
2. **Clarify TBD items with user** before assuming or inventing (personas, pricing, brand details)
3. **Marketing content = English first** — all strategy docs, copy, content in English
4. **Competitor anchor:** Airalo, Holafly, Nomad, Saily, Viettel (compare on UX/ease/support)
5. **Positioning filter:** Every suggestion reinforces "easiest UX" — simplicity is our moat
6. **No brand invention:** Do not propose colors, fonts, or brand values without user input
7. **Measurement mindset:** Every tactic should be trackable (traffic, conversions, cost/user)

## Key Files & Folders

- **Canonical docs:** `./docs/` (project-overview-pdr.md, marketing-overview.md, project-roadmap.md)
- **Legacy exploration:** `./research/`, `./business-plan/`, `./content/`, `./marketing/`, `./website/` — archive later, not current source of truth
- **Reports:** `./plans/reports/` (for subagent summaries)
- **Plans:** `./plans/` (implementation roadmaps)

## Questions to Resolve (TBD Items)

See `docs/project-overview-pdr.md` → Known Open Questions section for detailed list.

**Quick summary:**
- Tagline / brand voice
- Product plan variants (data amounts, prices)
- Persona profiles (confirm geography + use-case)
- Launch date (work backward from this)
- Brand identity (logo, color palette, typography)

## Next Step

Read `docs/project-overview-pdr.md` for full PDR. Run `/persona` skill to build audience profiles once research data available.
