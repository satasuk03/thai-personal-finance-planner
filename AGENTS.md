# AGENTS.md

Guidance for any AI coding agent (Claude Code, Codex, Cursor, Aider, Copilot Chat, etc.) working on **thai-personal-finance-planner**.

This file is the source of truth for repo conventions. Read it before making code changes. The companion file [`CLAUDE.md`](CLAUDE.md) is a thin alias that points back here, plus a few Claude-specific notes.

---

## What this repository is

A Claude Skill that turns Claude into a personal financial planner for Thai residents. It's distributed two ways:

1. **As a Cowork plugin** — uploaded via `Customize → Skills → Upload` in the Claude desktop app
2. **As a Claude Code skill** — installed to `~/.claude/skills/financial-planner/`

There is **no application server**. There is no Python runtime, no JavaScript build, no database. The entire skill is **markdown + YAML frontmatter + a JSON manifest**. When Claude reads `SKILL.md`, the skill activates. When Claude reads a reference file, that domain knowledge enters context.

Treat the repo as **product documentation that is also executable** — every word becomes part of the model's reasoning at runtime.

---

## Architecture in one diagram

```
┌──────────────────────────────────────────────────────────┐
│  User opens Claude, types "ช่วยวางแผนการเงินให้หน่อย"      │
└────────────────────────────┬─────────────────────────────┘
                             │
                             ▼
        ┌────────────────────────────────────────┐
        │  Claude reads frontmatter of           │
        │  every installed SKILL.md              │
        │  → matches description → activates     │
        │  thai-personal-finance-planner          │
        └────────────────┬───────────────────────┘
                         │
                         ▼
        ┌────────────────────────────────────────┐
        │  financial-planner/SKILL.md            │
        │  (~always loaded once activated)       │
        │                                        │
        │  - Conversation flow / state machine   │
        │  - Phase definitions                   │
        │  - "When to load which reference"      │
        └────────────────┬───────────────────────┘
                         │
            on demand    │
        ┌────────────────┴────────────────┐
        ▼                                  ▼
  references/                        user's local folder
  ├─ interview-guide.md              ├─ 1-my-profile.md
  ├─ thai-finance-rules.md           ├─ 2-my-budget.md
  ├─ investments-thai.md             ├─ 3-my-tax-plan.md
  ├─ retirement-thai.md              ├─ 4-my-action-plan.md
  ├─ debt-strategy.md                ├─ 5-my-dashboard.html
  ├─ life-events.md                  └─ shareable/
  └─ calculations-and-dashboard.md
```

**Progressive disclosure** is the central design principle. `SKILL.md` is small and orchestrates. Reference files are large and specialized. Claude only pulls a reference into context when it's the active phase. This keeps the conversation fast and lets the skill carry far more knowledge than would fit in a single prompt.

---

## Directory map

| Path | Purpose | Touch when |
|---|---|---|
| `README.md` | English landing page — the hero pitch that earns stars | Updating features, screenshots, install steps |
| `README-TH.md` | Thai version of the above | Same as above; keep parity |
| `AGENTS.md` | This file | Architecture changes, conventions evolve |
| `CLAUDE.md` | Claude-specific contributor notes | Rarely; usually points to AGENTS.md |
| `LICENSE` | MIT + Thai-context disclaimer | License changes only |
| `.claude-plugin/plugin.json` | Cowork plugin manifest (name, version, skills array) | Bumping version, renaming, adding skills |
| `financial-planner/SKILL.md` | The skill's brain. Frontmatter + flow. | Conversation flow, phases, output naming |
| `financial-planner/references/*.md` | On-demand domain knowledge | Tax updates, new rules, new fund types |
| `demo-sample-plan/` | Example output for a fictional persona | Whenever the dashboard schema or file naming changes |
| `.gitignore` | Standard ignore plus user-plan output | Adding new generated artifacts |

---

## How a contribution flows

### 1. Decide which file owns the change

| If you are changing... | Edit |
|---|---|
| What Claude says first / how it greets the user | `financial-planner/SKILL.md` |
| Order or wording of the 7 interview rounds | `references/interview-guide.md` |
| **A Thai tax rule, ลดหย่อน limit, fund type, มาตรา X benefit** | `references/thai-finance-rules.md` ← **the moat** |
| Specific funds, ETFs, gold products, สลาก mechanics | `references/investments-thai.md` |
| Retirement projection math, ม.33/39/40 transitions, กบข./PVD | `references/retirement-thai.md` |
| Debt prioritization logic, คลินิกแก้หนี้ referral threshold | `references/debt-strategy.md` |
| Life events (แต่งงาน, มีลูก, ตกงาน, น้ำท่วม...) | `references/life-events.md` |
| Dashboard HTML structure, chart specs, Excel column layout | `references/calculations-and-dashboard.md` |
| Sample output user sees as demo | `demo-sample-plan/` |

