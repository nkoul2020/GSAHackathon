This is the README for the mcp-fra-safety repo
# mcp-fra-safety

**Cross-agency federal rail safety and workforce intelligence for AI agents.**

`mcp-fra-safety` is a **Model Context Protocol (MCP)** server built with **FastMCP** and **Databricks Unity Catalog**. It unifies and governs data spread across **two separate federal regulatory agencies**—the **Federal Railroad Administration (FRA)** and the **Surface Transportation Board (STB)**—giving AI agents (such as Databricks AI Playground, Claude, or custom LangGraph/Agent Framework apps) auditable, regulatory-accurate analytical access to U.S. railroad safety and employment records.

---

## Two Federal Agencies, Five Unified Datasets

Railroad safety and Class I workforce reporting in the United States are split across two independent federal authorities. This MCP server bridges both agencies inside a single governed Unity Catalog layer:

| Federal Agency | Statutory Authority | Unity Catalog Tables | What It Covers |
| :--- | :--- | :--- | :--- |
| **Federal Railroad Administration (FRA)** *(U.S. Dept. of Transportation)* | **49 CFR Part 225** | `form_54_accidents`<br>`form_55a_casualties`<br>`form_55_operational`<br>`form_57_crossings` | Rail equipment accidents, employee/passenger/trespasser casualties, system train-miles & man-hours, and highway-rail grade crossing incidents. |
| **Surface Transportation Board (STB)** *(Independent Economic Regulator)* | **49 CFR Part 1246** | `stb_1246_all_carriers` | Monthly Class I railroad employment headcounts (`Mid-month` Form C / Part 1246 filings) across employee craft categories `L100`–`L600`. |

---

## Why This Exists

Asking a general-purpose LLM to write raw SQL across FRA and STB railroad tables may produces wrong numbers due to cross-agency and domain-specific reporting rules:
- **Multi-train collisions get double-counted** when two railroads file separate FRA Form 54 reports (`jointcd = '1'` vs. `'2'`/`'3'`) for the same incident.
- **State-level safety rates break** when local accident counts are divided by system-wide FRA Form 55 train-miles or STB Part 1246 headcounts.
- **Cross-agency joins fail** because FRA and STB use different carrier reporting marks (`CSX` vs. `CSXT`, `CN` vs. `GTC`, `ATK` vs. `AMTK`).

This server encodes both agencies' reporting rules directly into deterministic, read-only MCP tools, methodology resources, and workflow prompts—achieving **100% numeric parity** with official FRA Open Data portals.

---

## Architecture

```mermaid
flowchart LR
    Agent["AI Agent / Databricks Playground"] -- "Streamable-HTTP (/mcp)" --> App["Databricks App<br/>(FastAPI + FastMCP v0.2.0)"]
    App --> Tools["9 MCP Tools<br/>6 Methodology Resources<br/>5 Workflow Prompts"]
    Tools -- "Read-Only Parameterized SQL" --> UC["Databricks Unity Catalog"]
    subgraph UC ["Cross-Agency Unity Catalog Layer (5 Tables)"]
        subgraph FRA ["FRA · 49 CFR Part 225"]
            F54["form_54_accidents"]
            F55A["form_55a_casualties"]
            F55["form_55_operational"]
            F57["form_57_crossings"]
        end
        subgraph STB ["STB · 49 CFR Part 1246"]
            STB1["stb_1246_all_carriers"]
        end
    end
```

---

## What You Can Ask an AI Agent

Once connected to the `/mcp` endpoint, users can ask natural-language questions like:
- **Cross-Agency Workforce & Safety Synthesis (STB + FRA):** *"Compare CSXT (CSX) and GTC (CN) average monthly Class I employment from 2020 to 2025 alongside their FRA train accident and employee casualty rates per 1,000 employees."*
- **System Safety Scorecard (FRA):** *"Generate an FRA Report 1.12 rail safety overview for BNSF in Calendar Year 2024, and compare macro deduplicated collisions against railroad-level damage costs."*
- **Multi-Carrier Discrepancy Audit (FRA):** *"Audit 2023–2024 multi-train collisions where reporting railroads filed conflicting primary cause codes, then walk all linked records across Forms 54, 57, and 55a."*
- **Corridor & Grade Crossing Hotspots (FRA):** *"Analyze highway-rail grade crossing hotspots and metro corridor risk in Chicago, IL for 2023–2024."*

---

## MCP Primitives (9 Tools, 6 Resources, 5 Prompts)

