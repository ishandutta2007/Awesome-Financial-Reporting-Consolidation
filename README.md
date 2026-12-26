# Awesome-Financial-Reporting-Consolidation

# Top Financial Reporting & Consolidation Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Multi-Entity Group Consolidation, Intercompany Eliminations & Currency Translation (FX), Automated P&L / Balance Sheet / Cash-Flow Board Packs, Month-End Close & Reconciliation, Semantic Metric Layers & Statutory XBRL/PDF Filings*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Financial Reporting & Consolidation**. These consolidation engines, FP&A reporting suites, semantic metric layers, and ELT transformation pipelines unify multi-subsidiary General Ledgers—automating multi-currency FX translation (ASC 830 / IAS 21), intercompany eliminations, minority interest calculations, month-end close checklists, and audit-ready GAAP/IFRS board packs.

**Examples** include Sage Financial Reporting (Sage Intacct & Sage X3), Fathom, Spotlight Reporting, Datarails, Cube Cloud, Vena Solutions, BlackLine, Workiva, Jirav, and Syft Analytics (Xero) (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, multi-company double-entry ERP & consolidation ledgers (ERPNext, Odoo Community, iDempiere, LedgerSMB, hledger/Beancount), multi-ERP ELT & SQL consolidation pipelines (Airbyte, dlt, dbt Core, DuckDB, Great Expectations), spreadsheet-database & Excel consolidation workbenches (Grist, xlwings, Univer), and BI-as-Code / XBRL disclosure engines (Evidence, Arelle, Cube, Apache Superset, Metabase, Gotenberg) — ideal for group controllers, CFOs, chartered accountants, FP&A leads, and financial data engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Sage Financial Reporting (Sage Intacct & Sage X3)](https://sage.com)**  
  Cloud multi-dimensional financial reporting and continuous global consolidation suite automating multi-currency translations, intercompany eliminations, and GAAP/IFRS board books.

- **[Fathom](https://fathomhq.com)**  
  Financial analysis, management reporting, cash-flow forecasting, and multi-entity consolidation platform integrating natively with Xero, QuickBooks, MYOB, and Excel spreadsheets.

- **[Spotlight Reporting](https://spotlightreporting.com)**  
  Cloud financial reporting, multi-entity consolidation, and three-way forecasting suite built for CFOs and accounting firms using Xero, QuickBooks, Sage, and custom executive board packs.

- **[Datarails](https://datarails.com)**  
  Excel-native FP&A and financial consolidation solution automating multi-entity ERP/CRM data rollups, version control, variance analysis, and interactive web dashboards while preserving native Excel models.

- **[Cube Cloud](https://cube.dev)**  
  Universal semantic layer and FP&A reporting hub featuring native Excel and Google Sheets add-ins (`Cube for Excel`) that sync governed warehouse metrics and dimensional rollups bi-directionally.

- **[Vena Solutions](https://venasolutions.com)**  
  Complete financial reporting, consolidation, and FP&A platform combining a native Microsoft Excel interface with a centralized OLAP database, intercompany eliminations, and close workflows.

- **[BlackLine](https://blackline.com)**  
  Market-leading financial close and account reconciliation SaaS automating intercompany transaction matching, balance sheet substantiation, journal entry controls, and audit binder preparation.

- **[Workiva](https://workiva.com)**  
  Connected statutory reporting, SEC/ESEF XBRL filing, and ESG disclosure platform linking consolidated ERP numbers directly into board packs, 10-K/10-Q filings, and audit trails.

- **[Jirav](https://jirav.com)**  
  All-in-one FP&A and financial reporting software uniting driver-based financial modeling, workforce planning, three-statement reporting, and executive KPI dashboards.

- **[Syft Analytics (by Xero)](https://syftanalytics.com)**  
  Interactive financial reporting, multi-currency consolidation, and benchmarking platform transforming Xero, QuickBooks, and Sage ledger data into visual management reports.

## Open-Source GitHub Projects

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