If a change touches more than one of these, the change is too big — split it into smaller PRs.

### 2. Keep `SKILL.md` short

Hard rule: `SKILL.md` stays under **5,000 words**. It's the file Claude pays for on every turn.

If you're tempted to add a long explanation to `SKILL.md`, write it in a reference file instead, and add a one-line pointer like:

```markdown
For Thai tax-deduction calculations, load `references/thai-finance-rules.md` when the user reaches the tax-planning phase.
```

### 3. Cite the source of every Thai number

The repo's credibility depends on accuracy. Every figure that could have changed (tax brackets, lดหย่อน caps, ฐาน ปกส., fund return assumptions, average wages) needs a citation comment in the markdown:

```markdown
<!-- Source: rd.go.th, ปีภาษี 2568, accessed 2026-05 -->
- ส่วนตัว: 60,000 บาท
- คู่สมรสไม่มีรายได้: 60,000 บาท
- บุตร (เกิด ≥ 2561): 60,000 บาท/คน
```

The HTML comment ships in the file and lets the next contributor verify. Don't strip them.

### 4. Don't recommend specific tickers without disclaimer context

Recommending `SET:KBANK` or `KFLTFA` by name in the skill is fine, but only with:
- The reason it's an example (e.g. "a large-cap Thai bank holding")
- A reminder that past performance ≠ future
- A link to ก.ล.ต. for current registration status

If you can't write the disclaimer naturally, the recommendation doesn't belong in the skill.

### 5. Test the skill end-to-end

The only way to know if your change works is to run a full conversation. There is no unit test substitute.

**Minimum smoke test before merging any change:**

1. Install the skill locally (`cp -r financial-planner ~/.claude/skills/`)
2. Start a new Claude Code session in an empty directory
3. Type: **"Help me plan my Thai finances"**
4. Walk through the interview as a fictional persona (use the persona in `demo-sample-plan/`)
5. Confirm Claude:
   - Asks 2–3 questions per turn (not a wall of questions)
   - References Thai-specific concepts (ม.33, RMF, etc.) when appropriate
   - Generates the 5 output files in your working directory
   - Produces a dashboard that opens in a browser without errors
6. Type: **"จะซื้อ iPhone ใหม่ 50,000 ดีมั้ย?"** and verify the purchase-decision flow works against the saved profile.

If any step fails, the skill is broken — even if every individual file looks fine in isolation.

---

## Coding conventions for skill files

### Frontmatter

`SKILL.md` requires exactly two YAML fields:

```yaml
---
name: thai-personal-finance-planner
description: Personal financial planner for Thai residents. Use when the user asks for help with budgeting, tax planning (SSF/RMF/Thai ESG/ESGX), debt strategy, retirement planning, ประกันสังคม, กบข./PVD, or any question framed in Thai baht and Thai life events. Activates on phrases like "ช่วยวางแผนการเงิน", "วางแผนภาษี", "Help me with my Thai finances".
---
```

- `name` is lowercase-with-hyphens, ≤ 64 chars
- `description` is the **only thing** that decides whether Claude invokes the skill. Pack it with **what** + **when**. Up to 1024 chars but more isn't always better — be precise.

Reference files do **not** have frontmatter. They're plain markdown loaded by `SKILL.md`.

### Voice and tone in skill content

The skill speaks **with the user**, not **at the user**. Two voices to maintain:

- **Default:** "เพื่อนคุยเพื่อน" — warm, plain Thai, light humor allowed (sparing). Mirrors how a young Thai financial creator would explain things on Threads.
- **Switching to formal:** when the user is older or asks for a formal tone. The skill should detect and adapt.

Avoid: financial jargon without explanation, scolding tone, "you should have started saving earlier" energy.

Always: confirm numbers before computing big things ("เข้าใจถูกมั้ย ว่ารายได้สุทธิเดือนละ 45,000?").

### Money formatting

Thai users expect:
- `45,000 บาท` or `45,000 ฿` — never `THB 45,000` in user-facing text
- `1.2 ล้าน` is fine, `12 แสน` is also fine, `1,200,000` is fine — match the user's style
- For >= 10M: `15 ล้าน`, not `15,000,000`

