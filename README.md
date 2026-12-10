# Predictive Analytics for Customer Retention in E-Commerce Platforms

An end-to-end data analytics and machine learning capstone project designed to identify silent customer attrition, isolate high-risk customer cohorts, and operationalize proactive retention workflows using **SQL**, **Python (`scikit-learn`)**, and **Microsoft Power BI**.

---

## Business Problem & Objective
In non-contractual e-commerce platforms, customers do not formally cancel subscriptions—they simply stop purchasing. Blanket discount campaigns erode profit margins by rewarding loyal buyers who would have purchased anyway.

This project addresses four core objectives across a dataset of **5,630 e-commerce customers** (20 attributes):
1. **Cohort & Friction Diagnostics (SQL):** Quantify baseline churn and isolate high-attrition segments across lifecycle tenure, service complaints, city tiers, and payment channels.
2. **Statistical Hypothesis Validation (SciPy):** Test behavioral drivers using Welch's two-sample $t$-tests and Chi-Square ($\chi^2$) tests of independence ($\alpha = 0.05$).
3. **Predictive Churn Modeling (Python):** Engineer domain-specific features (`OrderFrequencyRate`, `CashbackPerOrder`) and benchmark Logistic Regression against a Random Forest Classifier.
4. **Executive BI Operationalization (Power BI):** Deploy probability scores (`Churn_Probability`) into a two-page interactive Power BI dashboard with a filterable **High-Risk Customer Retention Call-List**.

---

## Key Empirical Findings
* **Baseline Attrition:** **16.84%** overall churn rate (`948` churned vs. `4,682` retained customers).
* **Early-Lifecycle Hazard ($H_1$):** Customers in their first **0–6 months** churn at **32.42%** (`697` of `2,150`), accounting for **73.52% of all platform defections** (Welch's $t = 35.09, p < 0.0001$).
* **Service Complaint Trigger ($H_2$):** Customers who raised a formal complaint (`Complain = 1`) churned at **31.67%**, nearly **3x higher** than complaint-free users (**10.93%**; $\chi^2 = 350.93, p < 0.0001$).
* **Order Velocity vs. Passive Browsing ($H_{3a}, H_{3b}$):** Active purchase recency (`DaySinceLastOrder`, $t = 12.43, p < 0.0001$) strongly differentiates retained users, whereas passive app browsing duration (`HourSpendOnApp`, $p = 0.1430$) has no statistically significant impact on retention.
* **Geographic & Payment Friction:** Tier 3 cities (**21.37%** churn) and Cash on Delivery / E-Wallet users (**24.90%** / **22.80%**) defect at substantially higher rates than Tier 1 cities (**14.51%**) and Credit Card users (**14.21%**).

---

## Machine Learning Benchmark (`n = 1,126` Unseen Test Set)

| Evaluation Metric | Logistic Regression (Baseline) | Random Forest Classifier (Champion) | Gain (RF vs. LR) |
| :--- | :---: | :---: | :---: |
| **Accuracy** | 80.55% | **98.49%** | +17.94% |
| **Precision** | 45.85% | **98.87%** | +53.02% |
| **Recall (Sensitivity)** | 84.21% | **92.11%** | +7.90% |
| **F1-Score** | 59.37% | **95.37%** | +36.00% |

* **Confusion Matrix (Random Forest):** `934` True Negatives, `175` True Positives, only `2` False Positives (preventing discount margin leakage), and `15` False Negatives.
* **Risk Tier Stratification (`N = 5,630`):**
  * **High Risk ($\ge 0.70$):** `853` customers (`15.15%`) — prioritized for immediate retention outreach.
  * **Medium Risk ($0.30–0.69$):** `106` customers (`1.88%`) — targeted with automated re-engagement nudges.
  * **Low Risk ($< 0.30$):** `4,671` customers (`82.97%`) — excluded from unnecessary promotional discounts.

---

## Power BI Executive Dashboard Preview

### Executive Churn & Risk Overview
![Power BI Executive Dashboard Overview](Power%20BI_Dashboard_Overview.png)

### High-Risk Customer Retention Call-List (`Risk_Tier = High Risk`)
![High-Risk Filtered Retention Call-List](Dashboard_HighRisk_Filtered.png)

---

## Repository File Inventory
* `Ecommerce_Customer_Churn_Analysis_and_Prediction(1).ipynb` — Complete Python workbook (EDA, SQLite cohort queries, hypothesis tests, feature engineering, ML modeling, and probability export).
* `Ecommerce_Customer_Churn_Analysis_and_Prediction.html` — Static HTML export of the executed Jupyter Notebook for instant browser viewing.
* `Ecommerce_Churn_Retention_Dashboard.pbix` — Interactive Microsoft Power BI Desktop report with custom DAX KPIs, segment slicers, and retention call-list.
* `Power BI_Dashboard_Overview.pdf` — Static PDF export of the Power BI dashboard.
* `churn_predictions_for_bi.csv` — Final ML-scored dataset (`5,630` records) with `Churn_Probability` and `Risk_Tier` assignments powering Power BI.
* `cleaned_ecommerce_churn.csv` — Cleaned and standardized customer dataset (`5,630` records).
* `ecommerce_churn.db` — Relational SQLite database used for ANSI SQL cohort segmentation.
* `E Commerce Dataset.xlsx` — Original raw e-commerce customer dataset.
* `Figure_4_1_Churn_Segmentation.png` through `Figure_4_4_Feature_Importance.png` — High-resolution analytical visualizations generated in Python.

---

## Tech Stack
* **Database & Querying:** SQLite / ANSI SQL (Cohort Segmentation, Multi-Dimensional Aggregations)
* **Programming & Statistical Modeling:** Python (`pandas`, `numpy`, `scipy.stats`, `scikit-learn`, `matplotlib`, `seaborn`)
* **Business Intelligence:** Microsoft Power BI Desktop (DAX Measures, Dynamic Slicers, Operational Call-List)

---

## Author
**Shreyas Prasad Padmashali**  
*Final-Year BCA (Data Analytics) | Aspiring Data Analyst*  
* **GitHub:** [github.com/shreyaspadmashali05-alt](https://github.com/shreyaspadmashali05-alt)
* **LinkedIn:** [linkedin.com/in/shreyaspadmashali](https://www.linkedin.com/in/shreyaspadmashali)
