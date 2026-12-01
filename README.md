## Vignesh Hariharan

Data Analytics & Business Intelligence · Toronto

**[vignesh-hariharan.github.io](https://vignesh-hariharan.github.io/)**: experience, case notes and résumé

[![Portfolio](https://img.shields.io/badge/Portfolio-3a4fd0?style=for-the-badge&logo=githubpages&logoColor=white)](https://vignesh-hariharan.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/h-vignesh/)
[![Tableau Public](https://img.shields.io/badge/Tableau_Public-E97627?style=for-the-badge&logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/vignesh.hariharan4351/vizzes)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vigneshhariharan1992@gmail.com)

I build the reporting, data models and automation that commercial and operations teams run on. Eight years across Amazon's retail catalog, StackAdapt's ad measurement and Instacart's grocery launches.

Open to Senior Data Analyst, BI and Analytics Engineering roles in Toronto or elsewhere in Canada.

### Experience

**Instacart**: Business Analyst, Solution Delivery · Feb 2026 to present · Contract through Apex Systems
- Own the SQL checks on catalog and configuration before each enterprise retailer goes live, and set up per-retailer Datadog monitoring after launch
- Delivered 7 enterprise retailer launches and ~20 web, iOS and Android environments across AWS, GCP and Firebase
- Built a rule-based configuration generator that validates inputs and flags stale output, replacing a manual setup step

**StackAdapt**: Data Architecture Analyst · Jun 2022 to Oct 2025 · Previously Programmatic Media Analyst
- Built a self-service tool that let 35+ colleagues pull data from Snowflake, Redshift and MySQL themselves, cutting turnaround from days to hours
- Moved ~80 manual report runs a week onto Kestra and AWS, with reconciliation, freshness and anomaly checks on each
- Delivered campaign measurement and business reviews for 40+ enterprise brands; benchmarking and RFP analysis contributed to 6 client wins
- Built Tableau and ThoughtSpot reporting for attribution, reach and frequency, audience overlap, brand lift and internal time-in-status

**Amazon**: Senior Catalog Analyst · Feb 2016 to Nov 2020 · Previously Catalog Analyst
- Built and owned a rule-based Python classifier that automated 70%+ of manual categorization across 40,000+ products, freeing about 7 FTE a year
- Led root-cause analysis on recurring catalog defects and drove a fix across 271 product-type templates, saving about 4 FTE a year
- Redesigned daily work allocation for a 21.8% throughput lift; trained and mentored 32 associates across two sites

Case notes for each role are on the [portfolio](https://vignesh-hariharan.github.io/#professional-work). Employer data and code are not published.

### Independent projects

Built on public, sample or synthetic data, with the code open.

**[Salesforce Opportunity Analytics Pipeline](https://github.com/Vignesh-Hariharan/salesforce-analytics-pipeline)**
Tag an Asana task and get pipeline, rep and win-rate reports in Slack. Kestra orchestration, batched Salesforce API extraction into Snowflake, dbt models, failure handling and CI. Runs against a Salesforce Developer Edition org with sample data.
`Kestra` `Python` `Snowflake` `dbt` `SQL` `Slack` `Asana`

**[Multi-Touch Attribution Analytics](https://github.com/Vignesh-Hariharan/multi-touch-attribution)** · [Tableau dashboard](https://public.tableau.com/views/Multi-TouchAttributionAnalysis/Multi-TouchAttributionAnalysis)
The same 277 synthetic purchases scored under four attribution rules. Paid media's credit swings from $0 to $20.6K on the rule alone. CI checks a DuckDB rebuild against the Snowflake exports.
`Snowflake` `dbt` `Tableau` `Python`

**[Fraud Detection Data Pipeline](https://github.com/Vignesh-Hariharan/fraud-detection-pipeline)**
dbt and Snowflake Cortex on Sparkov transactions. A review of the first model found features computed over the full dataset, including one derived from the label. V2 rebuilds them from prior transactions only and measures the difference on about 1M rows.
`Snowflake` `dbt` `Python` `SQL`

### Tools

**Work:** SQL, Python, Snowflake, Redshift, MySQL, Tableau, ThoughtSpot, Kestra, AWS, Datadog
**Independent projects:** dbt, DuckDB, Snowflake Cortex ML, scikit-learn, Salesforce API
