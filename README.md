#  Telecom — Inefficient Operator Analysis

## 📊 Dashboard Preview

![Dashboard](images/dashboard.png)

[Dashboard](images/dashboard.png)
##  Project Overview
This project analyzes telecom call data to identify inefficient operators based on performance metrics such as missed calls, waiting time, and outgoing activity.

The analysis includes:
- Exploratory Data Analysis (EDA)
- Operator performance metrics
- Statistical testing
- Interactive dashboard in Tableau

---

##  Problem Statement
Telecom systems rely on operator efficiency to provide high-quality service.

The objective of this project is to:
- Identify inefficient operators  
- Understand call behavior patterns  
- Validate differences using statistical analysis  
- Provide actionable insights  

---

##  Dataset Description
The dataset contains telecom call records, including:

- Call duration  
- Call direction (incoming/outgoing)  
- Internal vs external calls  
- Operator ID  
- Missed call indicator  

---

##  Exploratory Data Analysis (EDA)

Key insights:

- Outgoing calls dominate total activity  
- Internal calls represent a small proportion  
- Most calls are short (<200 seconds)  
- Call duration distribution is highly right-skewed  

### Call Duration Distribution

![Histogram](images/histogram.png) 

### Internal vs External Calls

![Internal vs External](images/internal_vs_external.png)

---

##  Operator Performance Metrics

To evaluate operator efficiency, the following metrics were calculated:

- **Missed Call Rate**  
- **Average Waiting Time**  
- **Outgoing Call Volume**

---

##  Operator Classification

Operators were classified using percentile-based thresholds:

- Efficient  
- Borderline  
- Inefficient  

---

##  Statistical Analysis

Statistical tests were applied:

- Normality tests  
- Mann-Whitney U test  

### Key Results:
- Significant differences found in:
  - Missed rate  
  - Waiting time  
- No significant difference in:
  - Outgoing calls  

---

##  Tableau Dashboard

An interactive dashboard was built to visualize:

- Call duration distribution  
- Internal vs external calls  
- Filters by call direction  

 **View Dashboard Here:**  
(https://public.tableau.com/app/profile/jorge.moncisvais/viz/CallMeMaybeTelecomProject/CallActivityDashboard)

---

##  Conclusions

- Most calls are short and follow expected telecom patterns  
- External calls dominate system activity  
- Inefficient operators show higher missed rates and waiting times  
- Statistical tests confirm meaningful differences  
- Dashboard enables easy data exploration  

---

##  References

- Pandas Documentation  
- SciPy Documentation  
- Tableau Documentation  
- DataCamp  
- Towards Data Science  

---

##  How to Run the Project

1. Clone this repository:
```
git clone https://github.com/Scantrax15/YOUR_REPO.git
```

2. Install dependencies:
```
pip install -r requirements.txt
```

3. Open the notebook:
```
notebooks/exploratory_analysis.ipynb
```

---

##  Author
Jorge Moncisvais Data Analyst | Reporting, Operations & Business Insights