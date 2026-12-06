# Social Events Sales Data Cleaning & Seasonal Analysis (CRISP-DM)

This is an end-to-end data cleaning and exploratory sales analysis project for an event organizing company in Kenya, built using **Python, Pandas, NumPy, Matplotlib, and Seaborn** following the **CRISP-DM (Cross-Industry Standard Process for Data Mining)** framework.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [CRISP-DM Workflow](#crisp-dm-workflow)
  - [1. Business Understanding](#1-business-understanding)
  - [2. Data Understanding](#2-data-understanding)
  - [3. Data Preparation](#3-data-preparation)
  - [4. Modeling & Exploratory Analysis](#4-modeling--exploratory-analysis)
  - [5. Evaluation](#5-evaluation)
  - [6. Deployment](#6-deployment)
- [Visual Insights](#visual-insights)
- [How to Run Locally](#how-to-run-locally)
- [Key Business Recommendations](#key-business-recommendations)

---

## Project Overview
Event organizing companies frequently collect booking records across multiple channels, resulting in messy spreadsheets with typos, inconsistent currency formats, mixed date styles, and duplicate entries. 

This project transforms **3,090 raw booking records** (`2024–2025`) into a clean, analysis-ready dataset across **8 social event categories**:
1. **Weddings**
2. **Birthdays**
3. **Graduation Ceremonies**
4. **Traditional Festivals**
5. **Baby Shower Parties**
6. **Gender Reveal Parties**
7. **End of Year Parties**
8. **Team Building Parties**

---

## Repository Structure

```text
social-events-sales-crisp-dm/
├── charts/
│   ├── revenue_by_category.png       # Total realized revenue per event category
│   └── seasonal_heatmap.png          # Category-by-season revenue heatmap
├── data/
│   ├── social_events_sales.csv     # Raw uncleaned dataset (3,090 rows)
│   └── cleaned_social_events_sales.csv   # Standardized output dataset
├── notebooks/
│   └── crisp_dm_social_events.ipynb  # Interactive Jupyter Notebook walkthrough
├── src/
│   └── clean_and_analyze.py          # Modular Python pipeline
├── README.md                         # Project documentation
└── requirements.txt                  # Python dependencies
```

---

## CRISP-DM Workflow

### 1. Business Understanding
The objective is to clean noisy booking logs so leadership can:
- Identify which social event categories generate the highest realized revenue.
- Measure seasonal demand swings across Kenyan operating quarters.
- Quantify revenue leakage caused by booking cancellations and unstandardized pricing.

### 2. Data Understanding
While auditing `social_events_sales.csv` I uncovered several real-world data quality issues:
- **Duplicate Bookings:** 90 exact duplicate `booking_id` records inflating gross sales.
- **Inconsistent Labels:** Category typos and abbreviations (`"Weddng"`, `"bday party"`, `"EOY party"`) and city shorthand (`"Nbi"`, `"Msa"`).
- **Dirty Numeric Fields:** Package prices containing text prefixes (`"KES"`, `"Ksh"`), commas, negative glitches, `"Quote Pending"` strings, and missing (`NaN`) cells.
- **Mixed Date Formats:** Dates stored simultaneously as `YYYY-MM-DD`, `DD/MM/YYYY`, and `Mon DD, YYYY`, plus invalid date strings.

### 3. Data Preparation
Using **Pandas** and **NumPy**, I was able to do some cleaning and execute the following transformations:
- **Deduplication:** Droped repeated `booking_id` entries while preserving the first valid record.
- **Text Standardization:** Normalized whitespace/casing and mapped all variants into the 8 event categories and 7 cities (*Nairobi, Mombasa, Kisumu, Nakuru, Eldoret,Naivasha,Kiambu*).
- **Numeric Sanitization & Imputation:** I also Striped currency prefixes and commas via regex, converted accidental negatives using `.abs()`, and imputed missing prices using each category's **median package price** so high-ticket weddings do not skew smaller social parties.
- **Feature Engineering:** Parsed mixed date strings with `pd.to_datetime(..., format="mixed")` and used `np.select()` to map dates into four seasonal windows:
  - `Q1: Festive & Dry Peak (Dec-Feb)`
  - `Q2: Long Rains Off-Peak (Mar-May)`
  - `Q3: Mid-Year Holiday Peak (Jun-Aug)`
  - `Q4: Graduations & Corporate Surge (Sep-Nov)`
- **Realized Revenue Calculation:** Excluded `Cancelled` bookings from realized revenue totals.

### 4. Modeling & Exploratory Analysis
- I built a category-by-season pivot tables to compare revenue contribution across all 8 social event lines.
- Computed a **Seasonal Demand Index** (`Quarterly Category Revenue / Average Quarterly Revenue`) to flag peak seasons (`> 1.15`) and off-peak dips (`< 0.85`).

### 5. Evaluation
Automated data quality assertions and business logic checks confirm:
- **Reconciliation Check:** `bookings["booking_id"].nunique() == len(bookings)` with `0` missing values in critical fields (`event_category`, `event_date`, `package_price`).
- **Seasonal Validation:** Confirmed expected surges in **August** and **December** for Weddings/Traditional Festivals, **September–November** for Graduation Ceremonies and Team Building Parties, and **December** for End of Year Parties.
- **Cancellation Leakage:** Cross-tabulated booking status percentages across categories to pinpoint where cancellations erode revenue.

### 6. Deployment
- Exported the clean dataset (`data/cleaned_social_events_sales.csv`) for downstream BI dashboards (Power BI / Tableau).
- Generated high-resolution visualizations in `charts/` and published the reproducible pipeline to GitHub.

---

## Visual Insights

### Total Realized Revenue by Category
![Total Revenue by Category](charts/revenue_by_category.png)

### Seasonal Demand Heatmap
![Seasonal Revenue Heatmap](charts/seasonal_heatmap.png)

---

## How to Run Locally

1. **Clone the repository:**
   ```bash
   git clonehttps://github.com/MLM-47/social-events-sales-analysis.git
   cd social-events-sales-analysis
   ```

2. **Create a virtual environment and install dependencies:**
   ```bash
   python -m venv venv
   source venv/bin/activate        # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Run the cleaning and analysis script:**
   ```bash
   python src/clean_and_analyze.py
   ```
   Or open `notebooks/crisp_dm_social_events.ipynb` in VS Code / Jupyter to step through each CRISP-DM phase interactively.

---

## Key Business Recommendations
1. **Dynamic Peak Pricing:** Introduce premium package tiers during **August** and **December** for *Weddings* and *End of Year Parties* when demand indices exceed `1.15`.
2. **Off-Peak Promotional Bundles:** Offer discounted weekday or **May** packages for *Birthdays*, *Baby Showers*, and *Team Building Parties* to smooth cash flow during the long rains off-peak season.
3. **Source Data Validation:** Replace free-text category and price inputs in booking forms with dropdown menus and numeric validation rules to prevent dirty records at entry.

---

## Author
**Mike Levix**  
- GitHub: [@<https:/</github.com/MLM-47>]
📖 **Read the full walkthrough on Medium:** [Cleaning Messy Event Sales Data Using Python, Pandas, NumPy, and CRISP-DM](https://medium.com/@mlevix23/cleaning-messy-event-sales-data-using-python-pandas-numpy-and-crisp-dm-424236e98572)


