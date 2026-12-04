# Association and Predictive Performance of Vital Signs Alone in Patient Clinical Outcomes

**Healthcare Data Analytics Project | Python, Data Cleaning, Statistical Analysis & Machine Learning**

> **Disclaimer:** This project uses AI-generated synthetic data (1,000 raw records; 878 analysed) for educational and analytical demonstration. The relationships between vital signs and outcomes were built into the synthetic data generator—the findings do not represent real patients, establish clinical relationships, or provide medical advice.

---

## 1. Project Overview & Business Problem

Routine vital signs—temperature, pulse rate, respiratory rate, systolic blood pressure, and diastolic blood pressure—are the fastest, lowest-cost measurements collected on hospital wards. Understanding how much prognostic signal they carry on their own helps clinicians avoid false reassurance when relying solely on single-time-point observations.

Using **878 cleaned patient records** across four clinical outcomes (**Improved**, **Unchanged**, **Referred**, and **Died**), this project answers three core questions:
1. **Statistical Associations:** Do the five vital signs differ significantly across the four patient outcome groups, and how large are the group-level differences?
2. **Predictive Performance:** How accurately can a multivariable model predict individual patient outcomes using vital signs alone?
3. **Predictive Sufficiency:** Are five baseline vital signs sufficient to classify all four clinical outcomes reliably against pre-specified performance thresholds?

**Tools & Libraries:** Python 3, pandas, NumPy, SciPy, Pingouin, scikit-learn, Matplotlib, Jupyter Notebook

---

## 2. Project Files

* [View Full Project Report (PDF)](Vital_Signs_Analysis_Report.pdf)
* [View Dirty (Raw) Dataset (Excel)](Dirty_Vital_Signs_Analysis_Dataset.xlsx)
* [View Cleaned Dataset (Excel)](Cleaned_Vital_Signs_Analysis_Dataset.xlsx)
* [View Analysis Notebook (ipynb)](Vital_Signs_Analysis_Code.ipynb)

---

## 3. Key Findings

### Statistical Associations (One-Way ANOVA & Kruskal–Wallis)
Across the 878 analysed records—**Improved** ($n = 427$, 48.6%), **Referred** ($n = 169$, 19.2%), **Unchanged** ($n = 163$, 18.6%), and **Died** ($n = 119$, 13.6%)—all five vital signs differed significantly across outcome groups (Holm-adjusted $p < 0.001$) with **large effect sizes** ($\eta^2 > 0.14$):

| Vital Sign | Improved Mean | Unchanged Mean | Referred Mean | Died Mean | ANOVA $\eta^2$ | Kruskal–Wallis $\epsilon^2$ | Interpretation |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Respiratory Rate (breaths/min)** | 14.01 | 17.39 | 21.41 | 23.07 | **0.373** | **0.372** | Large effect ($p < 0.001$; strongest signal) |
| **Pulse Rate (bpm)** | 74.54 | 87.77 | 98.40 | 101.82 | **0.332** | **0.343** | Large effect ($p < 0.001$) |
| **Temperature (°C)** | 36.61 | 37.08 | 37.44 | 37.50 | **0.288** | **0.298** | Large effect ($p < 0.001$) |
| **Diastolic BP (mmHg)** | 83.77 | 78.34 | 72.96 | 70.88 | **0.211** | **0.220** | Large effect ($p < 0.001$) |
| **Systolic BP (mmHg)** | 136.45 | 126.75 | 120.15 | 116.53 | **0.174** | **0.169** | Large effect ($p < 0.001$) |

<img width="1600" height="640" alt="vs_effect_sizes" src="https://github.com/user-attachments/assets/bb0e5023-4d01-4d16-8041-337c0a68475b" />


