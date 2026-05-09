# Calculations & Dashboard Spec

Loaded when generating any of the output files (`2-my-budget.md`, `3-my-tax-plan.md`, `4-my-action-plan.md`, `5-my-dashboard.html`).

This file owns: **the math** + **the HTML dashboard spec**.

---

## Budget math (`2-my-budget.md`)

### The 50/30/20 rule, adapted

Standard rule:
- 50% Needs (housing, food, transport, insurance, minimum debt)
- 30% Wants (entertainment, dining, shopping, hobbies)
- 20% Savings + extra debt

**Thai adaptation:**

| Income tier | Suggested split | Rationale |
|---|---|---|
| < 25,000/เดือน | 70 / 20 / 10 | กรุงเทพ ค่าครองชีพสูง; กดให้ออมได้ 10% เริ่ม |
| 25,000–50,000 | 60 / 25 / 15 | บีบมือ Wants ให้น้อย, ออม 15% |
| 50,000–100,000 | 50 / 25 / 25 | ค่าครองชีพคงที่; ออมได้ 25% |
| 100,000–250,000 | 40 / 25 / 35 | lifestyle creep risk; cap Wants, ดัน savings |
| 250,000+ | 30 / 25 / 45 | maximize tax-advantaged investing + savings |

แสดงทั้ง **percentage** + **baht number** ในไฟล์งบ ไม่ใช่แค่ percentage

### "Needs" rules

Includes: ผ่อน/เช่าบ้าน, ค่าน้ำค่าไฟ, ค่ากินพื้นฐาน, ค่าเดินทางทำงาน, ผ่อนรถ, ประกัน (ที่จำเป็น), ค่ารักษาโรคประจำ, ผ่อนหนี้ขั้นต่ำ, ปกส.

**Excludes:** Netflix, ชาบู, ทริป, แบรนด์เนม, ฟิตเนส (ส่วนใหญ่เป็น Want), ของขวัญ

If user's "Needs" > 60% → flag: *"ค่าใช้จ่ายคงที่สูงครับ — ลองเช็ค subscription, ค่าผ่อนรถ, ที่พัก ว่ามีอะไรปรับลดได้มั้ย"*

### Annual breakdown

Always show:
- **Monthly cash flow:** what flows each month
- **Annual buffer:** for ทริป, ประกันรายปี, รับรอง, สงกรานต์, ปีใหม่ — divided by 12 to track monthly
- **Quarterly check-in:** suggest user reconcile against bank statement quarterly

---

## Tax math (`3-my-tax-plan.md`)

### Step 1: Compute taxable income

```
รายได้รวม
- ค่าใช้จ่าย เหมา หรือ ตามจริง (depends on ประเภทเงินได้)
- ค่าลดหย่อน (all categories from thai-finance-rules.md)
= เงินได้สุทธิ
```

Apply progressive bracket. Show the math per bracket so user understands.

### Step 2: Find headroom for ลดหย่อน

```
Available room for retirement contributions:
- 30% of total income (for RMF cap), max 500,000 - existing PVD/กบข./life annuity
- Available room for Thai ESGX:
  - 30% of income, max 300,000 - any Thai ESG already this year
- Available room for ประกันชีวิต: 100,000 - existing
- Available room for ประกันสุขภาพ: 25,000 - existing
```

### Step 3: Recommend layering

Use the table in `thai-finance-rules.md` section 4. Output should look like:

```markdown
## คำแนะนำลดหย่อนปีนี้

ที่ marginal rate 25% ของคุณ:
1. **ทำ PVD ขั้นต่ำที่ employer match** — 5% เงินเดือน = 30,000/ปี
   → ภาษีประหยัด ~7,500 + employer match ~30,000 = ROI immediate
2. **RMF เพิ่ม 100,000** (ถ้าเหลือ headroom)
   → ภาษีประหยัด 25,000 + compound growth 25 ปี
3. **Thai ESGX 100,000** (5-year hold สั้นกว่า)
   → ภาษีประหยัด 25,000 + เงินถึงมือไวขึ้น
4. **ประกันชีวิต** — ถ้ายังไม่มี + มีคนต้องดูแล: 50,000–100,000 wholeoflife/term
   → คุ้มครอง + ภาษีประหยัด 12,500–25,000

รวมประหยัดภาษีปีนี้: ~70,000–87,500 บาท
รวมเงินที่ต้องเตรียม: ~280,000–330,000 บาท
```

