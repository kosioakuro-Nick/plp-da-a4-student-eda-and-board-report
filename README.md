
# Student Performance EDA & Duka Electronics H1 2026 Board Report

## Project Overview & How to Run
This repository contains two data analysis deliverables:
1. **County Education Office EDA (`student_eda.ipynb`):** Exploratory analysis of 1,200 student records to identify learners at academic risk and guide budget allocation for a learner-support programme.
2. **Duka Electronics H1 2026 Board Report (`board_report.ipynb`, `reports/duka_board_report.png`, `dashboard.md`):** A mobile-friendly one-page visual report and live Looker Studio dashboard reviewing H1 2026 sales performance.

### Setup Instructions
```bash
pip install -r requirements.txt
python generate_data.py
```
Run `student_eda.ipynb` and `board_report.ipynb` from top to bottom to reproduce all tables and charts.

---

## Engagement 1: Five Key Student Performance EDA Insights
1. **Overall Academic Readiness:** Across 1,200 learners, the average score is **72.01** (`SD = 9.11`), with **8.25% (99 students)** falling into the **At Risk (< 60)** band and requiring immediate support.
2. **Study Time is the Strongest Driver:** Weekly `study_hours` shows the strongest correlation with `average_score` (**r = 0.704**, **R² = 0.495**), with each extra study hour associated with a **+2.12-point** gain.
3. **Attendance Reinforces Performance:** `attendance_rate` correlates moderately with scores (**r = 0.359**); Public school learners with low attendance (`≤ 70%`) average **64.94** versus **73.96** for high-attendance peers.
4. **Persistent Public–Private Score Gap:** Private school learners outscore Public school learners by **+5.55 points** overall (**76.01** vs. **70.46**), and this gap persists across every attendance band and study-hour quartile.
5. **County-Level Risk Concentration:** **Nairobi (9.24%)**, **Mombasa (8.96%)**, and **Nyeri (8.87%)** record the highest shares of At-Risk learners, while Public schools account for **87 of the 99** At-Risk learners overall.

---

## Engagement 2: Duka Electronics H1 2026 Board Report

![Duka Electronics H1 2026 Board Report](reports/duka_board_report.png)

### Board Summary
Duka Electronics generated **KES 71.8 million** across **1,000 orders** in the first half of 2026, averaging **KES 71,793** per order. Sales grew steadily through the first quarter to peak at **KES 13.5 million** in April before slowing by **19%** to **KES 10.9 million** in June. **Laptops** drove **58%** of total revenue (**KES 41.5 million**), followed by **Tablets** (**27%**) and **Phones** (**12%**). Meanwhile, **Headphones** and **Chargers** accounted for over one-third of all items sold but brought in less than **3%** of revenue. Regionally, **Nairobi** led with **36%** of sales (**KES 26.1 million**), while **In-store** purchases generated **57%** and **Online** orders captured **32%**. To reverse the second-quarter dip in the second half of the year, Duka should prioritize **Laptop** and **Tablet** promotions, bundle accessories with major devices, strengthen online checkout conversion, and expand targeted campaigns in **Kisumu** and **Eldoret**.