### Tools (9)
| Tool Name | Agency Scope | Purpose |
| :--- | :---: | :--- |
| `get_report_1_12_rail_safety_overview` | FRA | Replicates FRA Report 1.12 safety overview & normalized rates across Forms 54, 55a, 57, and 55. |
| `get_train_accident_summary` | FRA | Replicates Form 54 Reports 2.03 (non-crossing), 3.10 (including crossings), and 3.18 (`table1_macro` & `table2_railroad`). |
| `audit_joint_track_cause_discrepancies` | FRA | Self-joins Form 54 collisions to surface conflicting cause codes & speeds across primary (`jointcd='1'`) and secondary (`jointcd IN ('2','3')`) filings. |
| `analyze_highway_rail_crossings` | FRA | Replicates Form 57 Reports 1.11, 2.08, 5.14, 5.15 & identifies high-risk USDOT crossing IDs. |
| `analyze_metro_corridor_safety` | FRA | Synthesizes multi-portal train accident, casualty, and crossing risk across metropolitan corridors. |
| `walk_across_fra_forms` | FRA | Traces a single incident or USDOT crossing across Forms 54, 57, and 55a. |
| `analyze_class1_employment_and_safety` | **STB + FRA** | Pairs STB Part 1246 Class I headcounts (`L100`–`L600`) with FRA Form 54 & 55a safety rates via AAR reporting-mark crosswalks. |
| `run_fra_sql_query` | **STB + FRA** | Executes governed, read-only `SELECT`/`WITH` queries across all five whitelisted FRA and STB Unity Catalog tables (blocks DDL/DML). |
| `audit_delta_table_versions` | **STB + FRA** | Inspects Unity Catalog Delta `DESCRIBE HISTORY` logs across both FRA and STB tables for governance and retroactive updates. |

### Methodology Resources (6)
*These `fra://` URIs are internal MCP resource identifiers fetched by AI agents via `resources/read` (not external browser URLs), encoding official federal reporting rules directly in server memory:*