### Step 4: Show the alternative — keep cash

```markdown
## หรือ — ไม่ลดหย่อน เก็บเงินสดไว้

ถ้าเงิน 280,000 ที่จะใช้ลดหย่อน เอาไปทำอย่างอื่น:
- เก็บใน high-yield savings 1.8% → ดอกปีแรก 5,040
- ลงทุน DCA หุ้นไทย 6% → ปีแรก 16,800

vs. การลดหย่อน — ภาษีประหยัด ~75,000 = "ผลตอบแทน" 27% ในปีแรก

**การลดหย่อนชนะถ้า lock-up time น้อยกว่าระยะที่อยากใช้เงินก้อนนี้**
```

This transparent comparison builds trust.

---

## Action plan structure (`4-my-action-plan.md`)

Three phases — same template every time:

### Phase 1: Stabilize (เดือน 1–6 ทั่วไป)

Goals:
- Emergency fund ขั้นต่ำ 1 เดือน → 3 เดือน
- ปลด หนี้นอกระบบ (ถ้ามี)
- ลด credit card balance to ≤ 30% of limit
- เริ่ม tax registration (ม.33/39/40, ภงด.) ถ้ายังไม่ครบ

### Phase 2: Build (เดือน 6–24)

Goals:
- Emergency fund 3 → 6 เดือน
- ปลดหนี้ดอกแพง (Avalanche or Snowball)
- ทำประกันสุขภาพ + ชีวิต ขั้นต่ำ
- เริ่ม PVD/กบข. contribution หรือเพิ่มถึง employer match

### Phase 3: Accelerate (เดือน 24+)

Goals:
- ลดหย่อนเต็มเพดาน RMF / Thai ESGX
- Investment portfolio diversified (ดู `investments-thai.md`)
- เป้าหมายระยะกลาง (บ้าน, แต่งงาน, ลูก, กิจการ)
- Long-term retirement on track

Each phase has:
- 3–5 concrete tasks
- Target metric (e.g. "EF = 3 เดือน")
- Estimated month range
- Dependencies (e.g. "Phase 2 starts when EF ≥ 1 เดือน")

---

## Dashboard spec (`5-my-dashboard.html`)

Self-contained HTML file. Open in any browser. Print-ready.

### Top-of-file requirements

```html
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>แผนการเงินของฉัน</title>
  <!-- All CSS inline. No external resources. -->
  <!-- Charts via Chart.js from cdnjs only -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.0/chart.umd.min.js"></script>
  <style>
    /* Use system fonts. Sarabun via fallback if available. */
    body { font-family: 'Sarabun', 'IBM Plex Sans Thai', -apple-system, sans-serif; }
    /* Print-friendly */
    @media print { .no-print { display: none; } }
  </style>
</head>
```

### Sections (in order)

1. **Header** — User's name, plan date, ปีภาษี
2. **Health Score** — single number 0–100. Computed as weighted:
   - Emergency fund coverage (30%)
   - Debt-to-income (20%)
   - Savings rate (20%)
   - Insurance coverage (15%)
   - Retirement on track (15%)
3. **Net Worth Snapshot** — donut chart: cash, retirement, investments, real estate, debt
4. **Cash Flow Waterfall** — bar: รายได้ → Needs → Wants → Savings
5. **Debt Payoff Timeline** — line chart: months on x, balance on y, separate line per debt
6. **Retirement Projection** — 3 scenarios overlaid (conservative/base/optimistic)
7. **Tax Savings This Year** — table: each ลดหย่อน + estimated saving
8. **Action Plan Summary** — 3 phases as cards with checkboxes (HTML, not interactive — print-friendly)
9. **Footer** — disclaimer + "อัปเดตล่าสุด: <date>" + "ปีภาษี 2568"

### Color palette

Use a warm, trustworthy Thai-relevant palette. NOT corporate blue.

