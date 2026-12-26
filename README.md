<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Financial Reporting and Consolidation Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Financial-Reporting-Consolidation/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Financial-Reporting-Consolidation?style=flat-square&logo=github" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📊 Awesome Financial Reporting & Consolidation

## 🌐 Top Financial Reporting, Multi-Entity Consolidation & FP&A Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Multi-Entity Group Consolidation, Intercompany Eliminations & Currency Translation (FX), Automated P&L / Balance Sheet / Cash-Flow Board Packs, Month-End Close & Reconciliation, Semantic Metric Layers & Statutory XBRL/PDF Filings*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Financial Reporting & Consolidation**. These consolidation engines, FP&A reporting suites, semantic metric layers, and ELT transformation pipelines unify multi-subsidiary General Ledgers—automating multi-currency FX translation (ASC 830 / IAS 21), intercompany eliminations, minority interest calculations, month-end close checklists, and audit-ready GAAP/IFRS board packs.



**Examples** include Sage Financial Reporting (Sage Intacct & Sage X3), Fathom, Spotlight Reporting, Datarails, Cube Cloud, Vena Solutions, BlackLine, Workiva, Jirav, and Syft Analytics (Xero) (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, multi-company double-entry ERP & consolidation ledgers (ERPNext, Odoo Community, iDempiere, LedgerSMB, hledger/Beancount), multi-ERP ELT & SQL consolidation pipelines (Airbyte, dlt, dbt Core, DuckDB, Great Expectations), spreadsheet-database & Excel consolidation workbenches (Grist, xlwings, Univer), and BI-as-Code / XBRL disclosure engines (Evidence, Arelle, Cube, Apache Superset, Metabase, Gotenberg) — ideal for group controllers, CFOs, chartered accountants, FP&A leads, and financial data engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📈 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)



## 📈 Sector Overview & Market Dynamics

