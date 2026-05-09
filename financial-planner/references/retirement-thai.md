# Retirement Planning — Thailand

Loaded when building retirement projections in `4-my-action-plan.md`, or for any specific question about ม.33/39/40, กบข., PVD, or retirement income.

For tax/contribution rules, cross-reference `thai-finance-rules.md`. This file focuses on **projection math + practical strategy**.

---

## The Thai retirement income stack

Retirement income for a typical Thai comes from up to 5 sources, in rough order of guaranteed-ness:

1. **เงินผู้สูงอายุ (state pension)** — 600–1,000 ฿/เดือน ตามอายุ. Universal but tiny.
2. **บำนาญ ปกส.** — only if ม.33/39 ส่งครบ 180 เดือน. Up to ~7,500/เดือน max.
3. **กบข. / PVD** — lump sum or life annuity ตามที่กองทุนเสนอ.
4. **RMF + กองทุนรวมเก็บเอง** — flexible withdrawal.
5. **อสังหาฯ + รายได้ปันผล + side income** — variable.

A complete plan factors all 5. **Don't rely on any single layer.**

---

## How much is "enough"?

The standard formula adapted for Thailand:

```
Required nest egg ≈ (annual expenses in retirement × years × 1.5)
                                                    ↑ inflation buffer
```

Or use the **4% rule** (more conservative for Thailand: use 3.5%):

```
Required nest egg ≈ annual expenses ÷ 0.035
```

Thailand-specific adjustments:
- **Healthcare cost will spike** post-60. Add 50K–200K/ปี buffer
- **Inflation 2–4%/ปี** is the realistic Thailand baseline
- **Life expectancy** average ~78 (men) / 83 (women); plan for 90 to be safe

### Sample numbers

| Lifestyle in retirement | Monthly need | Annual | Nest egg @ 3.5% |
|---|---|---|---|
| ต่างจังหวัด, บ้านของตัวเอง, life simple | 12,000 | 144,000 | 4.1M |
| เมืองรอง (เชียงใหม่, ขอนแก่น), เช่า | 20,000 | 240,000 | 6.9M |
| กรุงเทพ, ผ่อนบ้านหมดแล้ว | 30,000 | 360,000 | 10.3M |
| กรุงเทพ, lifestyle ดี, ทริปบ่อย | 50,000 | 600,000 | 17.1M |
| Bangkok premium, ค่าหมอ private | 80,000+ | 960,000+ | 27M+ |

These are **today's baht.** For projection 20 years out: multiply by ~1.8 (3% inflation × 20).

---

## ประกันสังคม benefit calculation

### บำนาญ ม.33 / ม.39

Eligible if สมทบ ≥ 180 เดือน (15 ปี). Formula:

```
บำนาญ/เดือน = (20% × ค่าจ้างเฉลี่ย 60 เดือนสุดท้าย) 
              + (1.5% × ค่าจ้างเฉลี่ย × ปีที่เกิน 180 เดือน)
```

**Caps:**
- ฐานเงินเดือนสูงสุด 15,000 ตอนคำนวณ — ไม่ว่าเงินเดือนจริงเท่าไหร่
- ดังนั้น max บำนาญ = 20% × 15,000 + 1.5% × 15,000 × ปีเกิน
- เกษียณ 60 หลังสมทบ 35 ปี → บำนาญ ~7,500–7,650/เดือน

**ตัวเลขนี้น้อย.** สมัยก่อน 7,500/เดือน อยู่ได้สบาย. ตอนนี้แค่ค่าน้ำค่าไฟ. **Don't tell the user this is enough alone.**

### บำเหน็จ ม.33 / ม.39 (ส่ง < 180 เดือน)

ก้อนเดียว = เงินสมทบที่จ่ายเอง + เงินสมทบนายจ้าง + ดอกเบี้ย ~2.81%/ปี (ปี 2567 — verify annually)

### บำเหน็จ ม.40

- ทางเลือก 2: ก้อนเดียว 50 บาท × เดือนที่ส่ง + 8,000 ถ้าส่ง ≥ 180 เดือน
- ทางเลือก 3: 150 บาท × เดือนที่ส่ง + 10,000 ถ้าส่ง ≥ 180 เดือน