```css
--primary:   #C8A45E;  /* warm gold (like Thai temple gold but muted) */
--secondary: #2D5F3F;  /* deep green (stability) */
--accent:    #C44536;  /* warm red (alerts) */
--bg:        #FAF7F1;  /* off-white, easy on the eyes */
--text:      #2A2A2A;  /* near-black */
--text-mute: #6B6B6B;  /* secondary text */
```

### Number formatting

```javascript
const fmt = new Intl.NumberFormat('th-TH', { 
  style: 'currency', 
  currency: 'THB',
  minimumFractionDigits: 0
});
// Result: ฿45,000
```

For chart axis: strip `฿` and append "บาท" once at the title level.

### Accessibility

- Color contrast WCAG AA minimum
- Don't rely on color alone (use patterns or labels)
- Print stylesheet: hide interactive controls

### Anti-pattern: don't

- ❌ Use external fonts that may fail to load
- ❌ Use localStorage / sessionStorage (not portable, breaks file:// usage)
- ❌ Make API calls (file should work offline)
- ❌ Use Chart.js features that need data sources beyond inline JSON

### Sample chart pattern

```html
<div class="card">
  <h2>Net Worth</h2>
  <canvas id="netWorthChart"></canvas>
</div>
<script>
const ctx = document.getElementById('netWorthChart');
new Chart(ctx, {
  type: 'doughnut',
  data: {
    labels: ['เงินสด + EF', 'เกษียณ (RMF/PVD)', 'ลงทุน', 'อสังหาฯ (สุทธิ)'],
    datasets: [{
      data: [120000, 450000, 180000, 800000],
      backgroundColor: ['#C8A45E', '#2D5F3F', '#A87B3A', '#7A8C5C'],
    }]
  },
  options: {
    plugins: { legend: { position: 'bottom' } },
    responsive: true
  }
});
</script>
```

---

## Excel budget (`shareable/budget.xlsx`)

Optional output if user requests printable. Use the `xlsx` skill if available, otherwise generate via inline Python `openpyxl`.

Structure:
- Sheet 1: **งบรายเดือน** — categories down, baht across (income / Needs / Wants / Savings)
- Sheet 2: **หนี้** — table of all debts with payoff projection
- Sheet 3: **เป้าหมาย** — goals table with progress %
- Sheet 4: **ลดหย่อน 2568** — checklist of categories with claimed amount

Use formulas where appropriate so user can edit and see live updates.

---

## PDF version (`shareable/plan.pdf`)

Generate from the markdown action plan + budget using `pdf` skill if available. Layout:
- Cover with name, date, plan summary
- Table of contents
- Each section from the markdown files, formatted
- Page footer with disclaimer

---

## Health Score formula

Used in dashboard. Output 0–100.

```
EF_score = min(100, current_EF_months / 6 * 100)        # 6 months = full score
DTI_score = max(0, 100 - DTI_ratio * 100)               # DTI 0% = 100, 100% = 0
Savings_score = min(100, savings_rate * 5)              # 20% rate = full score
Insurance_score = (has_health × 30) + (has_life × 30) 
                + (has_disability × 20) + (has_critical × 20)
Retirement_score = min(100, (on_track_age × 100) / target_age)

Weighted total = EF * 0.30 + DTI * 0.20 + Savings * 0.20 
              + Insurance * 0.15 + Retirement * 0.15
```

Round to integer. Show alongside benchmark text:
- 90–100: ดีมาก — รักษาโมเมนตัม
- 70–89: ดี — ปรับ 1–2 จุดเป็น ดีมาก
- 50–69: ปานกลาง — มี action items ใน Phase 2
- 30–49: ต้องปรับ — focus Phase 1 (Stabilize)
- < 30: ฉุกเฉิน — Phase 1 + อาจต้องคุยกับ คลินิกแก้หนี้/professional

---

## Validation rules

Before saving any output file, run these checks:

1. ✅ ทุกตัวเลขมี Thai number format
2. ✅ Cross-file consistency: ตัวเลขใน profile = ตัวเลขใน budget = ตัวเลขใน dashboard
3. ✅ Disclaimer present in `3-my-tax-plan.md`
4. ✅ ปีภาษี explicitly stated in tax plan
5. ✅ Goals from profile reflected in action plan
6. ✅ Dashboard opens without console errors (run a smoke test)

If any check fails — fix, don't ship.