* **Post-Hoc Overlap Between `Referred` and `Died`:** Tukey HSD and Dunn–Holm pairwise tests showed that `Improved` and `Unchanged` separated cleanly from worse outcomes, whereas **`Referred` and `Died` were statistically indistinguishable** on temperature ($p = 0.888$), pulse rate ($p = 0.283$), systolic BP ($p = 0.308$), and diastolic BP ($p = 0.315$), differing only slightly on respiratory rate (+1.65 breaths/min, $p = 0.017$).
* **Multicollinearity Check:** Temperature, pulse rate, and respiratory rate were strongly correlated ($r = 0.71$ to $0.78$), behaving like five noisy readings of one underlying severity signal (maximum $\text{VIF} = 3.2$).

### Predictive Performance & Sufficiency (Multinomial Logistic Regression)
Evaluated on **176 unseen test patients** (85 Improved, 33 Unchanged, 34 Referred, 24 Died), the class-balanced Multinomial Logistic Regression model outperformed the plain model on minority-class detection but **failed all three pre-specified sufficiency pass marks**:

| Metric / Sufficiency Criterion | Plain Model | Balanced Model | Benchmark / Target | Status |
| :--- | :---: | :---: | :---: | :---: |
| **Accuracy (95% CI)** | 52.8% | **53.4%** (46.0%–60.8%) | Lower 95% CI > 48.3% baseline | **Failed** |
| **Macro-F1** | 0.381 | **0.459** | Target $\ge 0.700$ | **Failed** |
| **Macro Recall (Balanced Accuracy)** | 39.4% | **49.5%** | Baseline: 25.0% | Modest gain |
| **Macro ROC-AUC (One-vs-Rest)** | 0.759 | **0.765** | Died AUC: 0.875; Improved: 0.792 | Fair ranking |
| **Minimum Per-Class Recall** | 3.0% (Unchanged) | **14.7% (Referred)** | Target $\ge 60.0\%$ for all classes | **Failed** |

<img width="1600" height="680" alt="vs_outcome_recall" src="https://github.com/user-attachments/assets/b2ed129e-d33e-4ac5-85ed-4c71b39e7558" />


* **Per-Outcome Recall (Balanced Model):** **Died: 70.8%** (17/24), **Improved: 67.1%** (57/85), **Unchanged: 45.5%** (15/33), and **Referred: 14.7%** (5/34 — 13 of 34 were misclassified as `Died`).
* **Core Takeaway:** Even when every predictor shows a statistically significant, large group-level effect ($\eta^2$ up to 0.37), shared severity overlap across groups prevents reliable individual-level classification—proving that **strong statistical association does not guarantee predictive sufficiency**.

---

## 4. Illustrative Recommendations & Next Steps

### Clinical & Analytical Recommendations (Illustrative)
* **Use Vital Signs for Screening, Not Standalone Labelling:** Because the model ranks risk well for mortality ($\text{AUC} = 0.88$) but generates high false-alarm rates (precision 42.5% for `Died`), use vital-sign scores as an early-warning triage aid rather than a definitive outcome classifier.
* **Prioritise Respiratory Rate Monitoring:** Respiratory rate delivered the largest statistical effect ($\eta^2 = 0.373$) and strongest model weight (+0.73 SD toward `Died`), making accurate manual respiratory counts critical on general wards.
* **Incorporate Context Beyond Vital Signs:** Distinguishing patients who require referral from those at immediate mortality risk requires clinical context—such as diagnosis, comorbidities, lab markers, and clinician judgement—not vital signs alone.

### Technical Next Steps
1. **Real-World Clinical Validation:** Replicate the workflow on anonymised, ethically approved hospital datasets enriched with age, diagnosis, comorbidities, oxygen saturation ($\text{SpO}_2$), consciousness level (AVPU/GCS), and laboratory panels.
2. **Longitudinal Trajectory Modelling:** Replace single-point vitals with repeated time-series measurements to evaluate rate-of-change features and benchmark against established early-warning scores (e.g., NEWS2).
3. **Clinically Actionable Binary Framing:** Evaluate a binary escalation target (`Referred or Died` vs. `Improved or Unchanged`) where physiological overlap between `Referred` and `Died` strengthens rather than penalises classification.
4. **Validation Hygiene & Model Exploration:** Use a dedicated validation set or nested cross-validation for model selection and compare non-linear ensembles (Random Forest, Gradient Boosting) against the logistic regression baseline.