The global financial consolidation software market is valued at approximately **$3.5 billion to $4.8 billion** (growing at ~9%–11.4% CAGR). The sector is **moderately concentrated at the enterprise top tier** (where major ERP/EPM suites and leaders like Oracle, SAP, Workiva, and BlackLine hold ~40%+ share) and **fragmented across the mid-market and SMB segments**, with numerous specialized FP&A and reporting platforms competing for multi-entity finance teams.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Sage Financial Reporting (Sage Intacct & Sage X3)](https://sage.com)** | Cloud multi-dimensional financial reporting and continuous global consolidation suite automating multi-currency translations, intercompany eliminations, and GAAP/IFRS board books. | ~$10,920–$12,000/yr (base Core Financial Management, 1 user) | No self-serve free tier or open free trial; guided demo & time-limited sales sandbox on request | ~$13B–$15B market cap (~$3.7B annual revenue, LSE: SGE) |
| **[Workiva](https://workiva.com)** | Connected statutory reporting, SEC/ESEF XBRL filing, and ESG disclosure platform linking consolidated ERP numbers directly into board packs, 10-K/10-Q filings, and audit trails. | ~$30,000–$35,000/yr (smaller implementations, quote-based) | No free tier or free trial; live demo & evaluation via sales only | ~$3.4B market cap (~$1B LTM revenue, NYSE: WK) |
| **[BlackLine](https://blackline.com)** | Market-leading financial close and account reconciliation SaaS automating intercompany transaction matching, balance sheet substantiation, journal entry controls, and audit binder preparation. | ~$17,500–$35,000/yr (entry-level / limited modules) | No free tier or self-serve free trial; custom sales demo & proof-of-concept | ~$1.4B–$1.5B market cap (~$750M TTM revenue, NASDAQ: BL) |
| **[Vena Solutions](https://venasolutions.com)** | Complete financial reporting, consolidation, and FP&A platform combining a native Microsoft Excel interface with a centralized OLAP database, intercompany eliminations, and close workflows. | ~$450/user/mo (~$75,000/yr+ Year 1 total incl. implementation) | No free tier or free trial; customized sales demo & POC walkthrough | >$100M ARR (~$115M–$150M+ est. revenue; $300M Series C) |
| **[Datarails](https://datarails.com)** | Excel-native FP&A and financial consolidation solution automating multi-entity ERP/CRM data rollups, version control, variance analysis, and interactive web dashboards while preserving native Excel models. | ~$6,000–$24,000/yr (entry-level FP&A Professional) | No self-serve free trial or free tier; scheduled sales demo & custom POC | ~$550M valuation (~$92M est. ARR) |
| **[Jirav](https://jirav.com)** | All-in-one FP&A and financial reporting software uniting driver-based financial modeling, workforce planning, three-statement reporting, and executive KPI dashboards. | $10,000–$20,000/yr (direct SMB); $50/mo (accounting firms) | No free tier or free trial; personalized demo via sales | ~$128M valuation (~$4M–$10M+ est. ARR) |
| **[Cube Cloud](https://cube.dev)** | Universal semantic layer and FP&A reporting hub featuring native Excel and Google Sheets add-ins (`Cube for Excel`) that sync governed warehouse metrics and dimensional rollups bi-directionally. | $40/dev/mo + $0.10/CCU ($99/mo min, Starter) | Free forever tier: max 2 single-instance deployments, 1 API instance, 2 Cube Store workers, 1,000 queries/day | ~$48M–$50M+ total funding (private) |
| **[Fathom](https://fathomhq.com)** | Financial analysis, management reporting, cash-flow forecasting, and multi-entity consolidation platform integrating natively with Xero, QuickBooks, MYOB, and Excel spreadsheets. | $50–$59/mo (1st company file, Pro); $67/mo (Portfolio) | 14-day free trial (full feature access before paid subscription) | ~$13M est. annual revenue (private) |
| **[Spotlight Reporting](https://spotlightreporting.com)** | Cloud financial reporting, multi-entity consolidation, and three-way forecasting suite built for CFOs and accounting firms using Xero, QuickBooks, Sage, and custom executive board packs. | $75/mo (Business, 1 org); $349/mo (Advisor Starter, up to 10 orgs) | 14-day free trial (no credit card required) | ~$10.7M est. ARR (private) |
| **[Syft Analytics (by Xero)](https://syftanalytics.com)** | Interactive financial reporting, multi-currency consolidation, and benchmarking platform transforming Xero, QuickBooks, and Sage ledger data into visual management reports. | $23/mo per entity (Standard); $47/mo (Plus); $95/mo (Advanced) | 14-day free trial (no credit card required) + limited Free Basic plan | ~$6M–$15M+ est. ARR (acquired by Xero) |



## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Apache Superset (`apache/superset`)](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Enterprise open-source Business Intelligence platform layered over consolidation warehouses to visualize group P&L, entity-by-entity variance, cash-flow waterfalls, and working-capital KPIs.

- **[Odoo Community Edition (`odoo/odoo`)](https://github.com/odoo/odoo)** [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  Modular open-source business suite uniting multi-company double-entry accounting, automated intercompany transaction rules, multi-currency revaluation, and live spreadsheet financial reports.

- **[Metabase (`metabase/metabase`)](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  Fast, self-hosted open-source BI and SQL/no-code dashboarding tool for sharing live consolidated financial metrics, budget-vs-actuals, and executive board packs.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Blazing-fast open-source in-process analytical SQL database capable of joining millions of subsidiary journal rows, Parquet extracts, and `.xlsx` trial balances in milliseconds.

- **[ERPNext (`frappe/erpnext`)](https://github.com/frappe/erpnext)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  Flagship 100% open-source enterprise ERP supporting hierarchical parent-subsidiary company trees, multi-currency General Ledgers, intercompany invoicing/eliminations, period-closing vouchers, and Consolidated Trial Balance / P&L / Balance Sheet reports.

- **[Univer (`dream-num/univer`)](https://github.com/dream-num/univer)** [![GitHub_Stars](https://img.shields.io/github/stars/dream-num/univer?style=social&color=white)](https://github.com/dream-num/univer/stargazers)  
  Open-source isomorphic spreadsheet, document, and slide engine enabling web-based Excel-compatible financial modeling and multi-entity consolidation workbooks.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub_Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Leading open-source ELT data integration platform extracting General Ledger trial balances and sub-ledgers from heterogeneous subsidiary ERPs (NetSuite, SAP, Xero, QuickBooks, Sage, Postgres) into one warehouse.

- **[Cube (`cube-js/cube`)](https://github.com/cube-js/cube)** [![GitHub_Stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Leading open-source universal semantic layer providing centralized group financial KPI definitions, pre-aggregations, entity-level row security, and SQL/REST/GraphQL APIs for BI and Excel clients.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Industry-standard open-source SQL transformation framework widely used by modern finance engineering teams to codify multi-ERP Chart of Accounts mappings, FX translation tables, minority-interest calculations, and intercompany eliminations in Git.

- **[Gotenberg (`gotenberg/gotenberg`)](https://github.com/gotenberg/gotenberg)** [![GitHub_Stars](https://img.shields.io/github/stars/gotenberg/gotenberg?style=social&color=white)](https://github.com/gotenberg/gotenberg/stargazers)  
  High-reliability open-source Docker-powered API for converting consolidated HTML/Markdown/Office financial statements into pixel-perfect archival PDF board binders.

- **[Grist (`gristlabs/grist-core`)](https://github.com/gristlabs/grist-core)** [![GitHub_Stars](https://img.shields.io/github/stars/gristlabs/grist-core?style=social&color=white)](https://github.com/gristlabs/grist-core/stargazers)  
  Modern open-source relational spreadsheet-database hybrid combining Excel-compatible and Python formulas, cell-level revision history, granular RBAC permissions, and dynamic consolidation rollups.

- **[Great Expectations (`great-expectations/great_expectations`)](https://github.com/great-expectations/great_expectations)** [![GitHub_Stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Industry-standard open-source data quality framework automating pre-close reconciliation assertions (`Assets == Liabilities + Equity`, zero unmapped accounts, balanced intercompany eliminations).

- **[Evidence (`evidence-dev/evidence`)](https://github.com/evidence-dev/evidence)** [![GitHub_Stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers)  
  Innovative open-source Business Intelligence-as-Code framework building interactive, audit-ready consolidated financial management packs and board reports using Markdown and SQL over DuckDB/PostgreSQL.

- **[Beancount (`beancount/beancount`)](https://github.com/beancount/beancount)** [![GitHub_Stars](https://img.shields.io/github/stars/beancount/beancount?style=social&color=white)](https://github.com/beancount/beancount/stargazers)  
  Double-entry plain-text accounting system with multi-currency support, strict balance assertions, and Python scripting for reproducible financial reporting.

- **[dlt (`dlt-hub/dlt`)](https://github.com/dlt-hub/dlt)** [![GitHub_Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Lightweight open-source Python data load tool for building custom, schema-aware ELT pipelines from accounting APIs and ERP exports into consolidation warehouses.

- **[hledger (`simonmichael/hledger`)](https://github.com/simonmichael/hledger)** [![GitHub_Stars](https://img.shields.io/github/stars/simonmichael/hledger?style=social&color=white)](https://github.com/simonmichael/hledger/stargazers)  
  Fast, reliable plain-text double-entry accounting tool for generating multi-currency balance sheets, income statements, and cash-flow reports.

- **[xlwings (`xlwings/xlwings`)](https://github.com/xlwings/xlwings)** [![GitHub_Stars](https://img.shields.io/github/stars/xlwings/xlwings?style=social&color=white)](https://github.com/xlwings/xlwings/stargazers)  
  Open-source Python-Excel automation library allowing finance teams to run Pandas/DuckDB consolidation scripts and FX translations directly from Excel workbooks.

- **[Arelle (`Arelle/Arelle`)](https://github.com/Arelle/Arelle)** [![GitHub_Stars](https://img.shields.io/github/stars/Arelle/Arelle?style=social&color=white)](https://github.com/Arelle/Arelle/stargazers)  
  Open-source XBRL & iXBRL validation and rendering engine used for statutory SEC, ESEF, and IFRS digital financial filings.

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update SaaS platforms or open-source projects. Please keep descriptions factual, include official links, and follow the [Awesome List guidelines](https://github.com/ishandutta2007/Awesome-Awesome-Awesome).

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Financial-Reporting-Consolidation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Financial-Reporting-Consolidation&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Financial Reporting & Consolidation**! If you find this curated list helpful for your finance stack, month-end close, or engineering workflows:

- ⭐ **Star** this repository to bookmark it and help others discover it
- 🍴 **Fork** and contribute your favorite consolidation tools
- 📢 **Share** it with fellow CFOs, controllers, FP&A leads, and financial data engineers
- ☕ **Buy me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

## ⚠️ Disclaimer

Pricing, free tier/trial limits, and company size figures are based on publicly available information and third-party estimates as of December 2026 and are subject to change. Always verify directly with the vendor.



- **[ERPNext (`frappe/erpnext` - Multi-Company Tree & Consolidated Financial Statements)](https://github.com)**  

  Flagship 100% open-source enterprise ERP supporting hierarchical parent-subsidiary company trees, multi-currency General Ledgers, intercompany invoicing/eliminations, period-closing vouchers, and Consolidated Trial Balance / P&L / Balance Sheet reports.



- **[Odoo Community Edition (`odoo/odoo` - Multi-Company Accounting & Spreadsheet Reports)](https://github.com)**  

  Modular open-source business suite uniting multi-company double-entry accounting, automated intercompany transaction rules, multi-currency revaluation, and live spreadsheet financial reports.



- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com)**  

  Industry-standard open-source SQL transformation framework widely used by modern finance engineering teams to codify multi-ERP Chart of Accounts mappings, FX translation tables, minority-interest calculations, and intercompany eliminations in Git.



- **[Airbyte (`airbytehq/airbyte`) & dlt (`dlt-hub/dlt`)](https://github.com)**  

  Leading open-source ELT data ingestion engines automatically extracting General Ledger trial balances and sub-ledgers from heterogeneous subsidiary ERPs (NetSuite, SAP, Xero, QuickBooks, Sage, Postgres) into one warehouse.



- **[Evidence (`evidence-dev/evidence`)](https://github.com)**  

  Innovative open-source Business Intelligence-as-Code framework building interactive, audit-ready consolidated financial management packs and board reports using Markdown and SQL over DuckDB/PostgreSQL.



- **[Cube (`cube-js/cube`)](https://github.com)**  

  Leading open-source universal semantic layer providing centralized group financial KPI definitions, pre-aggregations, entity-level row security, and SQL/REST/GraphQL APIs for BI and Excel clients.



- **[Grist (`gristlabs/grist-core`)](https://github.com)**  

  Modern open-source relational spreadsheet-database hybrid combining Excel-compatible and Python formulas, cell-level revision history, granular RBAC permissions, and dynamic consolidation rollups.



- **[xlwings (`xlwings/xlwings`) & OpenPyXL (`openpyxl`)](https://github.com)**  

  Essential open-source Python libraries bridging Microsoft Excel workbooks with live consolidated SQL warehouses and generating formatted multi-tab statutory financial packs with dynamic formulas.



- **[Arelle (`Arelle/Arelle`)](https://github.com)**  

  Premier open-source XBRL and iXBRL validation, taxonomy, and reporting engine written in Python (Workiva filing core) used by regulators and enterprises to validate SEC, ESEF, and statutory filings.



- **[iDempiere (`idempiere/idempiere`) & Apache OFBiz (`apache/ofbiz-framework`)](https://github.com)**  

  Enterprise-grade open-source ERP platforms engineered for multi-organization, multi-accounting-schema (US GAAP + IFRS parallel ledgers), and multi-currency financial consolidation.



- **[LedgerSMB (`ledgersmb/LedgerSMB`)](https://github.com)**  

  Mature, strictly auditable open-source double-entry accounting and ERP system backed by PostgreSQL enforcing separation of duties, immutable posted transactions, and multi-currency reporting.



- **[hledger (`simonmichael/hledger`) & Beancount (`beancount/beancount` with Fava)](https://github.com)**  

  Auditable, Git-versioned open-source Plain Text Accounting engines supporting multi-entity ledger includes, automated FX valuation assertions, and instant consolidated GAAP/IFRS reports.



- **[Apache Superset (`apache/superset`) & Metabase (`metabase/metabase`)](https://github.com)**  

  Enterprise open-source Business Intelligence platforms layered over consolidation warehouses to visualize group P&L, entity-by-entity variance, cash-flow waterfalls, and working-capital KPIs.



- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  

  Blazing-fast open-source in-process analytical SQL database capable of joining millions of subsidiary journal rows, Parquet extracts, and `.xlsx` trial balances in milliseconds.



- **[Great Expectations (`great-expectations/great_expectations`)](https://github.com)**  

  Industry-standard open-source data quality framework automating pre-close reconciliation assertions (`Assets == Liabilities + Equity`, zero unmapped accounts, balanced intercompany eliminations).



- **[Gotenberg (`gotenberg/gotenberg`) & Carbone (`carboneio/carbone`)](https://github.com)**  

  High-reliability open-source PDF and Office report generators converting consolidated HTML/Markdown/JSON financial statements into pixel-perfect archival board binders.



- **[Paperless-ngx (`paperless-ngx/paperless-ngx`) & MinIO (`minio/minio` Object Lock)](https://github.com)**  

  Self-hosted OCR document archive and SEC 17a-4 WORM-compliant S3 object storage for safeguarding subsidiary audit sign-offs, intercompany agreements, and finalized statutory reports.



- **[ImmuDB (`codenotary/immudb`) & pgAudit (`pgaudit/pgaudit`)](https://github.com)**  

  Cryptographic Merkle-tree immutable database and PostgreSQL audit-logging extension ensuring consolidation adjustments, FX rates, and elimination entries maintain tamper-evident audit trails.
