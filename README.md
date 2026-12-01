# Vignesh Hariharan | Data and Analytics | SQL · Python · Snowflake · dbt · Tableau

<div align="center">
  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/h-vignesh/)
[![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)](https://public.tableau.com/views/Multi-TouchAttributionAnalysis/Multi-TouchAttributionAnalysis)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Vignesh-Hariharan)

</div>

**[Portfolio — experience, case studies and résumé](https://vignesh-hariharan.github.io/)**

## 👋 About Me

Data and analytics professional with **8+ years** in data-intensive roles, including **3+ years** building reporting and data products on Snowflake. Currently on an **Instacart** client assignment through Apex Systems (Toronto), supporting retailer platform launches with Solution Architecture and Engineering. Previously at **StackAdapt**, commercial analytics and reporting for Revenue and Account teams. Earlier at **Amazon**, catalog operations, quality analytics, and automation.

**What I do:**
- 🔧 Automated about 80 recurring manual reporting runs a week at StackAdapt with Kestra on AWS, across Snowflake, Redshift, and MySQL
- 📊 Define metrics and build reporting for Revenue, Account, and operations teams
- 🤖 Build dbt models (staging → intermediate → marts) with tests and CI, plus data-quality checks and source reconciliation in reporting pipelines
- 📈 Design self-service analytics tools used by cross-functional teams

> Portfolio projects use public and synthetic datasets; nothing comes from an employer. Production work is described in the experience section above.

---

## 💼 Recent Experience

**Business Analyst, Solution Delivery** @ Instacart (client assignment through Apex Systems)

- Supported seven Storefront Pro retailer launches and about 20 web, iOS, and Android environment setups
- Translated retailer requirements into SQL checks, UAT, defect triage, and go-live readiness
- Validate catalog, configuration, and retail-media reporting inputs across partner environments with Architecture and Engineering

**Data Architecture Analyst** @ StackAdapt

- Built 10+ reporting products (REST APIs → Snowflake → Tableau/ThoughtSpot), including SLA and time-in-status reporting
- Modeled reusable datasets across Snowflake, Redshift, and MySQL for attribution, reach/frequency, cohort, and geo analysis
- Added schema, freshness, and anomaly checks with source-platform reconciliation

**Programmatic Media Analyst** @ StackAdapt

- Delivered pre- and post-campaign reviews for 40+ enterprise brands; supported 10+ RFPs that contributed to six client wins
- Developed a Python-based GUI tool for self-service data extraction, used by 35+ colleagues and cutting data pulls from days to hours
- Designed standardized dashboard frameworks in Tableau and ThoughtSpot

**Catalog Analyst → Senior Catalog Analyst** @ Amazon

- Built Python automation for product categorization using keyword matching and business rules; classified 40,000+ products and freed about 7 FTE a year
- Led quality audits and monthly scorecards for 35 associates and 5 leads; root-cause work led to an upstream fix across 271 product types, saving about 4 FTE a year
- Redesigned daily work allocation for a 21.8% throughput lift; trained 32 team members; recognized with "First Among Equals" and "Einstein Award"

---

## 🚀 Featured Portfolio Projects

### 1️⃣ [Salesforce Opportunity Analytics Pipeline](https://github.com/Vignesh-Hariharan/salesforce-analytics-pipeline)
<img align="right" width="100" src="https://cdn-icons-png.flaticon.com/512/2891/2891415.png"/>

Request-driven reporting pipeline for Salesforce opportunity data. Tagging an Asana
task queues a run; a 6-hourly Kestra poller picks it up. Batched API extraction into
Snowflake, dbt models for pipeline metrics, chart generation, and delivery to Slack
and Asana. Parameterized subflows, failure handling, and CI.

`Kestra` `Python` `Salesforce` `Snowflake` `dbt` `SQL` `Slack` `Asana` `REST API`

### 2️⃣ [Multi-Touch Attribution Analytics](https://github.com/Vignesh-Hariharan/multi-touch-attribution)
<img align="right" width="100" src="https://cdn-icons-png.flaticon.com/512/1632/1632670.png"/>

The same 277 synthetic purchases scored under four attribution models (first-touch, last-touch, linear, position-based). Paid media gets anywhere from $0 to $20.6K of $38.5K depending on the rule. Built on synthetic GA4-schema events and programmatic ad impressions; CI checks a DuckDB rebuild against the Snowflake exports.

**[View Dashboard on Tableau Public](https://public.tableau.com/views/Multi-TouchAttributionAnalysis/Multi-TouchAttributionAnalysis?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

**Dashboard:** last-touch vs position-based on synthetic data (seed 42)

`Snowflake` `dbt` `Tableau` `Marketing Analytics` `Python`


### 3️⃣ [Fraud Detection Data Pipeline](https://github.com/Vignesh-Hariharan/fraud-detection-pipeline)
<img align="right" width="100" src="https://cdn-icons-png.flaticon.com/512/2058/2058768.png"/>

dbt + Snowflake Cortex on Sparkov transactions. A review of the first model found features computed over the full dataset, including one derived from the label. V2 rebuilds them from prior transactions only and measures the difference on about 1M rows.

`Snowflake` `dbt` `Python` `SQL` `Machine Learning`


---

## 🛠️ Tech Stack

### Core Skills
```python
primary_stack = {
    "Data_Warehouse": ["Snowflake", "Redshift", "MySQL"],
    "Transformation": ["SQL", "Python", "dbt"],
    "Orchestration": ["Kestra"],
    "Visualization": ["Tableau", "ThoughtSpot"],
    "Languages": ["SQL", "Python"],
    "ML_&_Automation": ["Snowflake Cortex", "scikit-learn", "Python automation"]
}
```

### Technologies I Work With

<div align="center">

![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

---



## 📫 Let's Connect

<div align="center">

[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vigneshhariharan1992@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/h-vignesh/)
[![Tableau](https://img.shields.io/badge/Tableau_Public-E97627?style=for-the-badge&logo=tableau&logoColor=white)](https://public.tableau.com/views/Multi-TouchAttributionAnalysis/Multi-TouchAttributionAnalysis)

</div>

---