ตัวเลขเล็ก — ม.40 ออกแบบให้เป็น minimum safety net, ไม่ใช่ retirement plan

---

## กบข. (state employees)

### Mechanics

Government employees only. Mandatory enrollment. Contributions:
- ข้าราชการ: 3% (default), เลือกได้ 3–30% (3, 5, 7, 9, 12, 15, 18, 21, 24, 27, 30)
- รัฐบาลสมทบ: **3% เสมอ** (ไม่ขยับตามที่ข้าราชการเลือก)

### Strategy

The government's 3% match is a fixed minimum. **Employee should contribute up to whatever ลดหย่อน room remains** (within the 500K group cap), because:
1. Tax saving at marginal rate (10–35%) is immediate
2. Retirement compounding 25+ years
3. กบข. has long-term equity exposure (20–30% หุ้น in default plan)

### Withdrawal at retirement

- Lump sum (default)
- Life annuity option
- Partial lump sum + annuity hybrid

Most ข้าราชการ take lump sum and DIY invest, which is reasonable if disciplined.

### กบข. life vs PVD

ข้าราชการ ≠ PVD. กบข. มีกฎเฉพาะ. If user says "ผมจ่าย PVD" but is ข้าราชการ, double-check — they likely mean กบข.

---

## PVD (provident fund — private sector)

### Mechanics

Employer-run. Employee voluntary in most cases (some employers mandate). Typical structure:
- Employee contribution: 3–15% ของเงินเดือน
- Employer match: ขึ้นกับ บริษัท. Common: matches up to 5% or 10%
- Vesting: บริษัทใหญ่มัก 100% หลัง 5 ปี

### Strategy

**At minimum:** contribute up to the maximum employer match. Anything less = leaving cash on table.

**Beyond match:** depends on bracket. ดู `thai-finance-rules.md` section 4 (layering by marginal rate).

### Asset allocation within PVD

PVD ส่วนใหญ่มี portfolio options 3–7 แบบ:
- Conservative (90% bond, 10% equity) — สำหรับใกล้เกษียณ
- Balanced (50/50)
- Aggressive (70–90% equity)
- Sometimes: Foreign / sector tilt

If user is < 50, default Conservative is too conservative. Encourage Balanced or Aggressive.

### When changing employers

Three options:
1. **คงไว้กับกองทุนเก่า** — แต่ลำบากเรื่อง administration, มัก wind down ภายใน 60 วัน
2. **โอนไปกองทุนใหม่** — straight transfer, simplest
3. **โอนไปกองทุน RMF for PVD (RMF-LTF rollover)** — defers tax until age 55, can DIY allocate

For most users **option 3 (โอน RMF for PVD)** is best — preserves tax deferral, gives investor control.

**Avoid:** taking PVD as cash unless absolutely necessary. ภาษีหัก 5–35% ตามอายุงาน (อายุงานน้อย → ภาษีสูง)

---

## RMF mechanics

Tax-deferred. The original retirement vehicle.

### Rules
- ลงทุนได้สูงสุด 30% ของรายได้, ไม่เกิน 500,000 (หัก ลดหย่อนกลุ่มเกษียณอื่นออก)
- ต้องลงทุนต่อเนื่องอย่างน้อยปีละครั้ง (gap > 1 ปี → เสียสิทธิ์)
- ขายได้เมื่อ **อายุ 55 และถือครบ 5 ปี** (ทั้งสองเงื่อนไข)
- ขายก่อนกำหนด → ภาษีย้อนหลัง + ดอกเบี้ย

### When NOT recommended
- คนอายุ < 30 ที่อยู่ bracket 5–10% — lock-up cost > tax savings
- คนใกล้เกษียณ < 5 ปี ที่ยังไม่เคยซื้อ — ไม่มี tax advantage เหมือนซื้อนาน
- คนที่ยังไม่มี emergency fund หรือมีหนี้ดอกเบี้ยสูง — สร้าง fundamentals ก่อน

