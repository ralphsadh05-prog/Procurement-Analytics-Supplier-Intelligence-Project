# End-to-End-Procurement-Analytics-Supplier-Intelligence-Solution


## Procurement Analytics & Supplier Intelligence Dashboard
A comprehensive Business Intelligence solution for executive reporting, procurement analytics, supplier intelligence, governance monitoring, and data-driven procurement decision-making.


## Executive Summary

Modern procurement functions generate significant volumes of purchasing, supplier, contract, and operational data every day. However, without a centralized Business Intelligence solution, transforming this information into actionable insights for procurement strategy, supplier management, and governance remains a major challenge.

This project presents an end-to-end Business Intelligence solution designed to help procurement leaders monitor organizational spend, evaluate supplier performance, strengthen procurement governance, and proactively manage contractual obligations through a single interactive reporting environment.

Developed using SQL and Power BI, the solution combines dimensional data modelling, Power Query transformations, advanced DAX-driven business logic, and interactive analytical capabilities such as dynamic field parameters, drill-through analysis, governance monitoring, procurement benchmarking, and executive decision-support tools. By consolidating these capabilities into a single reporting environment, the dashboard enables stakeholders to move beyond static procurement reporting and make faster, data-driven business decisions with confidence.

---

## Business Objectives

The dashboard was designed to address key business questions across executive reporting, procurement performance, supplier intelligence, contract governance, and operational monitoring.

- Monitor overall procurement performance through executive KPIs and governance metrics.
- Analyze organizational spending patterns across departments, suppliers, categories, procurement methods, and countries.
- Evaluate supplier commercial performance, operational reliability, and strategic contribution.
- Improve procurement governance by monitoring contract coverage, maverick spend, and procurement policy compliance.
- Support proactive contract management through renewal analysis and supplier-level operational monitoring.
- Identify operational risks related to delivery performance, procurement lead times, payment status, and purchase order execution.
- Enable interactive, data-driven decision-making through dynamic analysis, drill-through reporting, benchmarking, and contextual business insights.

---

## Business Solution

The Business Intelligence solution is structured into four analytical modules, each designed to support executive reporting, procurement performance analysis, supplier intelligence, governance monitoring, and supplier-level operational investigation. Together, these modules provide procurement stakeholders with a comprehensive understanding of organizational purchasing activities while enabling deeper exploration into procurement performance, supplier relationships, and contractual governance.

### Executive Overview

Provides a consolidated view of procurement performance by combining financial, operational, supplier, and governance metrics into a single executive dashboard. It enables leadership teams to monitor procurement health, evaluate spending behaviour, assess operational efficiency, and identify strategic priorities at a glance.

- Executive KPI monitoring supported by interactive business filters.
- Dynamic spend exploration across suppliers, departments, categories, countries, and procurement methods.
- Operational risk assessment through delivery delay analysis.
- Supplier commercial performance evaluation using spend and discount analysis.
- Governance monitoring through Contract Coverage and Maverick Spend indicators with executive recommendations.


### Spend Analytics

Provides detailed visibility into procurement spending patterns, procurement methods, compliance performance, and procurement cost drivers to support strategic sourcing and governance initiatives.

- Strategic Spend Concentration using Pareto Analysis.
- Dynamic spend concentration benchmarking through What-if Parameters.
- Procurement spend driver analysis using Waterfall Analysis.
- Procurement method effectiveness across spend, savings, governance, and purchasing efficiency.
- Department and approver compliance investigation to identify governance risks.


### Supplier Intelligence

Provides a comprehensive assessment of supplier commercial performance, operational reliability, and strategic contribution to support supplier evaluation and sourcing decisions.

- Commercial portfolio analysis of the highest-value suppliers.
- Supplier reliability assessment using delivery performance and lead time analysis.
- Multi-dimensional supplier benchmarking across operational and commercial KPIs.
- Category spend distribution and supplier dominance analysis.
- Interactive drill-through to Supplier 360 for detailed supplier investigation.


### Supplier 360

Provides a detailed operational profile of individual suppliers through an interactive drill-through experience, enabling procurement teams to investigate supplier-specific performance, contractual commitments, and operational activities.

- Supplier operational KPI summary.
- Payment status and purchase order status analysis.
- Procurement spend trend analysis.
- Category-wise procurement spend distribution.
- Contract renewal monitoring using remaining contract duration.
- Detailed contract register supporting supplier-level operational review.

---

## Analytical Capabilities

The dashboard combines multiple analytical techniques and interactive Business Intelligence capabilities to support strategic procurement management, supplier evaluation, operational monitoring, and governance decision-making.

- **Executive Procurement Monitoring** through consolidated financial, operational, supplier, and governance KPIs.
- **Dynamic Spend Exploration** using Field Parameters, enabling procurement analysis across suppliers, departments, product categories, countries, and contract types.
- **Strategic Spend Concentration Analysis** using Pareto Analysis to identify high-impact procurement categories.
- **Interactive Spend Benchmarking** through What-if Parameters, allowing business users to evaluate procurement concentration under different benchmark scenarios.
- **Procurement Driver Analysis** using Waterfall Analysis to understand period-over-period procurement spend movements.
- **Supplier Commercial Intelligence** through spend, discount, savings, and commercial performance evaluation.
- **Supplier Operational Intelligence** using delivery reliability, lead time performance, and supplier benchmarking.
- **Contract Governance Monitoring** through Contract Coverage, Maverick Spend, contract renewal analysis, and compliance investigation.
- **Supplier Drill-through Analysis** providing a dedicated Supplier 360 operational view with detailed contract-level insights.
- **Interactive Decision Support** through synchronized slicers, drill-through navigation, bookmarks, dynamic business insights, report navigation buttons, and contextual executive recommendations.

---

## Technical Implementation

The Business Intelligence solution was developed using a structured analytical workflow encompassing data preparation, dimensional data modelling, business logic implementation, interactive dashboard development, and project documentation. Each technology contributed to a specific stage of the solution development process.

| Technology | Purpose |
|------------|---------|
| **Microsoft Excel** | Raw procurement dataset used as the primary data source. |
| **PostgreSQL** | Data exploration, validation, and transformation of the raw procurement table into a dimensional model by creating fact and dimension tables with surrogate keys. |
| **Power BI** | Interactive dashboard development, report navigation, drill-through experiences, bookmarks, and business reporting. |
| **Power Query** | Data preparation, cleaning, transformation, and loading of structured procurement data. |
| **DAX (Data Analysis Expressions)** | Development of business logic, KPIs, calculated measures, dynamic insights, governance metrics, and interactive analytical capabilities. |
| **Star Schema Data Model** | Implemented a dimensional model by connecting the fact table with conformed dimension tables to optimize analytical performance and simplify business reporting. |
| **GitHub** | Project documentation, portfolio presentation, and version control. |
