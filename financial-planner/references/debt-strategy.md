# Debt Strategy

Loaded when building `4-my-action-plan.md` debt section, or when the user asks about prioritizing payoff.

---

## The hierarchy

Not all debt is the same. Use this priority order:

1. **หนี้นอกระบบ** (informal loans) — emergency, get out at any cost
2. **บัตรเครดิตเบิกเงินสด** — 25%+ APR, the worst formal debt
3. **บัตรเครดิตคงค้าง** — 16% APR (revolve)
4. **สินเชื่อบุคคล** — 18–28% APR depending on bank/risk
5. **สินเชื่อรถ** — 5–9% APR, secured (collateral risk)
6. **สินเชื่อบ้าน** — 3–7% APR, secured + tax deductible
7. **กยศ.** — 1% APR, government student loan, lowest priority for early payoff

The math principle: **pay off debt with APR > expected investment return first.** For most users that's everything except บ้าน and กยศ.

---

## Avalanche vs Snowball

| Method | How it works | When to use |
|---|---|---|
| **Avalanche** | Pay minimum on all, throw extra at highest APR debt first | Mathematically optimal — saves the most money. Best for users motivated by numbers. |
| **Snowball** | Pay minimum on all, throw extra at smallest balance first | Faster psychological wins. Best for users feeling overwhelmed and needing momentum. |

**Default recommendation: Avalanche**, unless the user has 5+ debts and seems demoralized — then Snowball for 1–2 quick wins, then switch to Avalanche.

Always show **both timelines** in `4-my-action-plan.md` so the user can choose:

```
Avalanche path: ปลดหนี้ครบใน 38 เดือน, ดอกเบี้ยรวม 187,000
Snowball path:  ปลดหนี้ครบใน 41 เดือน, ดอกเบี้ยรวม 219,000
ส่วนต่าง: 32,000 บาท + 3 เดือน
```

---

## หนี้นอกระบบ playbook

This is treated as a financial emergency, not just an optimization problem.

**The math doesn't matter as much as getting out:**

Typical หนี้นอกระบบ rates:
- 10%/เดือน = 120%/ปี (compound effect makes it 213% effective)
- 20%/เดือน = 240%/ปี (compound effect ~792%)

These rates make any interest negotiation pointless. The strategy is **exit at any acceptable cost.**

**Step 1 — Assess immediate physical safety**