---

## 5. Methodology & Reproducibility

<details>
<summary><strong>Click to expand Data Cleaning, Assumption Checks & Modelling Details</strong></summary>

### Data Cleaning & Validation Pipeline
The raw dataset (`1,000 rows × 7 columns`, `Synthetic_Healthcare_Vitals_Outcomes_1000.xlsx`) underwent a logged, rule-based cleaning pipeline:
* **Deduplication & Standardisation:** Removed **12 exact duplicate rows** (confirming 988 unique `Patient_ID`s), stripped unit strings from **364 text-formatted vital cells** (`°C`, `bpm`, `breaths/min`, `mmHg`), and standardised **16 inconsistent outcome spellings** into 4 canonical labels.
* **Plausibility & Consistency Rules:** Replaced **25 impossible or physiologically inconsistent values** with `NaN` without guessing—including extreme readings (e.g., temperature `3.8°C`/`52°C`, pulse `320 bpm`, systolic BP `0`) and **9 records where diastolic BP $\ge$ systolic BP**.
* **Missing-Data Handling & Outliers:** Excluded **110 records** (11.1% of 988) with at least one missing vital sign via complete-case analysis without imputing outcomes ($\chi^2 = 2.27, p = 0.518$ across outcomes, confirming missingness was unrelated to outcome). Retained **23 plausible statistical outliers** ($1.5 \times \text{IQR}$ rule) as valid clinical extremes, yielding **878 complete records**.

### Statistical & Machine Learning Setup
* **Assumption Checks & Hypothesis Tests:** Evaluated within-group skewness, excess kurtosis, Shapiro–Wilk normality, and median-centred **Levene's test** (all $p > 0.15$). Used classical **one-way ANOVA** ($\eta^2, \omega^2$) with **Tukey HSD** post-hoc tests as primary analyses, confirmed by **Welch ANOVA** and **Kruskal–Wallis** ($\epsilon^2$) with Holm-adjusted Dunn tests, plus Pearson/Spearman correlations and VIF.
* **Preprocessing & Split:** Stratified 80:20 train-test split (`702` train / `176` test, `random_state=20261114`). Fitted `StandardScaler` exclusively on the training set before transforming test features.
* **Algorithms & Sufficiency Criteria:** Benchmarked plain vs. class-balanced `LogisticRegression(max_iter=2000)` against a majority-class baseline (`Improved`, 48.3%) across three pre-registered pass marks: Macro-F1 $\ge 0.70$, per-class recall $\ge 60\%$, and lower 95% accuracy confidence limit $> 48.3\%$.

</details>

---

## 6. Limitations

* **Synthetic Data Generation:** Records were synthetically generated from an underlying severity score plus noise; effect sizes and accuracies reflect generator parameters rather than real-world physiology.
* **Five Vital Signs at a Single Time Point:** Demographics, diagnoses, comorbidities, lab tests, treatments, and longitudinal vital-sign trends were intentionally excluded.
* **Small Hold-Out Test Set & Single Split:** Evaluation used one 176-patient test split (24 deaths, 33 unchanged, 34 referred), producing wide confidence intervals and slight selection optimism from choosing the balanced model on the test set.
* **No External Validation:** Results have not been validated on real-world multi-centre hospital records.

---

**Author:** Nrs Umar Ramadan — Healthcare / Clinical Data Analyst | Registered Nurse  
**Connect:** [LinkedIn](https://www.linkedin.com/in/umar-ramadan-b11a1a445) | [Email](mailto:umarramadan206@gmail.com)
