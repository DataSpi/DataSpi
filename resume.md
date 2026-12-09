---
layout: page
title: Resume
permalink: /resume/
download_pdf: resume.pdf
toc: true
---

# 👋🏻 Kiem Pham

---

**Data Engineer - VNG Corporation**
---


📧 phamkiem.ns@gmail.com

☎️ 0941840068

🏠 Ho Chi Minh City 

🔗 [dataspi.github.io/DataSpi](https://dataspi.github.io/DataSpi/)

---
<br />

> Data/Analytics Engineer (3+ years) who makes metrics trustworthy enough for executives and AI agents to act on. I take a KPI from a vague spec to a production number: pressure-test the definition against how teams actually work and what the source data can support, model it once (`dbt`, `PostgreSQL`, `BigQuery`), and serve that single definition to dashboards, executive reports and LLM agents (`Claude`, `MCP`, semantic layers). At VNG I owned a 36-KPI engineering-productivity platform end to end — from negotiating scope with the Digital Transformation Office to running it in production — and caught the data traps (unit mismatches, outlier-skewed averages, survivor bias) that would have shipped wrong numbers. My background as an HR/BI analyst before engineering is why business stakeholders trust me to challenge their definitions.

# 💻 Work experience

## VNG Corporation - Data Engineer

*Oct 2025 - Now (1yr 2m)*

**Technical Core:** `Python`, `PostgreSQL`, `dbt`, `Trino`, `AWS Glue`, `Hasura`, `Claude` / `MCP`.

**Engineering Productivity Data Platform (TPMF)** — owned end to end, from spec to production. A KPI platform for three orgs (software delivery, tech support/security, HR), commissioned by the Digital Transformation Office for top management.

- **Scoped by evidence, not by spec:** working sessions with each team showed that 9 of the 45 KPIs had no existing process, no source log (e.g. "% of tickets using AI" with nothing recording AI use) or no agreed definition. I made the case to the sponsors and re-scoped to 36 KPIs that could actually be measured, so the dashboard didn't open with numbers nobody trusted.
- **Turned paper definitions into ones that match how teams work:** e.g. "merges per developer per release" was really counting the few leads who press merge, so I redefined it with the business on commit authorship (Oct value 2.96 → 18.96). I also separated "release" (code merged to `master`) from "production change" (ServiceDesk change ticket) instead of letting one ambiguous word drive two KPIs.
- **Caught statistical traps before they reached management:** a numerator in people over a denominator in FTE (adoption showing 200%, fixed by splitting the capacity model in the schema); a 90-day pipeline re-run wrecking an average (re-scoped the metric and reconciled to the business's own script: 350 pipelines / 34 scans / 361s median, exact match); closed-only denominators that reward teams for sitting on overdue reviews (survivor bias); SLA cut-off rules under which some incidents could never fail. I also flagged benchmarks that the new logic made always-green, so the business could reset them.
- **One definition, every consumer:** 23 incremental, idempotent `Python` loaders (upserts over a rolling window, safe to re-run) across ~10 sources (`GitLab`, `GitHub`, `Jira`, `OpenProject`, `SonarQube`, ServiceDesk/ESB and GRC APIs, Excel pulled from SharePoint via Microsoft Graph) feed a Kimball `dbt` warehouse on `PostgreSQL` (25 staging / 20 intermediate / 22 mart models, atomic grain only). Every KPI formula is defined once as code and compiled to SQL for both `PostgreSQL` and `Trino`, so the monthly executive report (HTML + `PPTX`) and the `Claude` agent skills that answer KPI questions in natural language always return the same number.
- **Made the dashboard AI-native:** instead of a static BI tool, users ask `Claude` for the monthly report and get the same official tiles, then drill down in conversation (by team, project, person, period) and have the agent read and analyse the detail. Agent skills are generated from the same semantic layer and query role-scoped `Trino` catalogs on the data lake, so every answer uses the official definition, states the real data period behind the number, and only touches data the user is allowed to see.
- **Met VNG's production and security standards:** deployed via `Jenkins`, with all secrets read from `Vault` (AppRole login, the pipeline refuses to start if `Vault` is unreachable or a credential file is found in prod). Went live through the company Change Advisory Board, with the data-team package: test summary (SIT, UAT, security/pen test, performance), the risk assessment, the runbook with rollback steps and the go-live readiness check. Marts publish to the company data lake in a single transaction, with source-vs-target reconciliation before commit and rollback on mismatch, and role-based access is scoped per org and per metric.
- **Engineered DataOps and data quality:** every pipeline step is logged and classified as critical (stops the run) or optional (logged, run continues); `Teams` alerts fire on critical failures, repeated optional failures and stale sources, even when the run is killed. `Elementary` adds anomaly detection, test-failure alerts and an HTML test report, alongside overlap locks, run timeouts, a heartbeat monitor, a source-freshness mart, `dbt` schema/singular/unit tests and 300+ `pytest` tests in CI.
- **Let the business verify the numbers themselves:** a UAT portal mocks 9 production-only APIs (same paths, auth and pagination) so testers can edit fake data and re-run the pipeline, plus auto-generated workbooks that let the business recompute each KPI by hand and flag any mismatch with the dashboard.

**Other work at VNG:**

- Data Platform & Migration: Designed and operated an `Odoo-to-ATS` data migration pipeline with reconciliation controls to maintain data integrity and prevent data loss at go-live.
- ETL/ELT Automation: Developed `Python` + `Boto3` automation for `AWS Glue` jobs, reducing manual operations and improving pipeline stability and run-time consistency.
- Managed `PostgreSQL`/`Hasura` workloads, including automated monthly partitioning, custom SQL functions, and scheduled maintenance (`pg_cron`) to keep query latency stable as data volume grew.
- Data Modeling & Consumption: Integrated `Malloy` semantic modeling into the `IPay` environment to improve self-service analytics and natural language querying accuracy.
- Monitoring & Documentation: Established technical documentation standards and implemented monitoring/alerting flows with operations teams to improve reliability and incident response.

## LEGO Manufacturing Vietnam - Data Analyst

 *Nov 2024 - Oct 2025 (1yr)*

- Reverse-engineered `UKG` timesheet data to resolve a high-stakes overtime calculation conflict (legal 300h/year cap vs. LEGO's actual pay policy vs. shift-based break rules); presented the logic to C&B leadership and cross-functional DA teams (Packing, Moulding), and it was adopted as the standard OT calculation used factory-wide — ahead of a global system fix that remained pending over a year later.
- Mentored a non-technical successor to full ownership of the PPC HR `Power BI` reporting system through a 3-week hands-on training program and detailed documentation; the system ran uninterrupted for 6+ months post-handover, and I remained the trusted technical advisor for two successive report owners after leaving LEGO.
- Designed and delivered 3 targeted reporting solutions for the PPC department, covering: headcount & workforce planning, turnover, D&I, L&D, overtime, absenteeism, retention policy analysis to support strategic decision-making.
- Produced monthly executive summaries from `Power BI` dashboards for senior leadership.
- Partnered with BI Manufacturing on Factory Huddle and Visual Factory reports used in daily operations and leadership meetings.
- Delivered an end-to-end data flow for LEGO Vietnam's 3-month Active Summer program using `Google Forms API` + `Python` + `Power BI`.
- Supported development of a `Power App` solution for gym consent and reservations, enhancing process efficiency and user experience.


## ITL Corporation 

### Data Analyst

*Aug 2023 - Nov 2024 (1yr 3m)*

- Conducted comprehensive analyses and generated detailed reports using data from the HRMS database.
- Developed a comprehensive data pipeline spanning database, data warehouse, and reporting phases using `MSSQL` and `PostgreSQL`.
- Streamlined data using `SQL` and `Python`.
- Visualized and created reports using `Power BI`.
- Collected and analyzed job listings from job-listing sites using `BeautifulSoup`, `Selenium`, and `Pandas` to generate comprehensive reports on the recruiting market.
- Led comprehensive internal surveys to assess key HR metrics, including stress levels, employee satisfaction, and employee engagement.
- Collaborated with IT to develop an internal AI assistant leveraging the `OpenAI API` and `Langchain`.

### Human Resources Management Trainee

*Feb 2022 - Aug 2023 (1yr 7m)*

- Calculated monthly salary add-ons for the container fleet to ensure accurate and timely compensation adjustments.
- Provide support by answering questions related to company policies.
- Processed employee paperwork related to union matters and resignations.
- Planned employee costs for 2024.

---

<a id="projects-section"></a>

# 🏗️ Highlighted Projects

> More details on my project, visit [Projects](https://dataspi.github.io/DataSpi/projects/)

### 1. Real Estate Analytics Platform

*Sep 2025 – Present*

Built and now operate an end-to-end analytics engineering pipeline for Vietnam's real estate market (540K+ scraped for-sale & rental listing records across HCMC & Hanoi), following a medallion architecture on `BigQuery`: async scrapers land raw listings with idempotent same-day reloads, incremental `dbt` models (merge on listing ID) deduplicate and clean into a silver layer, `dbt` snapshots (SCD2) track each listing's price changes over time, and `dbt` mart models build a gold layer surfaced through a `Malloy` semantic layer for self-service metrics. Data quality is enforced with `dbt` schema tests plus custom singular tests (e.g. negative price/area, price-per-m² outliers). The pipeline runs on a scheduled, fail-fast orchestrator with logging, and results are published via an interactive `Looker Studio` dashboard and detailed analysis reports.

**Tech stack:** `Python`, `BigQuery`, `dbt`, `Malloy`, `curl_cffi`, `BeautifulSoup`, `Google Looker Studio`
[GitHub](https://github.com/DataSpi/scrape-batdongsan-data), [Publication](https://spyno.substack.com/p/i-xem-chung-cu-cung-tho-so-p2)

### 2. CI/CD-Orchestrated Logistics Reporting Pipeline

*Nov 2025 – Present*

Built an event-driven ELT pipeline on `GitHub Actions` for two freight-forwarding clients (retail & food logistics), replacing manual daily reporting. Scheduled workflows scrape order/booking data into `BigQuery` bronze tables, then automatically trigger a chained workflow (`workflow_run`) that runs `dbt build` for silver/mart models, followed by a report workflow that pushes milestone and TEU reports to stakeholders — a full scrape-to-report pipeline with zero manual intervention. Engineered a reusable composite action for secrets/env provisioning across pipelines, plus failure-artifact capture (`upload-artifact`) and manual `workflow_dispatch` triggers for on-demand reruns and debugging.

**Tech stack:** `Python`, `GitHub Actions` (CI/CD, cron & event-driven orchestration), `dbt`, `BigQuery`, `Google Sheets API`
[GitHub](https://github.com/DataSpi/silky_project)

### 3. Building an Internal AI Assistant *(Sep 2023 - Present)*

Internal assistant for policy and knowledge lookup, letting employees retrieve company information in natural language. `OpenAI API`, `Langchain`, `Pinecone` - [GitHub](https://github.com/DataSpi/itl-inno-award-2023)

### 4. Labor Market Analysis from Job Listing Sites *(Aug 2023 - Present)*

Automated job posting collection and analysis to track hiring trends in Vietnam's data job market. `Python`, `Selenium`, `BeautifulSoup` - [GitHub](https://github.com/DataSpi/scraping-jobs),  [Publication](https://spyno.substack.com/p/thi-truong-tuyen-dung-cac-jobs-ve)

---

# 🛠 Skills

## 🔭 Technical Skills

### Analytics Engineering

* Dimensional Modeling (Star Schema), Medallion Architecture (Bronze/Silver/Gold), Data Warehouse & Data Marts
* ETL/ELT Pipelines, `dbt` (models, schema, singular & unit tests), Semantic Modeling (`Malloy`, `MetricFlow`, code-defined metric layers compiled to `PostgreSQL`/`Trino` SQL)
* Metric definition & governance: KPI scoping with business owners, source reconciliation, role-based data access, data freshness monitoring

### AI & LLM Integration

* Serving governed metrics to LLM agents: `Claude` agent skills and `MCP` server over a code-defined semantic layer (one KPI definition shared by reports and agents), `OpenAI API`, `Langchain`, `Pinecone`

### Data & Programming

* Advanced `SQL` (`PostgreSQL`, `BigQuery`, `MSSQL`)
* `Python` (`pandas`, `BeautifulSoup`, `Selenium`, `matplotlib`, `plotly`)
* API Integration: REST APIs, `OAuth2`, `Google Sheets API`, `Google Forms API`

### Data Platform & CI/CD

* `GCP` (`BigQuery`), `AWS Glue`, `PostgreSQL`, `Trino`, `dbt`, `Airflow`, `pg_cron`, `Git`, `Hasura`, `Vault`, `Jenkins`, `Elementary`
* `GitHub Actions` (scheduled & event-driven workflow orchestration, dbt-in-CI, secrets management, reusable composite actions)

### Business Analytics

* `Power BI`, `DAX`, `Looker Studio`, `Lightdash`, KPI Development, Executive Reporting, Self-service Analytics

### Collaboration

* Cross-functional stakeholder collaboration, technical documentation, mentoring & knowledge transfer, AI-assisted development (`Cursor`, `VS Code`)
* Public writing on data careers & self-taught learning — [Threads](https://www.threads.com/@spyno_kiem/post/C8CqeQmS3kM) post reached 4K+ views, 347 likes, 54 reposts; longer-form companion piece on [Substack](https://spyno.substack.com/p/kinh-nghiem-tu-hoc-python-cho-phan)


---

## 💭 Soft Skills

### Languages

- Vietnamese: Native or bilingual proficiency
- English: Full professional proficiency (IELTS 7.0)

---

## 🎓 Education

### Bachelor Degree

- Human Resources Management - University of Economics HCMC - *(Sep 2018 - Dec 2021)* - Graduated with Distinction

---
