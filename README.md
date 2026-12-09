# Honeywell Fire Safety — ERP-to-3PL Inventory Reconciliation & Supply Chain Analytics

An end-to-end Data Engineering and Supply Chain Analytics pipeline built on **Databricks (Unity Catalog, Delta Lake, Spark SQL)** and **Databricks AI/BI Dashboards**. The project ingests raw scraped Honeywell BW gas-detection catalog data, models multi-hub UK 3PL warehouse operations, reconciles ERP virtual book stock against physical 3PL WMS snapshots, tracks customs/dock-to-stock velocity, and audits monthly 3PL pallet storage overbilling.

---

## Business Problem & Domain Scope

Industrial safety distributors managing high-value gas detectors, short-shelf-life electrochemical sensors, and Hazmat calibration gases across third-party logistics (3PL) hubs face three recurring operational leakages:
1. **ERP vs. 3PL Book-to-Physical Drift:** Delayed Goods Receipt Notes (GRNs), unposted quarantined damages, and missed EDI dispatch messages create phantom stock or stockouts.
2. **Customs & Demurrage Bottlenecks:** International shipments—especially Hazmat calibration cylinders (`HS 2804.10.00`)—incur port customs holds and daily demurrage penalties (`£145/day` after 3 free days).
3. **3PL Pallet Storage Overbilling:** Warehouses frequently round up or miscalculate pallet-days against theoretical SKU pallet-tier capacities (`40`, `48`, or `240` units/pallet).

---

## Architecture & Medallion Data Pipeline

All transformations are implemented in [`HoneywellERP.ipynb`](./HoneywellERP.ipynb) using a three-layer **Medallion Architecture** stored as Delta tables in Unity Catalog (`workspace.default`):

```text
Raw Scraped CSV (./data/honeywell_catalog.csv)
       │
       ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ BRONZE LAYER (Raw Ingestion & Operational Event Logs)                   │
│  • workspace.default.honeywell_catalog      (Raw multi-line CSV dump)   │
│  • workspace.default.bronze_erp_po          (Inbound Purchase Orders)   │
│  • workspace.default.bronze_import_shipments(Customs, BOL & Gate-In)    │
│  • workspace.default.bronze_erp_ledger      (GRN & SO_DISPATCH txns)    │
│  • workspace.default.bronze_3pl_wms         (Daily physical & pallet)   │
└─────────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ SILVER LAYER (Cleansed, Standardized & Reconciled Entities)             │
│  • workspace.default.silver_honeywell_catalog                           │
│    └─ Stitches split multi-line rows, casts DOUBLE prices, flags status │
│  • workspace.default.silver_inventory_reconciliation                    │
│    └─ Daily batch-level join tagging MATCHED, TIMING_LAG_PENDING_GRN,   │
│       QUARANTINED_DAMAGE_UNPOSTED, and EDI_SYNC_DISCREPANCY             │
│  • workspace.default.silver_import_velocity                             │
│    └─ Calculates port-to-customs days, demurrage £ & dock-to-stock hrs  │
└─────────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ GOLD LAYER (Executive KPIs & Financial Audit Marts)                     │
│  • workspace.default.gold_daily_reconciliation_kpis                     │
│    └─ Daily variance units & £ value at risk by hub and root-cause status│
│  • workspace.default.gold_3pl_billing_audit                             │
│    └─ Monthly billed vs. theoretical pallet-days & £ overcharge claims  │
└─────────────────────────────────────────────────────────────────────────┘

```

---

## Interactive Executive Dashboards & Key Findings

The 3-page interactive report ([`Dashboard Pages.lvdash.json`](./Dashboard%20Pages.lvdash.json)) is built natively in **Databricks AI/BI Dashboards** with global hub filtering (`3PL-Midlands-Corby` and `3PL-South-Thurrock`) and top-level KPI counters.

### 1. Inventory Reconciliation Dashboard (ERP vs. 3PL WMS)
* **Root-Cause Classification:** Isolates true `EDI_SYNC_DISCREPANCY` events (~550 units) and `QUARANTINED_DAMAGE_UNPOSTED` stock (~595 units) from transient `TIMING_LAG_PENDING_GRN` delays (~1,545 units) so inventory controllers prioritize genuine shrinkage.
* **Batch & Shelf-Life Tracking:** Monitors `days_to_expiry` across 730-day sensor/calibration gas batches and 1,825-day hardware batches.

<img src="images/dashboard_page1_reconciliation.png" alt="Inventory Reconciliation Dashboard" width="100%">

### 2. Import Customs & Dock-to-Stock Velocity Dashboard
* **Hazmat Customs Impact:** Quantifies `~£7,685` in cumulative port demurrage exposure concentrated entirely on shipments flagged with customs holds (`customs_hold_flag = 1`), driven by Hazmat calibration gases (`HS 2804.10.00`) and international origins.
* **Warehouse Turnaround:** Tracks `dock_to_stock_hours` from 3PL gate-in to putaway timestamp by hub and freight forwarder.

<img src="images/dashboard_page2_import_velocity.png" alt="Import and Customs Velocity Dashboard" width="100%">

### 3. 3PL Pallet Storage Billing Audit Dashboard
* **Automated Invoice Verification:** Recomputes daily theoretical pallet occupancy (`CEIL((available_qty + quarantined_qty) / units_per_pallet)`) against 3PL billed pallet counts at `£0.65/pallet-day`, uncovering rising monthly storage overcharges from `£5` in Jan 2026 to `£145` in Jun 2026 (`~£405` total recoverable claims).

<img src="images/dashboard_page3_billing_audit.png" alt="3PL Billing Audit Dashboard" width="100%">

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| [`data/honeywell_catalog.csv`](./data/honeywell_catalog.csv) | Raw scraped Honeywell BW SKU catalog input dataset |
| [`HoneywellERP.ipynb`](./HoneywellERP.ipynb) | End-to-end Spark SQL pipeline creating Bronze, Silver, and Gold Delta tables |
| [`Dashboard Pages.lvdash.json`](./Dashboard%20Pages.lvdash.json) | Version-controlled Databricks AI/BI 3-page executive dashboard definition |
| [`images/`](./images/) | Full-page screenshots of the published Databricks AI/BI Dashboards |