- `fra://reference/preparing-reports-guide` — Summarizes the official [FRA Guide for Preparing Accident/Incident Reports (49 CFR Part 225)](https://railroads.dot.gov/elibrary/fra-guide-preparing-accidentincident-reports-0) and multi-carrier `jointcd` deduplication rules.
- `fra://reports/1.12-methodology` — Report 1.12 overview calculations and geographic blank-rate rules.
- `fra://reports/train-accidents-methodology` — Form 54 Report 2.03 vs. Report 3.10 definitions and `jointcd` rules.
- `fra://reports/form57-crossings-methodology` — Form 57 grade crossing reporting and USDOT Crossing Inventory linkage.
- `fra://reference/filter-glossary` — Standardized railroad, parent system, FRA region, SMT, and geographic filter definitions.
- `fra://reference/cause-code-categories` — FRA Appendix C primary cause code groups (`H`, `T`, `E`, `S`, `M`).

### Workflow Prompts (5)
- `fra_and_safety_briefing` — Cross-agency synthesis pairing FRA safety metrics with STB Part 1246 workforce trends.
- `railroad_system_safety_scorecard` — Normalized Report 1.12 & 3.10 parent railroad scorecard with subsidiary breakdown and joint-track audit.
- `metro_safety_audit_briefing` — Cross-portal metro corridor safety briefing across Forms 54, 55a, and 57.
- `grade_crossing_hotspot_audit` — State-level Form 57 warning device, road user, and USDOT crossing hotspot audit.
- `joint_track_discrepancy_review` — Regulatory discrepancy audit of multi-carrier Form 54 cause-code and speed mismatches.

---

## Regulatory & Cross-Agency Parity Rules Enforced

1. **Context-Aware Collision Deduplication (`jointcd`):**
   - **Unfiltered Macro Totals** *(U.S., Region, State, County, City without carrier filters)*: Counts `DISTINCT incidentkey` where `jointcd = '1'` so multi-railroad collisions are counted once.
   - **Carrier-Filtered Queries** *(`railroad_code`, `parent_railroad_code`, `railroad_class`, `railroad_group`, `smt`)*: Counts `DISTINCT incidentkey` across all `jointcd` values (`'1'`, `'2'`, `'3'`) because a carrier may be recorded as primary or secondary in a joint event.
2. **Strict Crossing Boundary (`accident_type_code`):**
   - Excludes highway-rail grade crossing accidents strictly via `TRIM(CAST(accident_type_code AS STRING)) NOT IN ('7', '07')` for Report 2.03 and Report 1.12 train accident totals, while including them (`include_crossings=True`) for Report 3.10.
3. **Geographic Blank-Rate Guardrail:**
   - Returns `None` for FRA Form 55 operational denominators (train-miles, employee hours) and STB Part 1246 headcounts whenever `state`, `county`, or `city` filters are active, preventing invalid division of local events by system-wide denominators.
4. **Calendar & Federal Fiscal Year Support:**
   - Supports both Calendar Year (Jan–Dec) and Federal Fiscal Year (Oct 1 – Sep 30) across FRA forms.
5. **Cross-Agency STB $\leftrightarrow$ FRA Reporting-Mark Crosswalk:**
   - Maps STB Part 1246 AAR reporting marks to FRA Part 225 codes (`CSXT` $\leftrightarrow$ `CSX`, `GTC` $\leftrightarrow$ `CN` U.S. operations, `AMTK` $\leftrightarrow$ `ATK`).

### Verified Portal Parity Benchmark (BNSF Parent Railroad, Report 3.10)
Validated against FRA Open Data Portal `wjun-6kqb` (Report 3.10 — Train Accidents Including Highway-Rail Crossings, `parent_railroad_code = "BNSF"`):

| Calendar Year | Strict `jointcd = '1'` Only (Legacy) | All Carrier `jointcd` (`1`, `2`, `3`) (`v0.2.0`) | Official FRA Portal Value |
| :--- | :---: | :---: | :---: |
| **2020** | 342 | **362** | 362 |
| **2021** | 284 | **306** | **306** |
| **2022** | 367 | **382** | 382 |
| **2023** | 435 | **458** | 458 |
| **2024** | 350 | **378** | 378 |
| **2025** | 322 | **331** | 331 |

---
Note: These numbers are a point in time when verification was performed (11/23/2026). Railroads can retroactively update data

## Repository Structure

```text
mcp-fra-safety/
├── app.yaml                        # Databricks App runtime & sql-warehouse resource binding
├── .env.example                    # Environment variable template (copy to .env locally)
├── requirements.txt                # Python dependencies (FastMCP, FastAPI, Databricks SDK)
├── deploy/databricks/app.py        # FastAPI + FastMCP Streamable-HTTP entrypoint (/mcp)
├── src/fra_safety_mcp/
│   ├── config.py                   # Environment & Unity Catalog table configuration
│   ├── db.py                       # Parameterized SQL Warehouse execution & schema helpers
│   ├── queries.py                  # Canonical FRA time, carrier, geo & Form 54/55a/57 filters
│   ├── resources.py                # 6 fra:// regulatory methodology resources
│   ├── prompts.py                  # 5 structured analytical workflow prompts
│   ├── server.py                   # FastMCP server registration
│   └── tools/                      # 9 MCP analytical & governance tools (FRA + STB)
├── eval/
│   ├── dataset.jsonl               # 19-case cross-agency parity & guardrail benchmark
│   ├── run_eval.py                 # Automated benchmark runner
│   └── verify_live_endpoint.py     # Live Databricks App endpoint check
├── notebooks/
│   ├── 01_ingest_and_verify.ipynb  # Unity Catalog ingestion & verification notebook
│   └── 02_generate_submission_pdf.ipynb
└── tests/                          # Unit tests for server registration, schemas & guardrails
```

---

## Quickstart (Databricks Notebook & Apps)

1. **Configure Environment:**
   Copy `.env.example` to `.env` in your Workspace folder and set `DATABRICKS_WAREHOUSE_ID`, `FRA_CATALOG`, `FRA_SCHEMA`, and `MCP_APP_URL`.
2. **Run Tests & Parity Benchmarks (Databricks Notebook):**
   Install dependencies (`%pip install -r requirements.txt`) and run:
   - `pytest -v` — Validates FastMCP server registration, tool schemas, and `fra://` methodology resources.
   - `python eval/run_eval.py` — Executes the **19-case Unity Catalog parity & security guardrail benchmark** (`eval/dataset.jsonl`) and writes `eval/eval_report.json`.
3. **Deploy to Databricks Apps:**
   In **Compute -> Apps**, create or edit your app, attach your SQL Warehouse under **Resources** using resource key **`sql-warehouse`**, grant the app's Service Principal `USE CATALOG`, `USE SCHEMA`, and `SELECT` on all five FRA and STB Unity Catalog tables, and deploy the repository root to serve Streamable-HTTP at `/mcp`.
4. **Connect to AI Playground:**
   Open **AI/ML -> Playground**, choose a tool-enabled model, click **Tools -> + Add tool -> MCP Server**, and select your deployed app.