If lender is making threats, contact [คลินิกแก้หนี้](https://www.bot.or.th/th/our-roles/financial-consumers/debt-clinic.html) and consider local police. Don't go alone.

**Step 2 — Cash sources to consider, in order:**
1. Family/close friends (zero-interest loan, document it for clarity)
2. **คลินิกแก้หนี้ ของ ธปท.** — restructure formal debts to free up cash flow
3. **โครงการของ ธ.ออมสิน, ธกส., ธอส.** — มีหลายโครงการช่วยปลดหนี้นอกระบบ (search annually)
4. Unsecured personal loan from a bank (high rate but FAR less than informal)
5. Selling non-essential assets (car if not essential, jewelry, electronics)
6. Last resort: 0%-installment promo from credit card (only if balance can be cleared in 6 months)

**Step 3 — After exit:**
- Block contact with the original lender (new phone number if needed)
- Build emergency fund of ≥ 1 month expenses BEFORE any other goal
- Don't shame, don't hide — this happens to many people

**Skill must NOT** recommend: rolling over นอกระบบ debt to another นอกระบบ source, ignoring the lender, or "just pay the minimum interest forever."

---

## Credit card optimization

Standard card balance: **16% APR** in Thailand
Cash advance balance: **25%+ APR**, charged from day 1, no grace period

**Tactics:**
1. **Always pay in full each month.** Revolving any balance triggers interest on full statement balance — including the part you paid.
2. **0% installment promos** (ผ่อน 0%) — useful for hospital bills or appliances, but only if you'd buy anyway and can hit the deadline
3. **Balance transfer / refinance** — some banks offer 12-month 0% transfer fee 3–5%; do the math
4. **Credit limit usage < 30%** — affects credit score (NCB)

**The skill should compute payoff time at user's current rate vs the recommended new rate** so the user sees the actual saving in baht.

Example:
```
หนี้บัตร 200,000 ดอก 16%
- ผ่อนขั้นต่ำ 5%: 25 ปี ดอกเบี้ยรวม 285,000
- ผ่อน 5,000/เดือน: 5.7 ปี ดอกเบี้ยรวม 142,000
- ผ่อน 10,000/เดือน: 2.0 ปี ดอกเบี้ยรวม 47,000
- โอนยอดไปบัตรอื่น 0% 18 เดือน + ค่าโอน 5%: ปิดได้ใน 18 เดือน ดอก 10,000
```

---

## คลินิกแก้หนี้

ธปท.'s formal debt restructuring program. Eligibility (verify with bot.or.th):

- หนี้บัตรเครดิต / สินเชื่อส่วนบุคคล กับสถาบันการเงินที่ร่วมโครงการ
- ค้างชำระไม่เกิน 1 ปี (เกณฑ์อาจเปลี่ยน — verify)
- สถานะ NPL/ค้างชำระเกิน 90 วัน

What it does:
- ลดดอกเบี้ยเหลือ 3–7% (vs 16–28%)
- ขยาย period สูงสุด 10 ปี
- รวมหนี้หลายเจ้าเป็นค่าใช้จ่ายเดียว

**When to recommend:** ผ่อนขั้นต่ำมาแล้ว 6+ เดือนโดยที่ยอดไม่ลด, หรือ DSR > 60%.

**Caveats:** ติดเครดิตบูโรในช่วงโครงการ. ห้ามขอบัตรใหม่/สินเชื่อใหม่ระหว่างนั้น

---

## Mortgage refinance

Thai mortgages typically have **3-year teaser rates** then jump to MRR-based floating rates much higher. Refinance is almost always worth it at year 3.

**Refinance arithmetic:**
- ค่าจดจำนอง + ค่าประเมิน + ค่าธรรมเนียม ≈ 1–2% ของเงินกู้คงเหลือ
- ส่วนต่างดอกเบี้ย ≥ 0.5% มัก break-even ภายใน 18–24 เดือน

**Annual reminder:** เมื่อเข้าปีที่ 3 ของดอกเบี้ย teaser หมด — ตั้ง calendar reminder เปรียบเทียบ ≥ 3 ธนาคาร

---

## หนี้ that's actually OK to keep

- **บ้าน** ดอกเบี้ย < 5%, มี tax deduction — pay off only if you have enormous excess cash AND no other goals
- **รถ** ดอกเบี้ย < 5% — same logic, but watch the depreciation
- **กยศ.** ดอก 1% — never accelerate; let inflation erode it

If user has these and excess cash flow, redirect to:
1. Emergency fund (if not yet 6 months)
2. Tax-advantaged retirement (RMF / Thai ESGX) — math wins vs 1–5% mortgage
3. Diversified investment

---

## Output for `4-my-action-plan.md` debt section

Use this structure:

```markdown
## หนี้: แผนปลดหนี้

### สถานะปัจจุบัน
| หนี้ | ยอดคงเหลือ | ดอก | ผ่อน/เดือน | ระยะที่เหลือ |
|---|---|---|---|---|
| บัตร KBANK | 87,000 | 16% | 4,500 | คงค้าง |
| สินเชื่อ TMB | 250,000 | 22% | 12,000 | 28 เดือน |
| รถ | 380,000 | 6.5% | 9,500 | 48 เดือน |
| บ้าน | 2,400,000 | 4.2% | 18,500 | 198 เดือน |

**หนี้ดอกแพงรวม: 337,000 บาท**

### Recommended path: Avalanche
1. ผ่อนขั้นต่ำ ทุกหนี้
2. เงินส่วนเกิน 8,000/เดือน → ทุ่มไปที่ **TMB ก่อน** (ดอก 22% สูงสุด)
3. หลัง TMB หมด → ทุ่มไป **บัตร KBANK** (16%)
4. ระยะเวลาปลดหนี้ดอกแพง: **22 เดือน** (vs 38 เดือนถ้าไม่ทุ่ม)
5. ดอกเบี้ยที่ประหยัด: ~92,000 บาท
```

Always include a **emergency-fund check** before debt acceleration:

> *"⚠ ก่อนเร่งจ่ายหนี้ — เช็คว่ามี emergency fund อย่างน้อย 1 เดือน. ถ้ายัง ทุ่มสร้าง EF 1 เดือนก่อน ค่อยเริ่ม Avalanche — ไม่งั้นพอเกิดเรื่องคุณจะกลับไปใช้บัตรอีก"*
