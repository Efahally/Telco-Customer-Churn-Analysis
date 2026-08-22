# 📊 Telco Customer Churn Analysis — Power BI Project

A Power BI project analyzing customer churn for a telecom provider — covering churn drivers, customer demographics, service usage, and revenue impact — built to help retention and customer-success teams identify at-risk segments and prioritize interventions.

---

## 📁 Repository Contents

| File | Description |
|---|---|
| `Telco.pbix` | The full Power BI project file — data model, DAX measures, and all report pages. Open in Power BI Desktop to explore or edit. |
| `Telco Dashboard.pdf` | A static PDF export of the dashboard, for quick viewing without opening Power BI. |
| `Executive Insights Report.docx` | A narrative summary of key findings and business recommendations, written for stakeholders. |
| `DAX Measure Documentation.docx` | Full reference for every DAX measure and calculated column in the model — formula, purpose, logic, and format. |
| `Dashboard Documentation.docx` | A walkthrough of each report page: what it shows, the visuals used, and how to read them. |

---

## 🧭 Dashboard Pages

The report contains 5 pages, navigable from an in-report home menu:

1. **Home** — Landing page with navigation buttons to each report section.
2. **Executive Overview** — Top-line KPIs (churn rate, retention rate, average tenure, average monthly revenue), churn distribution, and headline trends at a glance.
3. **Customer Insights** — Churn broken down by demographics and account profile: gender, senior citizen status, partner/dependents, contract type, and tenure group.
4. **Service & Churn** — How service subscriptions (internet, phone, streaming, tech support, online security, device protection) relate to churn behavior.
5. **Revenue Dashboard** — Revenue by customer segment, contract type, payment method, and gender, to connect churn risk to revenue at stake.

Each page includes slicers for interactive filtering (e.g., by contract type, gender, internet service, tenure group).

---

## 🧮 Key DAX Measures

| Measure | What it Shows |
|---|---|
| `Churned Customers` | Count of customers where Churn = "Yes" |
| `Retained Customers` | Count of customers where Churn = "No" |
| `Churn Rate` | % of total customers who churned |
| `Retention Rate` | % of total customers retained |
| `Average Monthly Revenue` | Mean monthly charges per customer |
| `Average Tenure` | Mean customer tenure, in months |
| `Tenure Group` *(calculated column)* | Buckets tenure into six bands (0–12, 13–24, 25–36, 37–48, 49–60, 61+ months) for segment-level analysis |

Full formulas, logic, and formatting notes are in **`DAX Measure Documentation.docx`**.

---

## 🗂️ Data

The model is built on a single table (`Table1`) containing one row per customer, with fields covering:

- **Account info:** `customerID`, `tenure`, `Contract`, `PaymentMethod`, `MonthlyCharges`
- **Demographics:** `gender`, `SeniorCitizen`, `Partner`, `Dependents`
- **Services:** `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `TechSupport`, `DeviceProtection`, `StreamingMovies`
- **Target variable:** `Churn` (Yes/No)

This is based on the widely used Telco Customer Churn dataset structure.

---

## 🛠️ Tools Used

- **Power BI Desktop** — data modeling, DAX, and report design
- **DAX** — custom measures and calculated columns for churn/retention KPIs
- **Microsoft Word** — supporting documentation (executive summary, measure and dashboard docs)

---

## 🚀 Getting Started

1. Download `Telco.pbix`.
2. Open it in [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/downloads) (free).
3. Use the **Home** page to navigate between report sections, or use the slicers on each page to filter by segment.
4. No prior setup needed — the dataset is embedded in the file.

Prefer a quick look without installing anything? Open **`Telco Dashboard.pdf`** for a static view of all pages.

---

## 📄 Additional Documentation

- **Executive Insights Report.docx** — findings and recommendations for stakeholders
- **DAX Measure Documentation.docx** — full measure/column reference
- **Dashboard Documentation.docx** — page-by-page guide to the report

---

## 👤 Boyefa Halliday

Built as part of a customer churn analysis project — from business understanding through DAX modeling to dashboard delivery.

*Feel free to fork, explore the model, or reach out with questions/feedback.*
