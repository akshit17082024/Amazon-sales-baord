# 📦 Sales Analysis | Amazon Products
### Power BI Interactive Dashboard & Data Analytics

<p align="center">
  <img src="Amazon-Logo.png" alt="Amazon Logo" width="200"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />
  <img src="https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" />
  <img src="https://img.shields.io/badge/Records-89%2C082-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Categories-8-blue?style=for-the-badge" />
</p>

<p align="center">
  <b>Submitted by: Akshit Niranjan &nbsp;|&nbsp; Roll No. 23052621</b><br/>
  Industry Open Elective Project — Kalinga Institute of Industrial Technology (KIIT) University
</p>

---

## 📊 Dashboard Preview

> Dark-themed single-page Power BI report with KPI cards, monthly/weekly sales charts, category breakdowns, and top-5 ranked visuals.

| KPI | Value |
|---|---|
| 💰 Total YTD Sales | **$8.42M** |
| 📅 QTD Sales | **$811.09K** |
| ⭐ YTD Reviews | **58.54M** |
| 📦 Total Products | **89,082** |

---

## 📁 Repository Structure

```
Amazon-Sales-Analysis/
│
├── Amazon_Combined_Data.xlsx     ← Primary dataset (89,082 rows)
├── Amazon_Combined_Data.csv      ← CSV version of the dataset
├── Amazon.pbix                   ← Power BI Desktop project file
├── Amazon_Sales_Analysis_Report.pdf  ← Full technical report
├── Amazonproject.pdf             ← Dashboard screenshot & summary
├── Amazon-Logo.png               ← Amazon logo asset
├── Amazon_Background.jpg         ← Dashboard background image
└── README.md                     ← This file
```

---

## 🚀 How to Run & Access — Complete Guide (Zero to Advanced)

---

### ✅ Step 0 — Prerequisites

Install the following **before** you do anything else:

| Tool | Why You Need It | Download |
|---|---|---|
| **Power BI Desktop** (June 2024+) | Opens the `.pbix` dashboard file | [Download Free](https://powerbi.microsoft.com/desktop) |
| **Microsoft Excel** (Office 365) | Opens `.xlsx` dataset to inspect raw data | [Microsoft 365](https://www.microsoft.com/microsoft-365) |
| **Git** *(optional)* | Clone the repo from the terminal | [Download Git](https://git-scm.com/downloads) |

> 💡 **Windows only:** Power BI Desktop runs on Windows 10/11 only.
> **Mac users:** Use [Power BI Service](https://app.powerbi.com) in the browser (free account), or run Windows via Parallels / VMware / Boot Camp.

---

### 📥 Step 1 — Get the Project Files

**Option A — Using Git (recommended):**
```bash
git clone https://github.com/akshit17082024/Amazon-Sales-Analysis.git
cd Amazon-Sales-Analysis
```

**Option B — Download ZIP (no Git needed):**
1. Go to the GitHub repo page
2. Click the green **`< > Code`** button
3. Click **Download ZIP**
4. Right-click the downloaded `.zip` → **Extract All**
5. Open the extracted folder — all files are ready

After extracting, your folder should look like this:
```
Amazon-Sales-Analysis/
├── Amazon.pbix                       ← Main dashboard (open this first)
├── Amazon_Combined_Data.xlsx         ← Dataset (Excel)
├── Amazon_Combined_Data.csv          ← Dataset (CSV — for Python/SQL use)
├── Amazon_Sales_Analysis_Report.pdf  ← Full technical report
├── Amazonproject.pdf                 ← Dashboard screenshot PDF
├── Amazon-Logo.png                   ← Logo asset used in dashboard
├── Amazon_Background.jpg             ← Background image used in dashboard
└── README.md                         ← This file
```

---

### 📂 Step 2 — How to Access Each File

Every file in this project serves a specific purpose. Here's exactly how to open and use each one:

---

#### 🟡 `Amazon.pbix` — The Main Power BI Dashboard

This is the **primary deliverable** — the interactive dashboard.

**How to open:**
1. Make sure Power BI Desktop is installed
2. Double-click `Amazon.pbix`
   - Power BI Desktop launches automatically and loads the file
3. Wait for the visuals to render (5–15 seconds)
4. The full dark-themed dashboard appears on one page

**If you get a "Could not find file" or data error:**
> This happens because the `.pbix` still points to the original file path on the creator's machine.

Fix it in 4 steps:
1. Go to **Home** tab → click **Transform Data** → **Data Source Settings**
2. Select the Excel entry → click **Change Source...**
3. Browse to `Amazon_Combined_Data.xlsx` inside your extracted folder → click **OK**
4. Click **Close & Apply** — Power BI reloads all data and all visuals populate ✅

**If Power BI Desktop is not installed and you cannot install it:**
1. Go to [https://app.powerbi.com](https://app.powerbi.com) and sign in with a free Microsoft account
2. Click **My Workspace** → **Upload** → **Browse**
3. Select `Amazon.pbix` → Upload
4. Click the uploaded report to open it in the browser — full interactivity works online

---

#### 🟢 `Amazon_Combined_Data.xlsx` — The Raw Dataset (Excel)

This is the **source data** that powers the entire dashboard.

**How to open:**
1. Double-click `Amazon_Combined_Data.xlsx`
2. It opens in Microsoft Excel automatically
3. All 89,082 rows are on a single sheet

**What you'll see — 6 columns:**

| Column | Type | Example Value |
|---|---|---|
| `Product Category` | Text | `Camera`, `Men Shoes`, `Laptop` |
| `Product Description` | Text | Full Amazon product title |
| `Price(Dollar)` | Integer | `27`, `149`, `999` |
| `Number of reviews` | Integer | `82,773` |
| `Shipment` | Text | `Ships to Bangladesh` |
| `Order Date` | Date | `1/3/2019` |

**Useful Excel tips for exploring:**
- Press **Ctrl + End** to jump to the last row (row 89,083)
- Use **Data → Filter** to filter by Product Category
- Use **Insert → PivotTable** to build quick summaries
- Use **Ctrl + Shift + L** to toggle auto-filters on the header row

---

#### 🔵 `Amazon_Combined_Data.csv` — The Raw Dataset (CSV)

Same data as the `.xlsx` but in plain text format — ideal for Python, R, SQL, or any code-based analysis.

**How to open in Python (pandas):**
```python
import pandas as pd

df = pd.read_csv("Amazon_Combined_Data.csv")
print(df.shape)         # (89082, 6)
print(df.head())        # First 5 rows
print(df.dtypes)        # Column types
print(df['Product Category'].value_counts())  # Category counts
```

**How to open in a text editor:**
- Right-click the file → **Open with** → Notepad / VS Code / Sublime Text
- Each row = one product record, columns separated by commas

**How to import into SQL (example — SQLite):**
```sql
-- Using DB Browser for SQLite or any SQL client
.import Amazon_Combined_Data.csv amazon_data

-- Then query it:
SELECT "Product Category", COUNT(*) as total, SUM("Price(Dollar)") as revenue
FROM amazon_data
GROUP BY "Product Category"
ORDER BY revenue DESC;
```

---

#### 🔴 `Amazon_Sales_Analysis_Report.pdf` — Full Technical Report

This is the **complete written documentation** of the project — data model, DAX code, insights, and methodology.

**How to open:**
- Double-click → opens in your default PDF reader (Adobe Acrobat, Chrome, Edge, Preview on Mac)
- Or drag it into any browser tab

**What's inside:**
- Chapter 1: Introduction & problem statement
- Chapter 2: Dataset schema & category breakdown table
- Chapter 3: Dashboard screenshot & design highlights
- Chapter 4: Data model & Power Query transformation steps
- Chapter 5: All DAX measure definitions with code
- Chapter 6: Visual-by-visual breakdown + monthly sales table
- Chapter 7: Key business insights (revenue, engagement, operations)
- Chapter 8: Technology stack
- Chapter 9: Limitations & future enhancements
- Chapter 10: Conclusion

---

#### 🟣 `Amazonproject.pdf` — Dashboard Screenshot PDF

A one-page PDF showing the **final rendered dashboard screenshot** — useful for sharing with people who don't have Power BI installed.

**How to open:** Double-click → opens in any PDF viewer or browser.

---

#### 🖼️ `Amazon-Logo.png` & `Amazon_Background.jpg` — Visual Assets

These are the image assets embedded inside the Power BI dashboard.

- `Amazon-Logo.png` — Amazon logo placed in the top-left corner of the dashboard
- `Amazon_Background.jpg` — The dark navy gradient background image used as the page canvas

**Note:** If you re-create the dashboard from scratch or the background image is missing, re-insert these manually:
- In Power BI Desktop → **Format Page** → **Wallpaper** → **Image** → Browse to `Amazon_Background.jpg`
- For the logo → **Insert → Image** → Browse to `Amazon-Logo.png`

---

### 🎮 Step 3 — Interacting with the Dashboard

Once the `.pbix` is open and data is loaded, here's everything you can do:

| Action | How to Do It |
|---|---|
| **Filter by month** | Click any point on the **Sales by Month** area chart |
| **Filter by category** | Click any row in the **Sales by Product Category** table |
| **Filter by top product** | Click any bar in **Top 5 by YTD Sales** or **Top 5 by YTD Reviews** |
| **Cross-highlight visuals** | Click any element — all other visuals update contextually |
| **See exact values** | Hover over any chart element — a tooltip appears with the precise number |
| **Multi-select filter** | Hold **Ctrl** and click multiple bars/rows to filter by multiple items at once |
| **Clear a single filter** | Click the same element again to deselect |
| **Reset ALL filters** | Click the **Eraser / Reset** icon in the top Power BI toolbar |
| **Zoom into a visual** | Click the **Focus mode** icon (↗) on any visual for a full-screen expanded view |
| **Export chart data** | Right-click any visual → **Export data** → saves as `.csv` |
| **Export the page as PDF** | **File → Export → Export to PDF** |

---

### ☁️ Step 4 — Publishing to Power BI Service (Optional — Advanced)

To share the dashboard online so others can view it in a browser without Power BI Desktop:

1. Sign in to Power BI Desktop with your Microsoft / work account
2. Click **Home → Publish**
3. Select your **Workspace** (e.g., My Workspace)
4. Click **Publish** — wait for the upload to complete
5. Click **Open in Power BI** — the dashboard is now live at `app.powerbi.com`
6. Click **Share** in the top-right to send a link to teammates

> 🔒 Note: Publishing to Power BI Service requires a **Power BI Pro** or **Premium** account to share with others. A free account lets you publish to **My Workspace** for personal use only.

---

## 🔧 Troubleshooting

| Problem | Solution |
|---|---|
| `.pbix` file won't open | Make sure Power BI Desktop is installed. [Download here](https://powerbi.microsoft.com/desktop) |
| Data shows all blanks / zeros | Re-link the data source: **Transform Data → Data Source Settings → Change Source** |
| Visuals not rendering | Click **Home → Refresh** to force a data reload |
| "Expression.Error" in Power Query | Check that column names in Excel exactly match: `Price(Dollar)`, `Number of  reviews`, `Order Date` |
| Dashboard looks different from PDF | Ensure `Amazon_Background.jpg` is set as the page wallpaper in Format settings |
| CSV encoding issues in Python | Use `pd.read_csv("Amazon_Combined_Data.csv", encoding="utf-8")` or `encoding="latin-1"` |

---

## 🧠 Data Model Architecture

```
┌─────────────────────────────┐        ┌──────────────────────┐
│        Amazon_Data          │        │        Dates         │
│  (Fact Table — 89,082 rows) │        │  (Date Dimension)    │
│                             │        │                      │
│  Product Category           │        │  Date                │
│  Product Description        │───────▶│  Year                │
│  Price (Dollar)             │        │  Month               │
│  Number of Reviews          │        │  Month Name          │
│  Shipment                   │        │  Quarter             │
│  Order Date ────────────────┘        │  Week Number         │
│                             │        │  Day                 │
└─────────────────────────────┘        └──────────────────────┘

Relationship: Amazon_Data[Order Date] → Dates[Date]  (Many-to-One, Active)
```

---

## 📐 DAX Measures Reference

All measures live in the **Measures** table inside the `.pbix` file.

### YTD Sales
```dax
YTD Sales =
TOTALYTD(
    SUM(Amazon_Data[Price(Dollar)]),
    Dates[Date]
)
```
> Returns cumulative revenue from Jan 1 to the currently selected date. Resets each year.

---

### QTD Sales
```dax
QTD Sales =
TOTALQTD(
    SUM(Amazon_Data[Price(Dollar)]),
    Dates[Date]
)
```
> Returns cumulative revenue for the current quarter. Resets at the start of each quarter.

---

### YTD Reviews
```dax
YTD Reviews =
TOTALYTD(
    SUM(Amazon_Data[Number of Reviews]),
    Dates[Date]
)
```
> Total customer reviews accumulated year-to-date. Full year = **58.54M**.

---

### YTD Products Sold
```dax
YTD Products Sold =
TOTALYTD(
    COUNTROWS(Amazon_Data),
    Dates[Date]
)
```
> Count of product transaction records year-to-date.

---

### % YTD Sales (Category Share)
```dax
% YTD Sales =
DIVIDE(
    [YTD Sales],
    CALCULATE(
        [YTD Sales],
        ALL(Amazon_Data[Product Category])
    ),
    0
)
```
> Shows each category's share of total annual revenue. Camera = 29.4%, Men Shoes = 26.5%.

---

### Date Table (DAX Calendar)
```dax
Dates =
ADDCOLUMNS(
    CALENDAR(
        MIN(Amazon_Data[Order Date]),
        MAX(Amazon_Data[Order Date])
    ),
    "Year",        YEAR([Date]),
    "Month",       MONTH([Date]),
    "Month Name",  FORMAT([Date], "MMM"),
    "Quarter",     QUARTER([Date]),
    "Week Number", WEEKNUM([Date]),
    "Day",         DAY([Date]),
    "Day Name",    FORMAT([Date], "DDD")
)
```

---

## 📈 Dashboard Visuals Explained

| Visual | Type | What It Shows |
|---|---|---|
| **KPI Cards (×4)** | Card | YTD Sales · QTD Sales · YTD Reviews · YTP Products Sold |
| **Sales by Month** | Area/Line Chart | Monthly revenue trend — peaks in Q4 (Sep–Dec) |
| **Sales by Week** | Bar Chart | Weekly revenue across ~60 weeks — spikes at Weeks 40–55 |
| **Sales by Category** | Summary Table | % YTD Share · QTD Sales · YTD Sales per category |
| **Top 5 by YTD Sales** | Horizontal Bar | Revenue leaders: Men Shoes > Camera > Men Clothes |
| **Top 5 by YTD Reviews** | Horizontal Bar | Engagement leaders: Mobile & Accessories leads despite lower revenue |

---

## 📊 Category Performance Snapshot

| Category | Products | YTD Sales | YTD Reviews | Revenue Share |
|---|---|---|---|---|
| Camera | 11,726 | $2,476,922 | 6,525,087 | **29.4%** |
| Men Shoes | 23,228 | $2,232,016 | 11,001,863 | **26.5%** |
| Men Clothes | 22,946 | $1,168,165 | 18,922,701 | 13.9% |
| Laptop | 1,085 | $1,086,045 | 382,909 | 12.9% |
| Car Accessories | 9,571 | $628,656 | 2,688,581 | 7.5% |
| Toys | 11,403 | $354,229 | 7,266,266 | 4.2% |
| Mobile & Accessories | 6,932 | $333,042 | 9,835,939 | 4.0% |
| Audio Video | 2,191 | $141,633 | 1,916,943 | 1.7% |
| **Total** | **89,082** | **$8,420,708** | **58,540,289** | **100%** |

---

## 💡 Key Business Insights

### Revenue
- **Q4 dominance:** Sep + Nov + Dec alone drive ~46% of total annual revenue ($3.9M of $8.42M)
- **Camera leads** despite not having the largest catalogue — high average unit price drives $2.48M (29.4%)
- **Laptop efficiency:** Only 1,085 records but $1.09M revenue — highest revenue-per-product of any category
- **Weak Q1:** Jan + Feb combined = only $521K — opportunity for targeted promotional campaigns

### Customer Engagement
- **Men Clothes** ranks 3rd in revenue but **1st in reviews** at 18.9M — high repeat purchase signal
- **Mobile & Accessories** generates 9.8M reviews from just 6,932 listings at only $333K — massive review-to-revenue ratio
- **Laptop** has the fewest reviews (382K) — selective, low-frequency premium buyers

### Operations
- **Weekly spikes in Weeks 40–55** signal holiday demand — use this for warehouse staffing & logistics planning
- **Audio Video underperforms** at only 1.7% revenue share — candidates for product curation or repricing review

---

## 🛠️ Technology Stack

| Tool | Role |
|---|---|
| **Power BI Desktop** (June 2024+) | Primary BI tool — data modelling, DAX, dashboard design |
| **Power Query (M Language)** | ETL — type assignment, null removal, column cleaning |
| **DAX** | KPI measure authoring — YTD, QTD, time-intelligence |
| **Microsoft Excel (.xlsx)** | Source data format — primary fact table |
| **Power BI Service** | Cloud publishing & scheduled refresh for stakeholders |

---

## ⚠️ Known Limitations

- 🌍 **Single geography** — all shipments are to Bangladesh; no multi-region comparison
- 💸 **No profit data** — only price available; no cost of goods or margin
- 📸 **Static dataset** — fixed `.xlsx` snapshot; no live refresh pipeline
- 👤 **No customer segmentation** — no buyer-level data for cohort/RFM analysis

---

## 🔮 Planned Enhancements

- [ ] **Automated data refresh** — connect to Azure Synapse or Snowflake for live ingestion
- [ ] **Multi-region expansion** — add a Region dimension for global marketplace comparisons
- [ ] **Profitability layer** — incorporate COGS data to compute gross/net margin per category
- [ ] **Predictive forecasting** — integrate Azure ML for forward-looking sales forecasts
- [ ] **Drill-through pages** — product-level drill-through from the category summary table
- [ ] **Mobile layout** — optimised report layout for field teams on smartphones

---

## 📚 References

1. [Microsoft Power BI Documentation](https://learn.microsoft.com/en-us/power-bi/)
2. [Microsoft DAX Reference Guide](https://learn.microsoft.com/en-us/dax/)
3. [SQLBI — DAX Patterns and Best Practices](https://www.daxpatterns.com)
4. [Power Query M Language Reference](https://learn.microsoft.com/en-us/powerquery-m/)

---

## 👤 Author

**Akshit Niranjan**
Roll No. 23052621
Industry Open Elective — KIIT University

---

<p align="center">
  Made with 💛 using Microsoft Power BI &nbsp;|&nbsp; KIIT University
</p>
