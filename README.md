# 💜 UPI Transactions Dashboard | PhonePe-themed Excel Analytics

![Dashboard Preview](images/dashboard-full.png)

> An interactive Excel dashboard built on **502,887 simulated UPI transactions** (May 2026). It tracks volume, value, success rate, fraud flags, and peak usage windows across apps, banks, states, and merchant categories.

**Tools:** Microsoft Excel only: Pivot Tables, Pivot Charts, Filled Map, Linked Pictures, Slicers, Conditional Formatting, Custom Number Formats

---

## 📌 Business Problem

India processes billions of UPI payments a month, and PhonePe leads the market. A payments team needs one place to answer:

- How much money moves each day, and when is demand highest?
- Which apps, banks, and states drive volume?
- How reliable are payments (success vs. failed), and how much suspected fraud is there?
- Is the cashback spend worth it?

**Goal:** A single-screen dashboard that anyone can slice by city, gender, merchant, and merchant category, with every chart updating together.

---

## 📊 About the Data

| Detail | Info |
|---|---|
| Rows | 502,887 transactions |
| Columns | 24 |
| Period | 1 to 31 May 2026 |
| Customers / Merchants / Cities | ~386K / 89 / 42 |
| Source | **Simulated dataset** (not real PhonePe data) |

**Key fields:** Transaction ID, Date, Time, UPI App, Age Group, Gender, State, City, Merchant Name and Category, Transaction Type, Payment Mode, Bank, Amount, Cashback, Fee, Status, Failure Reason, Device OS, Risk Score, Suspected Fraud flag.

**Prep work**
- Converted the range to an Excel Table so pivots auto-refresh
- Added helper columns: `Day` (`=TEXT(date,"dddd")`) and `Hour` (`=HOUR(time)`) for the heat map
- `Failure_Reason` is blank for successful payments (expected, not an error)

---

## 🎯 Headline KPIs

| Total Transactions | Total Amount | Total Cashback | Success Rate | Suspected Fraud |
|---|---|---|---|---|
| **5.03 lakh** | **₹44.25 Cr** | **₹34.63 lakh** | **91.0%** | **17,089 (3.4%)** |

---

## 📈 Dashboard Contents

| Question | Visual |
|---|---|
| Daily transaction value | Combo chart (area + line) |
| Share by UPI app | Donut with linked-picture % labels |
| Share by status | Donut with linked-picture % labels |
| Value by state | Filled map |
| Value by bank | Ranked bar chart |
| Value by transaction type | Ranked bar chart |
| Peak day × hour | Heat map (3-colour scale) |

**Interactivity:** 4 slicers (City, Gender, Merchant Name, Merchant Category), each connected to every pivot through Report Connections.

![KPI Cards](images/kpi-cards.png)
![Heat Map](images/heatmap.png)

---

## 🔍 Key Insights

1. **PhonePe leads.** It holds **~50% of transaction value** (~48% of count). Google Pay is next at ~21%, then Paytm at ~14%. The other four apps share the remaining ~15%.
2. **Merchants drive the money.** P2M (person-to-merchant) is **~43% of value**, more than twice P2P (~20%). Bill payments add ~14%.
3. **Evenings are the peak.** **5 PM to 9 PM carries ~37% of daily value**, with 7 PM the busiest hour (~10%). The 12 AM to 5 AM window is only ~1%, which suggests a good time for maintenance windows.
4. **Weekends run hot.** Friday, Saturday and Sunday each process ~₹7.1 Cr, versus ~₹5.6 to 5.8 Cr on Mon to Thu. That is about 48% of weekly value in 3 days.
5. **Reliability is solid, not perfect.** Success rate is 91.0%, with ~7% failed and ~2% pending. Failures are spread almost evenly across five causes (insufficient balance, bank server down, wrong PIN, timeout, beneficiary bank offline), so no single fix removes them. The app-level success rate is nearly identical (~91%) across all seven apps.
6. **Volume is geographically balanced.** Ten states each contribute ₹4.2 to 4.5 Cr, led by Maharashtra (₹4.54 Cr), Karnataka and Delhi.
7. **Bank mix.** HDFC (₹5.89 Cr) and SBI (₹5.84 Cr) lead, and Punjab National Bank is lowest of the eight (₹5.11 Cr).
8. **Cashback is cheap.** Cashback equals **~0.78% of transaction value** and goes to ~18% of transactions.
9. **Fraud flags.** 3.4% of transactions (₹1.56 Cr) are flagged as suspected fraud, a segment worth deeper risk-score analysis.

---

## 💡 Recommendations

- Concentrate offers and server capacity in the **5 to 9 PM** window and on **Fridays to Sundays**
- Run maintenance between **12 AM and 5 AM**, when volume is about 1% of the day
- Push merchant-side (P2M) campaigns, since they carry the most value
- Target the five failure causes with in-app guidance (balance checks, PIN reminders) and bank-uptime monitoring

---

## ⚠️ Limitations & Next Steps

**Limitations**
- The data is **simulated**, so patterns (for example, near-uniform states and banks) are flatter than real-world UPI
- A single month means no seasonality or trend beyond daily and hourly patterns
- Kerala has almost no transactions (₹0.14 Cr), which looks like a generation artifact rather than a real insight
- Excel's Filled Map needs an internet connection, and map charts cannot read pivot tables directly (so values are pulled out by formula)

**Next Steps**
- Rebuild in **Power BI** and **SQL** for comparison
- Add dedicated dashboards by UPI app and by merchant category
- Analyse `Risk_Score` against fraud flags to build a simple risk segmentation

---

## 🧠 Technical Highlights

- **Pivot-referencing workaround:** shapes and text boxes cannot point at pivot cells, so each KPI is pulled out with a live cell reference and linked into the card
- **Indian number formatting:** custom formats show ₹ in Crores and Lakhs, because Excel's built-in separators only support Western grouping
- **Linked Pictures** keep custom-formatted labels (donut %, map values, heat-map grid) live
- **Report Connections** wire every slicer to every pivot so the dashboard filters as one unit

---

## 📂 Repository Contents

```
├── README.md
├── PhonePe_Dashboard_Sample.xlsx   # dashboard with a sampled dataset (small)
├── images/                         # screenshots
└── docs/Project_Summary.docx
```
The full 500K-row workbook is too large for GitHub. Download it from [link].

## 👤 Author
**Adityaraj Thorat** · [LinkedIn](your-link) · [Email](your-email)