### Selection
- ดู `investments-thai.md` section "RMF / Thai ESG / Thai ESGX selection"
- จับคู่ allocation กับ horizon (อายุ 30 มี 25 ปีก่อน 55 → 70%+ หุ้น OK; อายุ 50 มี 5 ปี → ผสม conservative)

---

## Projection math

For `4-my-action-plan.md` retirement section, project 3 scenarios:

### Inputs
- Current age, target retirement age
- Current retirement assets (RMF + PVD/กบข. + Thai ESG/ESGX + อื่น ๆ)
- Monthly contribution (employee + employer + RMF + อื่น ๆ)
- Expected expenses in retirement (today's baht)

### Returns to use

**Be conservative.** Thai มัก optimistic.

| Scenario | Pre-retirement return | Post-retirement return | Inflation |
|---|---|---|---|
| Conservative | 4% | 3% | 4% |
| Base | 6% | 4% | 3% |
| Optimistic | 8% | 5% | 2% |

### Output table example

```
ตอนนี้: อายุ 35, retirement assets 1,200,000, สมทบเดือนละ 15,000
เป้า: เกษียณอายุ 60 ใช้เงินเดือนละ 30,000 (ปัจจุบัน)

| Scenario | เงินที่มีอายุ 60 | เงินที่ต้องมี | ดี/ขาด |
|---|---|---|---|
| Conservative (4%) | 8.5M | 14.2M | ขาด 5.7M |
| Base (6%)         | 11.8M | 12.9M | ขาด 1.1M |
| Optimistic (8%)   | 16.4M | 11.6M | เกิน 4.8M |
```

แล้วสรุป: *"ที่ระดับ contribution ตอนนี้ คุณอาจขาด 1–6 ล้าน — เพิ่มเดือนละ 5,000 จะปิดช่องว่างใน Base scenario"*

---

## Common Thai retirement mistakes (and what skill says)

1. **"กบข. + ปกส. พอแล้ว"** → No. คำนวณให้ดูว่าน้อยแค่ไหน
2. **"ลูกจะเลี้ยง"** → Cultural assumption — บางทีจริง บางทีไม่ พิมพ์เป็น sub-scenario แต่อย่าพึ่ง
3. **"จะเก็บเยอะ ๆ ตอนใกล้เกษียณ"** → Compounding loss enormous. Show projection of starting late.
4. **"ลงทุน high return ทำเงินเร็ว"** → 80%+ active funds underperform. Show stat.
5. **"จะทำงานเรื่อย ๆ ไม่เกษียณ"** → ก็ดี แต่ health may force retirement; plan as if you must

---

## When ใกล้เกษียณ (5–10 ปี)

Shift focus:
1. **De-risk gradually** — ลด equity 5%/ปี ในช่วง 5 ปีก่อนเกษียณ
2. **Build "retirement bucket" 2–3 ปี** ใน cash + bond — เพื่อไม่ต้องขายหุ้นช่วงตลาดลง
3. **Mock retirement** — ลองใช้งบเกษียณ 6 เดือนก่อนเกษียณจริง — ดูว่าตัวเลขใช้ได้
4. **Healthcare gap** — pre-65 ก่อนหลักประกันสุขภาพถ้วนหน้า/ปกส. ชราภาพมา — ประกันสุขภาพเอกชนสำคัญ

---

## When ผ่านเกษียณแล้ว (post-retirement)

Skill อาจเจอ user ในวัยนี้. Strategy ต่าง:

1. **Sustainable withdrawal** — 3–4%/ปีของพอร์ต, ปรับตามตลาดและอายุ
2. **Sequence of returns risk** — ตลาดลงปีแรก ๆ ของเกษียณ damage มากกว่าตลาดลงตอนกลาง — bucket strategy ช่วย
3. **Annuity option** — สำหรับคนที่ไม่อยากเสี่ยง longevity, ซื้อ annuity บางส่วน (~30% ของพอร์ต) ใช้เป็น guaranteed income
4. **Estate planning** — เริ่มคุยเรื่องพินัยกรรม, ผู้รับผลประโยชน์ของ insurance/RMF/PVD

This boundary often crosses to needing a real CFP. Refer.
