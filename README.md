### Hi, I'm Luke 👋

Application & Data Analyst in Manchester. At work I build scheduled PySpark pipelines in Microsoft Fabric, T-SQL data validation and C# plug-ins for Dynamics 365. Building towards data engineering.

**Projects**
- **[quote-to-cash-lakehouse](https://github.com/L-Stanforth/quote-to-cash-lakehouse)**: medallion lakehouse over synthetic CRM and CPQ data. dbt on DuckDB, SCD Type 2 star schema, Dagster orchestration, 241 dbt tests, GitHub Actions CI and a Streamlit dashboard, with the Azure design written up as ADRs.
- **[ufc-peak-age](https://github.com/L-Stanforth/ufc-peak-age)**: at what age do UFC fighters peak? PostgreSQL and dbt medallion pipeline with data tests, and a Bradley–Terry age-curve model with fighter-level bootstrap intervals.
- **[video-game-sales-analysis](https://github.com/L-Stanforth/video-game-sales-analysis)**: bronze/silver/gold pipeline in DuckDB with a star schema and data-quality gates, published to SQL Server with foreign keys and T-SQL views that CI checks against a real server.
- **[stroke-data-analysis](https://github.com/L-Stanforth/stroke-data-analysis)**: leakage-safe scikit-learn models on imbalanced healthcare data, with realistic predicted risks, a decision threshold chosen for 80% recall, bootstrap intervals and MLflow tracking.

**How I use AI**

I build most of these projects with Claude Code as a pair programmer. I set the requirements and make the design calls; for the lakehouse they're written up as ADRs in `docs/decisions/`. The agent has to explain its choices, I review each change before it's committed, and tests and CI check the result.
I've also built my own Claude Code setup: global instructions for my standards (uv, pytest, T-SQL style, Conventional Commits), guardrails such as never committing or pushing without my say-so, and a model matched to each type of task. I also utilise industry leaders skills published to GitHub to improve output. I use ChatGPT and Grok for research and second opinions.

**Work with:** Python · SQL (T-SQL) · PySpark · Microsoft Fabric · dbt · DuckDB · Dagster · Power BI · C# · Dynamics 365 / Dataverse · Azure DevOps · GitHub Actions
**Working towards:** PL-300 · DP-700

[LinkedIn](https://www.linkedin.com/in/luke-stanforth-a934a020a/)
