# CLAUDE.md

Notes specifically for Claude Code (and other Claude agents) working on this repo.

**For full repo conventions and architecture, read [`AGENTS.md`](AGENTS.md) first.** This file only adds Claude-specific guidance on top of that.

---

## Quick orientation for Claude

You are looking at a **Claude Skill repository**. The product *is* the markdown — when this repo is installed into a Claude session, your future self reads `financial-planner/SKILL.md` and acts on its instructions. There is no compile step, no test runner, no deployment. **Edits to markdown become product changes immediately.**

That makes editing carry the responsibility of a release. Treat every change to `SKILL.md` or `references/*.md` like editing a system prompt that real users will interact with.

---

## Before you start editing

Run through this list every time:

1. **Read `AGENTS.md`** for architecture and conventions
2. **Read the file you intend to edit, completely** — these files are designed to be read end-to-end; don't skim
3. **Check if there's a more specific reference file** that should own the change (see the "Directory map" in `AGENTS.md`)
4. **If the change touches Thai tax or regulatory numbers, verify with the primary source** (rd.go.th, sec.or.th, sso.go.th, bot.or.th) and add the `<!-- Source: -->` comment

---

## Where you'll be tempted to do the wrong thing

A few patterns Claude tends to fall into on this repo, and the corrections:

### "I'll just add this section to `SKILL.md`"

`SKILL.md` is the always-loaded brain. Every word costs context for every user, every turn, forever. **Add to a reference file instead** and put a one-liner in `SKILL.md` pointing at it.

### "Let me write `app.py` to compute the tax"

There is no application code. The skill is markdown. Calculations are described in plain language so Claude (you) executes them at conversation time. If you see yourself opening Python, stop — you've misread the architecture.

### "Let me put the user's data in a database for resume support"

User data lives in **the user's working directory**, in plain markdown files (`1-my-profile.md`, etc.). No SQLite, no JSON, no `~/.claude/data/`. When the user resumes, you re-read their markdown files in the working directory. That's the resume mechanism.

### "I'll generalize the Thai content to be globally useful"

Don't. The repo's value is precisely that it's Thai-specific. A "global personal finance planner" already exists and is mediocre. **Specificity is the moat.**

### "I'll auto-update the tax brackets to match what I see online"

Don't auto-update tax numbers. Surface the discrepancy to the human:

> *"`thai-finance-rules.md` lists the 2568 brackets. I notice `rd.go.th` has updated for ปีภาษี 2569 — do you want to update? I can prepare the diff but I'd like you to verify the source first."*

---

## When the human asks you to "fix the dashboard"

The dashboard is described in `references/calculations-and-dashboard.md` and rendered as inline HTML inside the user's session output. There is no separate dashboard file in this repo. To "fix the dashboard":

1. Read `calculations-and-dashboard.md`
2. Identify the chart spec or layout rule that's wrong
3. Edit the markdown spec
4. Run a smoke test (see AGENTS.md "Test the skill end-to-end")
5. Update `demo-sample-plan/5-my-dashboard.html` to reflect the new spec — this is what reviewers look at first

---

## When the human asks you to "add a new feature"

Default to skepticism — this repo is intentionally lean. Ask:

1. Is this a Thai-specific addition? (If not: is there a strong reason it belongs?)
2. Which existing reference file should it live in? (If "none": is the new domain genuinely separate?)
3. Will it survive ปีภาษี 2569 without an annual rewrite?
4. Does it require user data the skill doesn't already collect? (If yes: that's an interview-guide change too.)

If the human just wants the feature, build it — but flag the trade-offs in your response.

---

## When the human asks you to "make it support [other country]"

This is `thai-personal-finance-planner`. Cross-country support is **a fork**, not a feature. Suggest the human fork the repo and rename, rather than adding country branching here.

The Canadian-finance-planner-skill and wealth-guide repos already exist and serve that demand. If the human wants a different country, point them at those — or help them stand up a new repo modeled after this one.

---

## Style for any prose Claude writes into the repo

The README, README-TH, and reference files all contain prose that's user-facing eventually. Maintain:

- **Sentences over bullets** when explaining *why*
- **Bullets and tables** when listing *what*
- **Concrete numbers** wherever possible — "lดหย่อน RMF 500,000" not "the RMF cap"
- **Mixed Thai-English** is fine where it matches Thai financial vocabulary (RMF, SSF, ม.33). Don't translate domain terms that have no clean Thai equivalent.
- **No emoji** in skill content unless the human explicitly asks. README/marketing files: same default. Easy to add later if desired.

---

## On commits

When you make a change, write a commit message in this shape:

```
<area>: <one-line summary>

<optional body explaining what changed and why>

Refs: <issue or context>
```

Where `<area>` is one of: `skill`, `references`, `readme`, `agents`, `plugin`, `demo`, `meta`.

Examples:
- `references: add ม.40 contribution table for 2568`
- `skill: tighten interview round 4 to ask about หนี้นอกระบบ explicitly`
- `readme: add Thai ESGX paragraph after SSF deprecation note`

---

## When in doubt

Ask the human. This repo's correctness depends on Thai financial-domain accuracy that a coding agent cannot fully verify on its own. A short clarifying question is always cheaper than a wrong PR.

---

*Last updated: 2026-05*
