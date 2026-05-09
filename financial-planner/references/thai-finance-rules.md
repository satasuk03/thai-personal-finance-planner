# Thai Finance Rules

Reference loaded when building tax plans, answering tax/ลดหย่อน questions, or projecting retirement contributions. Numbers are pinned to **ปีภาษี 2568 (year 2025 income, filed in 2026)**. Verify with primary sources before publishing critical advice.

> Primary sources: [กรมสรรพากร rd.go.th](https://www.rd.go.th), [ก.ล.ต. sec.or.th](https://www.sec.or.th), [สำนักงานประกันสังคม sso.go.th](https://www.sso.go.th), [กบข. gpf.or.th](https://www.gpf.or.th).

---

## 1. Income tax brackets (ภงด. 90/91)

Progressive rates. Calculated on **เงินได้พึงประเมินสุทธิ** (assessable income after deductions and ค่าลดหย่อน).

<!-- Source: rd.go.th, ปีภาษี 2568, accessed 2026-05 -->

| ขั้น | เงินได้สุทธิ (บาท) | อัตราภาษี |
|---|---|---|
| 1 | 0 – 150,000 | ยกเว้น |
| 2 | 150,001 – 300,000 | 5% |
| 3 | 300,001 – 500,000 | 10% |
| 4 | 500,001 – 750,000 | 15% |
| 5 | 750,001 – 1,000,000 | 20% |
| 6 | 1,000,001 – 2,000,000 | 25% |
| 7 | 2,000,001 – 5,000,000 | 30% |
| 8 | 5,000,001+ | 35% |

**Marginal rate matters more than average rate** when computing whether a ลดหย่อน is worth it. RMF saves 35% for a top-bracket professional but only 5% for a junior employee — never recommend tax-deferred products to someone whose marginal rate is so low the lock-up isn't justified.

---

## 2. Income type matters: ประเภทเงินได้ 40(1)–(8)

Different income types get different ค่าใช้จ่าย deductions before tax calculation. Always identify the user's type during Round 2 of the interview.

<!-- Source: rd.go.th, มาตรา 40 ของประมวลรัษฎากร -->

| ประเภท | คำอธิบาย | ค่าใช้จ่าย (เหมา) |
|---|---|---|
| 40(1) | เงินเดือน, ค่าจ้าง, โบนัส | 50% สูงสุด 100,000 |
| 40(2) | ค่าจ้างทั่วไป, ค่านายหน้า, รายได้จากการรับทำงาน | 50% สูงสุด 100,000 (รวมกับ 40(1)) |
| 40(3) | ค่าลิขสิทธิ์, goodwill | 50% สูงสุด 100,000 |
| 40(4) | ดอกเบี้ย, เงินปันผล, ผลตอบแทนเงินฝาก | ไม่มีค่าใช้จ่ายเหมา (ใช้ withholding tax) |
| 40(5) | ค่าเช่า | 10–30% ตามประเภททรัพย์สิน |
| 40(6) | วิชาชีพอิสระ (กฎหมาย, แพทย์, สถาปัตย์, บัญชี, วิศวกรรม, ช่างศิลป์) | 30–60% ตามประเภท |
| 40(7) | ผู้รับเหมา | 60% หรือตามจริง |
| 40(8) | อื่น ๆ (ฟรีแลนซ์, ขายของ, ธุรกิจส่วนตัว) | 60% หรือตามจริง |

**Freelance heads up:** หลายคนรายงาน 40(2) ทั้งที่ควรเป็น 40(8) — 40(8) มักให้ค่าใช้จ่าย deduction ที่สูงกว่ามาก สำหรับ freelance ที่ทำในนามบุคคลธรรมดา consult `references/life-events.md` section "เปลี่ยนสถานะภาษี" before recommending.

---

## 3. ค่าลดหย่อนภาษี (categories and limits)

Apply in this order — **ลดหย่อนพื้นฐาน → ลดหย่อนการลงทุน → ลดหย่อนกระตุ้นเศรษฐกิจ → ลดหย่อนบริจาค**. Some interact (RMF + กบข. + PVD share a single 500,000 ceiling).

<!-- Source: rd.go.th + krungsricard.com + bangkokbank.com tax guides 2568, accessed 2026-05 -->

### 3.1 ลดหย่อนพื้นฐาน (personal & family)

| รายการ | จำนวน |
|---|---|
| ส่วนตัวผู้มีเงินได้ | 60,000 |
| คู่สมรส (ไม่มีเงินได้) | 60,000 |
| บุตรชอบด้วยกฎหมาย ลำดับที่ 1 | 30,000 |
| บุตรลำดับที่ 2+ ที่เกิด **2561 เป็นต้นไป** | 60,000/คน |
| บุตรลำดับอื่น | 30,000/คน |
| ฝากครรภ์/คลอดบุตร | สูงสุด 60,000/ครั้งครรภ์ |
| บิดามารดา (อายุ ≥ 60, รายได้ ≤ 30,000/ปี) | 30,000/คน (รวมของคู่สมรสได้) |
| ผู้พิการในอุปการะ | 60,000/คน |

### 3.2 ประกัน

| รายการ | จำนวน |
|---|---|
| ประกันชีวิตทั่วไป (กรมธรรม์ ≥ 10 ปี) | สูงสุด 100,000 |
| ประกันสุขภาพตัวเอง | สูงสุด 25,000 (รวมประกันชีวิตไม่เกิน 100,000) |
| ประกันสุขภาพบิดามารดา | สูงสุด 15,000 |
| ประกันชีวิตคู่สมรสไม่มีรายได้ | สูงสุด 10,000 |
| ประกันสังคม (ม.33) | สูงสุด 9,000 (จ่าย 5% ฐานสูงสุด 15,000 = 9,000/ปี) |
| ประกันบำนาญ | 15% ของรายได้ สูงสุด 200,000 (รวมกับเพดาน RMF/กบข./PVD = 500,000) |

### 3.3 การลงทุนเพื่อเกษียณ — **เพดานรวม 500,000 บาท**

`(RMF + กบข./PVD + ประกันบำนาญ + กองทุนสงเคราะห์ครู) ≤ 500,000`

| รายการ | จำนวน |
|---|---|
| **RMF** | 30% ของรายได้ สูงสุด 500,000 (ลบที่ใช้ในรายการอื่นในกลุ่มนี้แล้ว) |
| **กบข.** (ข้าราชการ) | ตามที่หักจริง สูงสุด 30% เงินเดือน (ตามอัตราของ กบข.) |
| **PVD** (ลูกจ้างเอกชน) | ตามที่หักจริง สูงสุด 15% เงินเดือน (ตามอัตราของกองทุน) |
| **ประกันบำนาญ** | 15% ของรายได้ สูงสุด 200,000 |
| **กองทุนสงเคราะห์ครูเอกชน** | สูงสุด 500,000 |

> **SSF (Super Savings Fund) สิ้นสุดสิทธิ์ลดหย่อนแล้ว** — รับซื้อสุดท้ายปีภาษี 2567 ห้ามแนะนำเป็นเครื่องมือลดหย่อนปี 2568 ขึ้นไป (แต่ที่ถือไว้ยังต้องครบ 10 ปีตามเงื่อนไขเดิม)

### 3.4 Thai ESG / Thai ESGX — **เพดานแยก 300,000**

<!-- Source: bangkokbank.com + kasikornasset.com + sec.or.th, ปีภาษี 2568 -->

**Thai ESG (กองทุนรวมไทยเพื่อความยั่งยืน)** — เพดาน 30% ของรายได้พึงประเมิน สูงสุด **300,000** บาท
- ถือ ≥ 5 ปี (เปลี่ยนจาก 8 ปีเดิม)
- ลดหย่อนได้แยกจาก 500,000 ของกลุ่มเกษียณ

**Thai ESGX (กองทุนรวมไทยเพื่อความยั่งยืนแบบพิเศษ)** — เพดาน 30% ของรายได้พึงประเมิน สูงสุด **300,000** บาท
- ผู้ลงทุนใหม่: ลดหย่อนได้เท่าที่จ่ายจริง ≤ 30% ≤ 300,000 ถือ ≥ 5 ปี
- ผู้ที่สลับจากกองทุน LTF เดิม: เงื่อนไขพิเศษ — ดูประกาศ ก.ล.ต.
- Thai ESG + Thai ESGX **รวมกัน** ไม่เกิน 300,000

> ต้องซื้อให้เสร็จภายใน **30 ธันวาคม** ของปีภาษีนั้น

### 3.5 ลดหย่อนอื่น

| รายการ | จำนวน |
|---|---|
| ดอกเบี้ยกู้ซื้อ/สร้างบ้าน | สูงสุด 100,000 |
| Easy E-Receipt (ปี 2568) | สูงสุด 50,000 (verify annually — โครงการเปลี่ยนทุกปี) |
| เงินบริจาคทั่วไป | สูงสุด 10% ของเงินได้หลังหัก |
| เงินบริจาคเพื่อการศึกษา/กีฬา/รพ./สถานพยาบาล | 2 เท่าของจำนวนที่จ่าย แต่รวมไม่เกิน 10% ของเงินได้หลังหัก |
| เงินบริจาคพรรคการเมือง | สูงสุด 10,000 |
| เงินสมทบกองทุนการออมแห่งชาติ (กอช.) | สูงสุด 30,000 |
| ลงทุนในวิสาหกิจเพื่อสังคม | สูงสุด 100,000 |

> Easy E-Receipt is a stimulus measure — the limit and qualifying products are **republished annually** in มกราคม–กุมภาพันธ์. Always verify with rd.go.th before stating the current year's terms.

---

## 4. Layering strategy by marginal rate

When the user has limited budget for ลดหย่อน contributions, recommend in this order:

| Marginal rate | First priority | Second | Third | Skip |
|---|---|---|---|---|
| 35% (top) | Max all retirement (500K) + Thai ESGX (300K) | ประกันชีวิต (100K) | ประกันสุขภาพ (25K) | — |
| 30% | Same as 35%, but stop at the point where remaining cash threatens emergency fund | | | |
| 25% | Retirement to 300–400K, Thai ESGX to 150–200K | ประกันชีวิต if family responsibilities | | Heavy bond RMF (low return + lock-up not worth 25%) |
| 20% | Match employer PVD + ประกันชีวิต minimum 50K | กองทุนรวม Thai ESGX modest amount | | RMF unless > 5 years to retirement |
| 15% | Match employer PVD + ประกันสุขภาพ | | | RMF, Thai ESGX (lock-up cost > tax savings) |
| 10% or 5% | **Build emergency fund first.** Tax shelter math doesn't pay back. | | | Most ลดหย่อน beyond ประกันสังคม |

**Core principle:** ลดหย่อน is only useful if (1) the marginal rate justifies the lock-up, AND (2) the user has already covered emergency fund + high-rate debt. Don't recommend RMF to someone with a 16%-APR credit-card balance.

---

## 5. ประกันสังคม — มาตรา 33 / 39 / 40

<!-- Source: sso.go.th + krungsri.com + flowaccount.com, ปี 2568 -->

### มาตรา 33 (ลูกจ้างประจำ)

- **เงินสมทบ:** 5% ของเงินเดือน, **ฐานสูงสุด 15,000 บาท** → จ่ายสูงสุด **750/เดือน** (9,000/ปี)
- **นายจ้างจ่ายสมทบ:** 5% ของเงินเดือน (ฐานสูงสุดเดียวกัน)
- **รัฐบาลสมทบ:** 2.75%
- **สิทธิประโยชน์ 7 กรณี:** เจ็บป่วย/อันตราย, คลอดบุตร, ทุพพลภาพ, เสียชีวิต, **ว่างงาน**, สงเคราะห์บุตร, ชราภาพ

### มาตรา 39 (เคยอยู่ ม.33 และยังต้องการอยู่ระบบ)

- **เงินสมทบ:** 432 บาท/เดือน คงที่ (รัฐบาลสมทบเพิ่ม 120)
- **เงื่อนไข:** เคยอยู่ ม.33 มาแล้ว ≥ 12 เดือน, ส่งเงินภายใน 6 เดือนหลังออก
- **สิทธิ 6 กรณี** (ตัด "ว่างงาน" ออก)

### มาตรา 40 (อาชีพอิสระ ไม่เคยอยู่ ม.33)

มี 3 ทางเลือก ส่งสมทบเอง:

| ทางเลือก | จ่ายเอง | รัฐช่วย | สิทธิประโยชน์ |
|---|---|---|---|
| 1 | 70 | 30 | ป่วย + ทุพพลภาพ + เสียชีวิต |
| 2 | 100 | 50 | ป่วย + ทุพพลภาพ + เสียชีวิต + ชราภาพ (บำเหน็จ) |
| 3 | 300 | 150 | ครบ ม.33 ยกเว้นว่างงาน + บำเหน็จชราภาพ + สงเคราะห์บุตร |

### Common transitions

- **ลูกจ้าง → ฟรีแลนซ์:** ม.33 → ม.39 (ส่งสิทธิ์เดิมต่อ) หรือ ม.40 (ทางเลือกถูกกว่า แต่สิทธิ์น้อยกว่า). มักแนะนำ ม.39 ถ้าเคยอยู่ ม.33 มานานเพื่อ continuity
- **ออกจากงาน + อยากเก็บสิทธิ์ว่างงาน:** ต้องอยู่ ม.33 ผ่านนายจ้างใหม่ ภายใน 6 เดือน — ถ้าไม่ทันก็ลืมสิทธิ์ว่างงานไปได้เลย

### ชราภาพ payout

- **ม.33 / ม.39 ที่ส่ง ≥ 180 เดือน:** บำนาญรายเดือน 20% ของเงินเดือนเฉลี่ย 60 เดือนสุดท้าย + 1.5% ต่อปีที่เกิน 180 เดือน
- **ม.33 / ม.39 ที่ส่ง < 180 เดือน:** บำเหน็จก้อนเดียว (เงินสมทบที่จ่ายไป + ดอกเบี้ย ~2.81%/ปี ปี 2567)
- **ม.40 ทางเลือก 2/3:** บำเหน็จก้อนเดียว — ถ้าส่ง ≥ 180 เดือนได้ +10,000 บาท

---

## 6. กบข. (Government Pension Fund)

For ข้าราชการ only. Matches PVD in concept but with state employer.

- **ข้าราชการสะสม:** 3% (default), เลือกได้ 3, 5, 7, 9, 12, 15, 18, 21, 24, 27, 30%
- **รัฐบาลสมทบ:** 3% เท่ากันเสมอ (ไม่เพิ่มตามที่ข้าราชการเลือก)
- **เพิ่ม:** ข้าราชการสามารถสะสมเพิ่ม (ออมเพิ่ม) ได้ 3, 6, 9, 12, 15% โดยไม่มีรัฐสมทบ
- **ลดหย่อนภาษี:** ทั้งสะสมและออมเพิ่ม — รวมในเพดาน 500,000 ของกลุ่มเกษียณ

When user is ข้าราชการ and currently sets only the default 3%, recommend bumping to 15–30% if budget allows — the government's 3% match is fixed regardless, but the user gets full ลดหย่อน on whatever they contribute.

---

## 7. PVD (Provident Fund — private sector)

Voluntary on the employee's side; the **employer must offer** if the company runs a fund. Rules vary by employer.

- **Employee contribution:** typically 3–15% of salary, set per employer's rules
- **Employer contribution:** typically matches up to a cap (varies by employer — 3%, 5%, 10% are common)
- **Vesting:** employer's contribution often has a vesting schedule (e.g. 100% after 5 years of service)
- **Tax treatment:** employee contribution is tax-deductible (within the 500K group cap)
- **At resignation:** options include keep in PVD, transfer to RMF for PVD (RMF-LTF rollover), or take as taxable cash

If the user has PVD with employer match, recommend **at minimum the percentage that maxes the match** — anything less is leaving free money on the table. This is independent of the marginal-rate logic in section 4.

---

## 8. กอช. (กองทุนการออมแห่งชาติ)

For Thai citizens not covered by a formal retirement system (often informal-sector workers). Often pairs with ม.40.

- **Voluntary deposit:** 50–13,200 บาท/ปี
- **State match:** 50% of contribution (max 600/year for ages 15–30, 600 for 30–50, 100 for 50+) — verify current year's match table
- **Tax deduction:** up to 30,000 บาท/ปี (separate from 500K group)

Underused by Thais — the state match is essentially free 50% return on the first ~1,200 contributed. Recommend strongly to ม.40 holders and informal-sector users.

---

## 9. Withholding tax (ภงด. หัก ณ ที่จ่าย)

Important for freelancers and contractors. Common rates:

| สถานการณ์ | อัตรา |
|---|---|
| ผู้รับจ้างทั่วไป (40(2) / 40(7) / 40(8)) | 3% |
| ค่าเช่าทรัพย์สิน | 5% |
| ค่าลิขสิทธิ์ 40(3) | 5% (สูงสุด 15% ถ้าเป็นต่างประเทศ) |
| ดอกเบี้ย 40(4) | 15% |
| เงินปันผล 40(4) | 10% |
| ค่าโฆษณา | 2% |

These are credits against year-end tax, not separate taxes. Freelancers should track them carefully — many overpay because they don't claim back the credits.

---

## 10. When to recommend professional help

Refer to a **CFP (Certified Financial Planner) ของไทย, ทนายภาษี, หรือ บลจ. fee-only advisor** when:

- รายได้รวม > 5 ล้าน/ปี (ขั้น 35% — math gets non-trivial)
- เป็นเจ้าของกิจการ คิดจดทะเบียนบริษัท (เกี่ยวข้องกับภาษีนิติบุคคล + เงินเดือนตัวเอง)
- มีรายได้/ทรัพย์สินต่างประเทศ (FATCA, CRS, residency rules)
- กำลังจะรับมรดก / ทำพินัยกรรม / โอนสินทรัพย์ใหญ่
- มี option / RSU จากบริษัทมหาชน (timing of exercise, capital gains)
- มีข้อพิพาทกับสรรพากร

Don't pretend to handle these. The skill should explicitly say: *"เคสนี้เกินขอบเขต skill นี้แล้วครับ — แนะนำให้ปรึกษา CFP ที่ขึ้นทะเบียนกับสมาคมนักวางแผนการเงินไทย (TFPA)"*.

---

## Annual update reminders for maintainers

- January–February: Confirm new ปีภาษี ค่าลดหย่อน, Easy E-Receipt limits
- April–May: Watch for finance ministry mid-year stimulus (ช้อปดีมีคืน-style programs)
- October–December: Last-call ลดหย่อน push (RMF, Thai ESG, Thai ESGX deadline 30 Dec)

See `AGENTS.md` "Annual maintenance checklist" for the full list.
