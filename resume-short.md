---
layout: page
title: Resume (short)
permalink: /resume-short/
sitemap: false
---

# Kiem Pham

**Data / Analytics Engineer** · Ho Chi Minh City · phamkiem.ns@gmail.com · 0941 840 068 · [dataspi.github.io/DataSpi](https://dataspi.github.io/DataSpi/)

*Full version with project details:* [dataspi.github.io/DataSpi/resume](https://dataspi.github.io/DataSpi/resume/)

Data/Analytics Engineer (3+ years) who makes metrics trustworthy enough for executives and AI agents to act on. I take a KPI from a vague spec to a production number: pressure-test the definition against how teams actually work and what the source data can support, model it once (`dbt`, `PostgreSQL`, `BigQuery`), and serve that single definition to dashboards, executive reports and LLM agents (`Claude`, `MCP`). Former HR/BI analyst, which is why business stakeholders trust me to challenge their definitions.

## Experience

### VNG Corporation — Data Engineer · *Sep 2025 – Present*

**Engineering Productivity Data Platform (TPMF):** owned end to end, from spec to production. A 36-KPI platform for three orgs (software delivery, tech support/security, HR), commissioned by the Digital Transformation Office for top management.

- **Scoped by evidence, not by spec:** working sessions with each team showed that 9 of the 45 requested KPIs had no existing process, no source log or no agreed definition. I made the case to the DTO and re-scoped to 36 KPIs that could actually be measured.
- **Aligned definitions with actual team operations:** rewrote KPIs whose paper definition didn't match real workflows, and caught data traps (unit mismatches, outlier-skewed averages, survivor bias) before they reached management.
- **One definition, every consumer:** incremental, idempotent `Python` ingestion (upserts over a rolling window) from ~10 API and file sources into a Kimball `dbt` warehouse on `PostgreSQL`. Each KPI is defined once as code and compiled to `PostgreSQL`/`Trino` SQL, so the executive report and the AI agents always return the same number.
- **Made the dashboard AI-native:** users ask `Claude` for the monthly report and get the official tiles, then drill down in conversation (by team, project, person) and let the agent read and analyse the numbers. Agents read only through the governed semantic layer, so every answer uses the official definition, the correct data period and only the data the user's role allows.
- **Met VNG's production and security standards:** CI/CD via `Jenkins`, secrets in `Vault`, Change Advisory Board approval (security/pen test, risk assessment, rollback runbook), and role-based access per org and per metric.
- **Engineered DataOps and data quality:** run logs, `Teams` failure alerts, `Elementary` anomaly detection and test reports, freshness checks, and `dbt`/`pytest` tests in CI.

**Other:** `Odoo`-to-ATS migration pipeline with reconciliation controls; `Python`/`Boto3` automation for `AWS Glue` jobs; `PostgreSQL`/`Hasura` partitioning and `pg_cron` maintenance; `Malloy` semantic layer for natural-language querying in IPay.

### LEGO Manufacturing Vietnam — Data Analyst · *Sep 2024 – Aug 2025*

- Reverse-engineered `UKG` timesheet data to resolve a high-stakes overtime calculation conflict (legal 300h/year cap vs. pay policy vs. shift break rules). The logic was adopted factory-wide as the standard OT calculation, ahead of a global system fix still pending a year later.
- Mentored a non-technical successor to full ownership of the PPC HR `Power BI` reporting system. It ran uninterrupted for 6+ months after handover.
- Delivered workforce reporting (headcount, turnover, D&I, L&D, overtime, absenteeism) and monthly executive summaries for senior leadership.

### ITL Corporation — Data Analyst · *Aug 2023 – Sep 2024* · HR Management Trainee · *Feb 2022 – Aug 2023*

- Built the HR data pipeline from `MSSQL`/`PostgreSQL` database to warehouse to `Power BI`. Ran recruiting-market analysis from scraped job listings and co-built an internal AI assistant (`OpenAI API`, `Langchain`).

## Selected Projects

- **Real Estate Analytics Platform** *(Sep 2025 – Present)*: medallion pipeline on `BigQuery` for 540K+ scraped HCMC & Hanoi listing records: incremental `dbt` models with idempotent re-runs and SCD2 price history and custom data-quality tests, `Malloy` semantic layer, `Looker Studio` dashboard. [GitHub](https://github.com/DataSpi/scrape-batdongsan-data)
- **CI/CD-Orchestrated Logistics Reporting** *(Nov 2025 – Present)*: event-driven `GitHub Actions` ELT for two freight-forwarding clients: scrape to `BigQuery`, chained `dbt build`, automated stakeholder reports, with zero manual steps. [GitHub](https://github.com/DataSpi/silky_project)

## Skills

- **Analytics engineering:** dimensional modeling, medallion architecture, `dbt` (incl. unit tests), semantic layers (`Malloy`, `MetricFlow`, code-defined metrics), metric definition & governance
- **Data & platform:** advanced `SQL` (`PostgreSQL`, `BigQuery`, `Trino`, `MSSQL`), `Python`, REST/`OAuth2` APIs, `AWS Glue`, `Jenkins`, `GitHub Actions`, `Airflow`, `Vault`, `Elementary`, `Hasura`
- **AI & BI:** `Claude` agent skills, `MCP`, `OpenAI API`, `Langchain`; `Power BI`, `Looker Studio`, executive reporting
- **Languages:** Vietnamese (native), English (IELTS 7.0)

## Education

B.A. Human Resources Management, University of Economics HCMC (2018 – 2021), Graduated with Distinction
