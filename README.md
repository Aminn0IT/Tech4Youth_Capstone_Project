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
- **File:** `[dataset file name]`
- **Source:** `[source of the dataset]`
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

1. **Financial health:** Total revenue was \$574,897.35, with a profit margin of 44.65% (total profit: \$256,677.07).
2. **Regional drivers:** The South (\$181.1k) and North (\$168.6k) are the main revenue drivers, clearly ahead of the West (\$118.5k) and East (\$106.7k).
3. **Channel performance:** Online is the largest channel at 49.0% of transactions and revenue, followed by In-Store at 42.9%. Wholesale contributes 8.2%.
4. **Product champions:** Product 2005 (\$17.4k profit) and Product 2002 (\$17.1k profit) are the top profit generators.
5. **Customer experience warning:** Average customer satisfaction is 2.96 / 5.0, which is well below target and signals a high risk of customer churn.

### Business Recommendations
`[Add your five recommendations here]`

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
- **File:** `[dataset file name]`
- **Source:** `[source of the dataset]`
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
`[Add your main findings here, for example busiest departments, longest waiting times, peak periods and satisfaction patterns]`

### Recommendations
`[Add your recommendations here]`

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

