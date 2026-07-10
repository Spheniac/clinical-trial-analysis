# Clinical Trial Analysis: Evaluating Medication B Adoption

## 📊 Dashboard Link

https://www.kaggle.com/datasets/taweilo/medical-trial-dataset/data

---

## 📝 Problem Statement

A pharmaceutical company, XYZ, wants to evaluate whether switching patients from Medication A to Medication B is a viable clinical and business decision. The company needs to assess:
- **Usage patterns** — How is each medication being used monthly?
- **Switching behavior** — When and how do patients transition between medications?
- **Dosing trends** — Does dosing change before and after switching?
- **Clinical efficacy** — Does Medication B maintain clinical outcomes comparable to Medication A?
- **Cost-effectiveness** — At what price point does Medication B become cost-competitive?

The goal is to provide data-driven recommendations to support the adoption of Medication B.

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| **Python (pandas, numpy, matplotlib, seaborn, scipy)** | Data cleaning, exploratory analysis, and statistical testing |
| **Jupyter Notebook** | Interactive environment for analysis and documentation |
| **Power BI** | Dashboard creation and visualization |
| **DAX** | Custom measures for dashboard metrics |

---

## 📂 Steps Followed

### 1. Data Understanding & Cleaning
- Explored two datasets: `Admin.csv` (patient medication records) and `Labs.csv` (laboratory results)
- Standardized date formats and converted data types
- Handled missing values (dropped 302 rows with null patient IDs)
- Removed non-numeric lab values (`'>8250'`, `'INVALID'`)
- Merged datasets on patient ID for unified analysis


### 2. Exploratory Data Analysis (EDA)
- Analyzed medication distribution (1,802 patients on Med A, 220 on Med B)
- Examined lab value distributions by medication
- Identified extreme outliers in lab values (up to 2,750 units)
- Checked for missing values and data quality issues

*![Lab Value Distribution](images/lab_value_distribution.png)*
![Image](https://github.com/user-attachments/assets/ffffced9-0807-4984-8024-fb83075e12d6)

### 3. Statistical Testing
- Performed Mann-Whitney U test to compare lab values between medications
- **Result**: No statistically significant difference (p = 0.383)
- Concluded that Med B is clinically comparable to Med A

*![Statistical Results](images/statistical_results.png)*
![Image](https://github.com/user-attachments/assets/385d081a-6870-4084-899f-6d031233a8be)

### 4. Switching Analysis
- Identified **81 switchers** (patients who moved from Med A to Med B)
- Found **15 direct starters** (patients who began on Med B without prior Med A)
- Analyzed switch timing:
  - **76 patients** switched in September
  - **15 patients** switched in October
  - **5 patients** switched in November
- Calculated average time on Med A before switch: **10.05 weeks**

*![Switching Analysis](images/switching_analysis.png)*
![Image](https://github.com/user-attachments/assets/f0224936-9ab1-4531-bf8d-62355dc99304)

### 5. Dosing Analysis
- Compared average monthly doses:
  - **Med A**: 5,194 units per patient
  - **Med B**: 6.33 units per patient
- **Dose reduction**: Med B requires **~99.88% fewer units**
- Analyzed dose stability: **100%** of second doses matched the first dose
- Examined dosing patterns by switch month:
  - September switchers: Med A (5,387 units) → Med B (6.81 units)
  - October switchers: Med A (4,959 units) → Med B (3.23 units)

*![Dosing Analysis](images/dosing_analysis.png)*
![Image](https://github.com/user-attachments/assets/f316a67d-4ab4-40ff-92eb-387a8467a432)

### 6. Lab Value Consistency (Switchers Only)
- Compared lab values for switchers while on Med A vs. Med B:
  - **Med A (before switch)**: Median = 12.2
  - **Med B (after switch)**: Median = 12.3
- Confirmed that lab values remained stable after switching


### 7. Cost-Effectiveness Analysis
- Calculated monthly cost per patient (at $1 per 100 units):
  - **Med A**: $51.94 per patient per month
  - **Med B**: $0.063 per patient per month
- **Cost savings**: $51.88 per patient per month
- **Annual savings**: $622.52 per patient
- **Breakeven price**: Med B can be priced at **$8.21 per unit** to match Med A's monthly cost

*![Cost Analysis](images/cost_analysis.png)*
![Image](https://github.com/user-attachments/assets/94381fe1-e57d-4698-9b64-f292738cdf72)

### 8. Dashboard Creation
- Built an interactive Power BI dashboard with:
  - KPI cards (total patients, switchers, p-value, cost savings)
  - Clinical efficacy visuals (median lab values, quartile summary)
  - Switching analysis visuals (switchers by month, start type, time to switch)
  - Dosing visuals (average dose, monthly trends, before/after switch)
  - Cost & breakeven visuals (monthly cost, savings, annual comparison)
  - Second dose & lab consistency visuals (100% dose match, lab stability)

*![Dashboard Overview](images/dashboard_overview.png)*
![Image](https://github.com/user-attachments/assets/440dbf4a-b4be-454a-8e44-6217ea2bc913)

---

## 🔍 Key Insights

| Insight | Finding |
|---------|---------|
| **Clinical Equivalence** | No significant difference in lab values between Med A and Med B (p = 0.383) |
| **Switching Patterns** | 81 patients switched (76 in September, 15 in October, 5 in November) |
| **Time to Switch** | Average of 10 weeks on Med A before switching |
| **Dose Reduction** | Med B requires ~99.88% fewer units per patient per month |
| **Dose Stability** | 100% of second doses matched the first dose |
| **Lab Consistency** | Median lab values for switchers: 12.2 (Med A) vs. 12.3 (Med B) |
| **Cost Savings** | $51.88 saved per patient per month (at current pricing) |
| **Pricing Flexibility** | Med B can be priced at $8.21 per unit and still match Med A's cost |

---

## 📌 Recommendations

1. **Proceed with Med B adoption** — Clinical efficacy is comparable to Med A
2. **Leverage cost advantage** — Med B's dramatic dose reduction offers significant pricing flexibility
3. **Standardize the switch protocol** — Consistent dosing and timing simplifies implementation
4. **Monitor early data** — Small sample sizes (October: n=10) may warrant additional validation

---

## 📁 Repository Structure
├── README.md

├── clinical_trial_analysis.ipynb # Jupyter Notebook with full analysis

├── merged_clinical_data.csv # Cleaned merged dataset

├── dashboard.pbix # Power BI dashboard file

├── dashboard.pdf # Exported PDF of dashboard
