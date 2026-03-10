# Marketplace Seller Management Web App

A Python-based, data-driven web application that helps marketplace sellers manage and optimize their operations by analyzing order data (products, quantities, revenue, net profit, margins, fees/taxes, and more). The app provides interactive dashboards for business insights and supports a structured backend/frontend architecture for maintainability and growth.

---

## Table of Contents
- [Project Title and Description](#project-title-and-description)
- [Functional Requirements](#functional-requirements)
- [Non-Functional Requirements](#non-functional-requirements)
- [Solution Architecture](#solution-architecture)
- [Technology Stack](#technology-stack)
- [Recommended Project Structure](#recommended-project-structure)

---

## Project Title and Description

**Marketplace Seller Management Web App** is a web-based analytics and management tool for marketplace sellers. It ingests marketplace order data (CSV/Excel/API), validates and transforms it into consistent business metrics, and provides dashboards and reports to guide day-to-day decisions.

Key goals:
- Centralize marketplace sales and order data
- Provide visibility into profitability (net profit, margins), taxes/fees, and performance trends
- Enable faster, data-driven decisions through interactive visualizations
- Support exportable reports for accounting and operational workflows

---

## Functional Requirements

### 1) Data Import & Synchronization
- Import order data from supported formats:
  - CSV and Excel uploads
  - (Optional) API connectors to marketplaces
- Support multiple marketplaces/accounts
- Scheduled or manual refresh
- Maintain ingestion history (timestamps, source, status)

### 2) Data Processing & Validation
- Validate schema and required fields (e.g., order_id, date, sku, quantity, price, fees, taxes)
- Handle missing or malformed data with clear error messages
- Deduplicate orders and reconcile updates
- Standardize currencies, date formats, and product identifiers
- Generate derived metrics:
  - Gross revenue, net revenue
  - COGS (if provided), fees, taxes
  - Net profit and margin %
  - Average order value, units sold

### 3) Dashboards & Analytics Views
- **Sales Performance**
  - Revenue trends (daily/weekly/monthly)
  - Orders, units sold, AOV
  - Best-selling products and categories
- **Product-Level Analytics**
  - SKU ranking by revenue, profit, margin
  - Stockout/low-performing item flags (if inventory data exists)
- **Profitability Analytics**
  - Profit trend over time
  - Margin breakdown by product/marketplace
  - Fee and tax impact analysis
- **Tax & Reporting**
  - Tax breakdown (by region, marketplace, category if available)
  - Exportable summaries for accounting
- **Inventory & Operations Insights (Optional)**
  - Inventory turnover, reorder suggestions
  - Shipping time and fulfillment performance (if data exists)

### 4) Data Export
- Export filtered datasets and summaries:
  - CSV/Excel exports
  - Report snapshots (PDF export optional)
- Support export presets (e.g., “Accounting Monthly Summary”)

### 5) User Management & Access Control
- User authentication (login/logout)
- Role-based access (e.g., Admin, Analyst, Viewer)
- Workspace/company separation (optional)
- Audit trail for admin actions (optional)

---

## Non-Functional Requirements

### Performance
- Responsive dashboards for typical datasets (e.g., 10k–500k rows)
- Efficient data processing with caching and incremental updates where possible

### Scalability
- Support increasing order volume and multiple sellers/marketplaces
- Architecture ready to move from local storage to a database and/or cloud deployment

### Security
- Secure authentication and credential storage for connectors
- Principle of least privilege for roles
- Secrets managed via environment variables or secret managers (in production)

### Reliability
- Clear error handling and user feedback during imports
- Logging for ingestion and processing failures
- Backup/recovery strategy for persisted data (database or files)

### Usability
- Simple upload flow and clear validation messages
- Clean dashboard navigation and consistent UI patterns
- Accessible visuals and readable tables

### Maintainability
- Modular backend with separated concerns (ingestion, processing, analytics, services)
- Type hints, linting, formatting, tests
- Documentation for setup, data formats, and workflows

### Privacy & Compliance
- Treat order/customer data as sensitive (PII handling)
- Data retention policy and export/delete workflows (optional)
- Compliance considerations depending on region (e.g., GDPR)

---

## Solution Architecture

### High-Level Overview
- **Frontend (Streamlit)**
  - Multi-page UI (import, dashboards, reports, settings)
  - Interactive charts and filters
  - Session state management
- **Backend (Python)**
  - Ingestion layer (file parsing, connector integration)
  - Processing/ETL layer (validation, normalization, metric generation)
  - Analytics layer (aggregations, KPI computation)
  - Persistence layer (local files initially; database later)

### Backend Components
1. **Data Ingestion**
   - File upload parser (CSV/Excel)
   - Marketplace connector interface (optional)
2. **Processing/ETL**
   - Schema validation
   - Normalization (dates, currencies, SKUs)
   - Deduplication and enrichment
3. **Analytics Services**
   - KPI calculations (profit, margin, AOV, etc.)
   - Aggregations by SKU, date, marketplace
4. **Persistence**
   - Local storage (Parquet/CSV) for early stage
   - DB option (SQLite/Postgres) for scalability
5. **Observability**
   - Logging (ingestion status, processing errors)
   - Optional metrics for performance monitoring

### Frontend Structure (Streamlit)
- Sidebar navigation (pages)
- Pages:
  - `Import Data` (upload + validation feedback)
  - `Sales Dashboard` (trends and KPIs)
  - `Profitability` (profit/margin + breakdowns)
  - `Products` (SKU-level insights)
  - `Reports & Export` (exports, presets)
  - `Settings` (users, connectors, preferences)

### Data Flow (Typical)
1. User uploads order data (CSV/Excel)
2. Backend validates and transforms data
3. Processed dataset is persisted
4. Dashboards read aggregated views from processed data
5. User filters and exports reports

---

## Technology Stack

### Core
- **Python 3.12.x**
- **Streamlit** (frontend dashboards, UI)
- **Pandas / NumPy** (data processing and analytics)

### Visualization
- **Plotly** or **Altair** (interactive charts)
- Streamlit native charts/tables

### Data Storage (options)
- Local: **Parquet** (via pyarrow) / CSV (early stage)
- Database: **SQLite** (local) or **PostgreSQL** (production-ready)

### APIs & Integrations (optional)
- Requests / httpx for marketplace APIs
- Authentication libraries depending on the chosen auth approach

### Quality & Tooling
- **pytest** (testing)
- **ruff** or **flake8** (linting)
- **black** (formatting)
- **mypy** (type checking)
- **pre-commit** (hooks)

---

## Recommended Project Structure

```text
lab-web-app/
├─ backend/
│  ├─ app/
│  │  ├─ __init__.py
│  │  ├─ config.py              # env config, constants
│  │  ├─ ingestion/
│  │  │  ├─ __init__.py
│  │  │  ├─ file_loader.py      # CSV/Excel parsing
│  │  │  ├─ validators.py       # schema checks
│  │  │  └─ connectors/         # optional API connectors
│  │  ├─ processing/
│  │  │  ├─ __init__.py
│  │  │  ├─ transform.py        # cleaning, normalization
│  │  │  ├─ metrics.py          # derived metrics (profit/margin)
│  │  │  └─ dedupe.py
│  │  ├─ analytics/
│  │  │  ├─ __init__.py
│  │  │  ├─ kpis.py             # KPI computations
│  │  │  └─ aggregations.py     # groupby summaries
│  │  ├─ storage/
│  │  │  ├─ __init__.py
│  │  │  ├─ repository.py       # read/write datasets
│  │  │  └─ paths.py
│  │  └─ services/
│  │     ├─ __init__.py
│  │     └─ reporting.py        # exports, report builders
│  ├─ tests/
│  │  └─ test_processing.py
│  └─ README.md                 # backend notes (optional)
├─ frontend/
│  ├─ streamlit_app.py           # main entry
│  ├─ pages/
│  │  ├─ 01_Import_Data.py
│  │  ├─ 02_Sales_Dashboard.py
│  │  ├─ 03_Profitability.py
│  │  ├─ 04_Products.py
│  │  ├─ 05_Reports_Export.py
│  │  └─ 06_Settings.py
│  ├─ components/
│  │  ├─ charts.py
│  │  └─ tables.py
│  └─ assets/
│     └─ styles.css              # optional styling
├─ requirements.txt
├─ README.md
└─ .gitignore