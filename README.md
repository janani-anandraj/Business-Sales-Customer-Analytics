# Business Sales & Customer Analytics Dashboard

**MCA Data Analytics Internship Project**  
Priyadharshini B | PMIST | Scion Research & Development

---

## How to Run (choose any one method)

### Option A — Python (fastest, no install needed)
```bash
cd dashboard
python -m http.server 8080
```
Open → **http://localhost:8080**

### Option B — Node.js `serve` (one-time install)
```bash
npx serve .
```
Open → **http://localhost:3000**

### Option C — VS Code Live Server
Right-click `index.html` → **Open with Live Server**

### Option D — Direct file open (zero server)
Double-click `index.html` — works in Chrome/Edge/Firefox directly.  
*(Chart.js loads from CDN; internet connection required for first load only.)*

---

## What's Inside

| Feature | Detail |
|---|---|
| **Dataset** | 120 synthetic orders, H1 FY 2025–26 |
| **KPI Cards** | Revenue, Orders, AOV, Net Profit Margin — recalculate instantly on filter |
| **Filters** | Period (Q1/Q2), Region, Category, Segment + Reset |
| **Chart 1** | Monthly Revenue Trend (Bar + Line, Chart.js) |
| **Chart 2** | Revenue by Category (Horizontal Bar) |
| **Chart 3** | Regional Sales Q1 vs Q2 (Grouped Bar) |
| **Chart 4** | Customer Segment Contribution (Doughnut) |
| **Chart 5** | Discount % vs Profit Margin % (Scatter) |
| **Table** | Searchable + sortable order records, paginated (15/page) |
| **Methodology** | Data cleaning, Star Schema, KPI formulas |

## Tech Stack
- **HTML5 / Vanilla JS / CSS3** — zero frameworks, zero build step
- **Chart.js 4.4.3** — only external dependency (CDN)
- **No API keys, no cloud calls, no polling timers**

## Star Schema
```
FACT_SALES ←→ DIM_CUSTOMER
           ←→ DIM_PRODUCT
           ←→ DIM_DATE
           ←→ DIM_CHANNEL
```

