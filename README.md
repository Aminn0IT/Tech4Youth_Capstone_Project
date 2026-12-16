# Data Analytics Capstone Projects

**Tech4Youth Advanced ICT Skills Training Programme: Data Analytics Track**

This repository contains my two completed capstone projects for the Tech4Youth Advanced ICT Skills Training Programme (implemented by GIZ and Tech Quest, with German cooperation, the European Union and the Danish Ministry of Foreign Affairs). Both projects were done in **Python**, following the programme's eight-stage implementation process: problem definition, data acquisition, data preparation, analysis, visualisation, interpretation, recommendations and presentation.

| No. | Project | Focus |
|-----|---------|-------|
| 1 | [Retail Sales Performance Analysis and Business Intelligence Dashboard](#project-1-retail-sales-performance-analysis-and-business-intelligence-dashboard) | Exploratory analysis, KPIs, profitability, trends and visualisation |
| 2 | [Healthcare Service Utilisation and Patient Experience Analysis](#project-2-healthcare-service-utilisation-and-patient-experience-analysis) | Descriptive statistics, service utilisation and statistical analysis |

---

## Repository Structure

```
.
├── README.md
├── 01-retail-sales-performance/
│   ├── data/
│   ├── notebook/
│   ├── report/
│   ├── dashboard/
│   └── presentation/
└── 02-healthcare-service-utilisation/
    ├── data/
    ├── notebook/
    ├── report/
    ├── dashboard/
    └── presentation/
```

> Adjust the folder names above to match what you upload.

---

## Project 1: Retail Sales Performance Analysis and Business Intelligence Dashboard

### Problem Statement
A retail organisation wants to evaluate its sales performance across products, regions, sales channels and customer segments. Management needs a consolidated analytical report and dashboard to understand revenue patterns, profitability and overall business performance.

### Objectives
- Clean, validate and organise the retail transaction data.
- Calculate and analyse KPIs: revenue, cost, profit and profit margin.
- Evaluate product, regional and sales-channel performance.
- Identify high-performing and underperforming products.
- Analyse monthly and seasonal sales patterns.
- Examine customer satisfaction in relation to business performance.
- Build a business intelligence dashboard.
- Provide evidence-based business recommendations.

### Dataset
- **File:** `[retail_sales_raw.csv]`
- **Source:** `[Kaggle]`
- **Key variables:** Order ID, Order Date, Customer ID, Product ID, Region, City, Units Sold, Unit Price, Discount, Revenue, Cost, Profit, Customer Satisfaction, Channel.

### Methodology
1. Data quality assessment and cleaning
2. Exploratory data analysis
3. Revenue, cost, profit and profit margin calculations
4. Product, regional and channel analysis
5. Monthly sales trend analysis
6. Customer satisfaction analysis
7. KPI development and dashboard design

### Key Findings

1. Financial Health: Total revenue generated is $574,897.35, with a healthy profit margin of 44.65% (total profit: $256,677.07).

2. Regional Drivers: The South ($181.1k) and North ($168.6k) regions are our primary revenue drivers, significantly outperforming the West ($118.5k) and East ($106.7k) regions.

3. Channel Performance: The Online channel commands the largest share of transactions and revenue (49.0%), closely followed by In-Store sales (42.9%). Wholesale makes up only a small fraction of the overall business (8.2%).

4. Product Champions: Product 2005 ($17.4k profit) and Product 2002 ($17.1k profit) are the highest profit generators across all segments.

### Business Recommendations
2. Scale Up Marketing and Inventory for 'Product 2005' and 'Product 2002'
Finding: These two products represent our highest overall profit contributions.
Action: Increase advertising spend on search and social channels targeting these specific SKUs. Bundle them with slow-moving products to increase average order values (AOV) and clear stagnant inventory.
3. Optimize In-Store Operations in the East and West Regions
Finding: The East and West regions lag behind South and North by over 35% in revenue generation.
Action: Audit physical in-store placements and regional marketing execution in East and West cities. Run local geo-targeted advertising campaigns (e.g., in Philadelphia, Baltimore, and Seattle) to boost traffic to physical retail branches.
4. Restructure Wholesale Channel Pricing and Partnerships
Finding: Wholesale contributes only 8.2% of the sales volume and revenue.
Action: Offer tiered volume discounts (e.g., progressive pricing structures for orders > 50 units) to incentivize wholesale partners. Target corporate accounts and B2B distributors with dedicated account executives to boost wholesale volume.
5. Restructure Customer Service and Feedback Loops
Finding: Over 4.4% of customer satisfaction records were missing, and the rest indicate a poor average score of 2.96.
Action: Establish a dedicated customer service ticketing system to ensure no client issues go unresolved. Set an operational target of resolving customer complaints within 24 hours to directly improve the overall customer experience rating.

### Deliverables
- Cleaned and documented dataset
- Data analysis report with charts and tables
- Retail sales dashboard
- Presentation of findings and recommendations

---

## Project 2: Healthcare Service Utilisation and Patient Experience Analysis

### Problem Statement
A healthcare facility wants to evaluate its service delivery and understand patterns in patient attendance, service utilisation, waiting times and patient satisfaction, in order to identify operational challenges and improve patient experience.

### Objectives
- Organise and clean the healthcare service data.
- Analyse patient attendance and service utilisation patterns.
- Examine waiting times across departments.
- Assess patient satisfaction patterns.
- Compare service delivery across departments and periods.
- Apply descriptive statistics and relevant statistical techniques.
- Develop meaningful healthcare visualisations.
- Recommend improvements to service delivery.

### Dataset
- **File:** `[Synthetic Data]`
- **Source:** `[Formulated]`
- **Key variables:** Anonymous Patient ID, Age Group, Gender, Department, Service Type, Visit Date, Visit Type, Arrival Time, Consultation Time, Waiting Time, Satisfaction Score, Service Outcome (Discharged, Referred or Admitted).
- **Data protection:** The dataset is synthetic or anonymised. It contains no personally identifiable patient information.

### Methodology
1. Data validation and cleaning
2. Patient attendance analysis
3. Departmental workload analysis
4. Average and median waiting-time calculations
5. Patient satisfaction analysis
6. Comparison of waiting times across departments
7. Identification of peak attendance periods
8. Statistical analysis of selected service delivery questions

### Key Findings
1. Workload and Volume Distribution
Emergency Department (ED) remains the primary driver of patient volume, representing 36% (354 visits) of total clinical workload.
General Medicine (253 visits) and Pediatrics (238 visits) represent stable, high-volume service lines, while Cardiology (141 visits) accounts for the lowest relative patient footprint.

2. Waiting Time Discrepancies (Average vs. Median)
Across all departments, there is a pronounced gap between average and median waiting times. For instance, in Pediatrics, the average
waiting time is 41.3 minutes while the median is only 22.8 minutes.
Insight: This gap is driven by extreme outliers (patients waiting up to 10 hours) rather than a systemic, day-to-day delay for all patients. Most patients are processed reasonably quickly, but a small cohort experiences severe delays.

3. Statistical Validity of Waiting Times (Kruskal-Wallis Test)
The Kruskal-Wallis H-test yielded a p-value of 0.5794 (H-statistic: 1.97), indicating no statistically significant difference in waiting time distributions across departments.
Insight: Operations, bottlenecks, and patient-handling efficiency are uniform across different clinics, suggesting systemic organization-wide workflow patterns rather than department-specific failures.

4. The Paradox of Waiting Time vs. Patient Satisfaction
Pearson correlation analysis revealed a near-zero correlation (r = 0.0053) between exact waiting times in minutes and patient satisfaction scores.
However, binned analysis (Patient Satisfaction Score by Waiting Time Duration) indicates that satisfaction is maintained at highly positive levels (average score 3.7) for waits under 1 hour. Average satisfaction scores begin a steep decline once wait times exceed the 2-hour threshold.
Insight: Patients have a high tolerance threshold for wait times up to 60 minutes. The critical threshold for negative sentiment is 120 minutes.

### Recommendations
1. Establish a Two-Hour Ceiling Alert System
Action: Implement an automated real-time tracking alert in the Electronic Health Record (EHR) system. Any patient exceeding 90 minutes in the waiting room should be flagged for immediate clinical triage or administrative service recovery.
Rationale: Binned analysis shows satisfaction remains stable up to 60 minutes and drops significantly after 120 minutes. Early interventions will protect satisfaction scores.

3. Establish an Outlier Incident Review Protocol
Action: Form a rapid-cycle quality improvement team to audit cases exceeding 180 minutes of waiting time (21 incidents identified in this cycle).
Rationale: Because median waiting times are low, addressing the root causes of these select outliers will significantly pull down average waiting times and mitigate extreme patient dissatisfaction.

3. Implement Cross-Departmental Resource Sharing
Action: Create a flexible floating nurse and administrative pool to dynamically shift support to high-volume units (particularly the Emergency Department) during peak arrival hours.
Rationale: Kruskal-Wallis results prove that operational delays are systemic rather than department-isolated, requiring a flexible, enterprise-wide resource allocation strategy.


### Deliverables
- Anonymised and cleaned healthcare dataset
- Healthcare service utilisation analysis report
- Patient waiting-time and satisfaction dashboard
- Statistical analysis of selected research questions

---

## Tools and Libraries
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib
- **Environment:** Google Colab / Jupyter Notebook

## How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/[AminnOIT]/[Tech4Youth_Capstone_Project].git
   ```
2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib
   ```
3. Open the notebook inside the project folder you want to explore and run the cells in order.

## Author
**Amechi Ezike**
Data Analytics Trainee, Tech4Youth Advanced ICT Skills Training Programme
`[LinkedIn or contact link]`

## Acknowledgements
Tech4Youth Advanced ICT Skills Training Programme, implemented by GIZ and Tech Quest, with German cooperation, the European Union and the Danish Ministry of Foreign Affairs.