In dashboard HTML and Excel, use `Intl.NumberFormat('th-TH')` patterns.

### Date formatting

- Thai-language contexts: **พ.ศ.** (e.g. 2568) and Thai month names
- English-language contexts: **2025 (ปีภาษี 2568)** so both year systems are visible
- Internal logic / file metadata: ISO 8601 (`2026-05-09`)

---

## What NOT to do

These will get a PR rejected:

- **Don't add financial advice without grounding it in a reference file rule.** "I think dollar-cost averaging is good" → no. "Dollar-cost averaging is recommended in `investments-thai.md` for users with high income volatility" → yes.
- **Don't update tax numbers without a `<!-- Source: -->` comment.** The next person needs to verify when ปีภาษี 2569 hits.
- **Don't recommend products from a single บลจ.** Spread examples. The skill is not a marketing channel.
- **Don't invent ม.33 / ม.39 / ม.40 benefit numbers.** Cite `sso.go.th`. Same for กบข., PVD.
- **Don't store user data anywhere except the user's chosen folder.** No SQLite databases in `~/.claude/`, no telemetry, no "anonymous analytics."
- **Don't commit the user's actual data.** The `.gitignore` is your friend; if you wrote a real test plan, it's automatically ignored, but double-check before pushing.
- **Don't bloat `SKILL.md`.** Reference files exist for a reason. If `SKILL.md` exceeds 5,000 words, factor content out.
- **Don't translate Thai-specific concepts into "the closest US equivalent."** RMF is not "401(k) but Thai." Explain the actual rules.

---

## Annual maintenance checklist (run every January)

Thai tax law shifts each ปีภาษี. The maintainer's job is to update the skill before the income-tax filing window opens.

```
[ ] อัตราภาษี ขั้นบันได — verify against rd.go.th
[ ] ค่าลดหย่อน ส่วนตัว / คู่สมรส / บุตร — verify
[ ] เพดาน RMF + กบข. + PVD รวม
[ ] เพดาน Thai ESG / Thai ESGX (and check if either has been replaced)
[ ] ฐานเงินเดือน ปกส. ม.33 (currently 15,000 — has been discussed for revision)
[ ] อัตรา ม.39 / ม.40 — verify with sso.go.th
[ ] ค่าแรงขั้นต่ำ จังหวัด-by-จังหวัด
[ ] Easy E-Receipt limits and qualifying products
[ ] Bump version in plugin.json
[ ] Bump "ปีภาษี 25XX" labels in README, README-TH, SKILL.md
[ ] Update demo-sample-plan/ output to match new numbers
[ ] Cut a release on GitHub with changelog
```

A maintainer who skips a year leaves users with stale advice. Make this a calendar reminder.

---

## How to add a new reference file

1. Decide the file is genuinely a **new domain**, not an extension of an existing one. (Adding more retirement content → extend `retirement-thai.md`. Adding a new domain like "estate planning for Thais with Singaporean assets" → new file.)
2. Create `references/your-topic.md`
3. Open with a one-paragraph summary of what's in it (Claude scans the top of the file when deciding to load it)
4. Use H2 sections for navigability
5. Cite every Thai number with `<!-- Source: -->`
6. Add a load instruction in `SKILL.md`: *"For [topic], load `references/your-topic.md` when the user [trigger condition]."*
7. Update the table in `README.md` "Repository structure" section
8. Update the table in this file's "Directory map" section

---

## When Claude is the contributor

If you (Claude) are editing this repo on behalf of a human:

- **Verify before editing.** Read the file first. The frontmatter format and reference-loading conventions matter.
- **Show the diff to the human before committing if the change is non-trivial.**
- **Never auto-update tax numbers.** Tax changes need a human to read `rd.go.th` and confirm. Suggesting "ปีภาษี 2569 numbers might be different now" is fine; silently changing them is not.
- **Don't refactor unprompted.** This skill's value is in its content, not its structure. Reorganizations should be human-initiated.

---

## License & disclaimer reminders

This is an MIT-licensed open-source project. The code is free; the responsibility is yours.

Every reference file should remind Claude — and through Claude, the user — that:

- The skill is **planning and education**, not advice
- **Past performance ≠ future returns**
- Significant decisions (incorporation, estate, cross-border) need a licensed CFP/CFA/lawyer
- Thai tax law and ปกส. rules change annually; always verify with primary sources

If you find a place where this disclaimer is missing, that's a valid PR.

---

*Last updated: 2026-05*
