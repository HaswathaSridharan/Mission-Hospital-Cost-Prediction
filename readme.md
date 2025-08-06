# 📊 Cost Modeling & Package Pricing Strategy – Mission Hospital

## 🏥 Overview
This project analyzes flat-rate package pricing for cardiac treatments at Mission Hospital. Due to varying patient demographics, clinical complexity, and treatment intensities, a one-size-fits-all model is financially unsustainable. We leverage clinical data and statistical models to identify key cost drivers and recommend data-driven package pricing strategies.

---

## 🔧 Data Engineering & Preprocessing

### 🩺 Imputation Strategy – Blood Pressure
- Missing BP values for patients under 18 were imputed as **"Normal"**.
- Justified by:
  - >85% of pediatric patients had normal BP
  - BP clustering observed around 100/60 mmHg
  - Backed by **AAP clinical guidelines**

### ⚙️ Clinical Variable Transformation
- Binary conversion (0 = Normal, 1 = Abnormal) for:
  - Urea, Creatinine, Hemoglobin, Heart Rate (HR), Respiratory Rate (RR)
- Clinical thresholds based on age- and gender-specific norms from:
  - Cleveland Clinic, Medscape, University of Iowa

### 📅 Age Categorization
- Bins used: `<10`, `11–25`, `26–50`, `≥50`

---

## 📈 Descriptive Statistics & Insights

### 🧑‍🤝‍🧑 Demographics
- 65% of patients fall in `<10` or `≥50` age groups
- 67% of patients are male

### 💰 Cost by Age
| Age Group | Avg. Total Cost (INR) |
|-----------|------------------------|
| ≤10 yrs   | ₹1.5 Lakh              |
| 11–25 yrs | ₹1.5 Lakh              |
| 26–50 yrs | ₹2.0 Lakh              |
| ≥50 yrs   | ₹2.5 Lakh              |

> Cost increases significantly with age.

### 🧠 Implant Usage
- 47% in 26–50 age group had implants
- Overall implant rate ~20%

---

## 🏥 Clinical & Operational Cost Drivers

### 💉 High-Impact Conditions
- **CAD-DVD**, **CAD-TVD**, **RHD** – High frequency & high cost
- **ACHD**, **OS-ASD** – Low frequency but still costly

### 🚑 Mode of Arrival
| Mode       | % of Patients | Avg. Cost |
|------------|----------------|------------|
| Walk-In    | 82%           | ₹190,000   |
| Ambulance/Transfer | 15%   | ₹286,000   |

> Ambulance cases incur significantly higher cost.

### ⏳ Length of Stay (LOS)
- ICU: 1–3 days common; ≥8 days rare but expensive (>₹4.5 Lakhs)
- Ward: 6–10 days most frequent; Cost spikes after 10 days

---

## 📊 Statistical Analysis

### 🧪 Tests Performed
- **t-tests** & **Mann-Whitney U**: Binary predictors (0 vs 1)
- **ANOVA + Tukey**: Multiclass features (e.g., BP Category, Age Bin)

### ✅ Significant Cost Drivers (p < 0.01)
- IMPLANT, RR_STATUS_Normal, CAD-DVD, Diabetes2, ELECTIVE, RHD

### ❌ Non-significant Features
- Diabetes1, CREATININE_STATUS_Normal, hypertension2

### 🔁 BP Category Simplified
- **Normal**
- **Moderate** (Elevated + Stage 1)
- **High Risk** (Stage 2 + Crisis)

---

## 🔮 Predictive Modeling Results

| Metric            | With LOS (`df_test1`) | Without LOS (`df_test2`) |
|-------------------|------------------------|---------------------------|
| **OLS R²**        | 0.849                  | 0.525                     |
| **Adjusted R²**   | 0.831                  | 0.479                     |
| **Linear R²**     | 0.637                  | 0.190                     |
| **Ridge R²**      | 0.637                  | 0.197                     |
| **Lasso R²**      | 0.636                  | 0.252                     |
| **RMSE (Linear)** | 0.277                  | 0.413                     |

### 📌 Insight
- **LOS inclusion significantly improves predictive accuracy**
- Without LOS: Models simulate early-stage predictions before hospitalization duration is known



