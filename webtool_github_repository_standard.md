# Lab Guidelines: Repository Layout for Web-Tool Projects

These guidelines apply to any lab project that combines a data pipeline with a web frontend—and optionally an API, benchmark evaluations, or a manuscript. 

Start from the standard layout below and delete whatever folders your specific project doesn't use. If an older repo already has `inputs/`, `outputs/`, and `build/` sitting at the root and working fine, leave it alone. Only adopt this layout when starting a new project.

---

## 1. Core Principles

* **A folder has one job.** It is either source data, pipeline code, a build artifact, a deployed web asset, a test suite, a benchmark harness, or documentation. Never mix these up.
* **Inputs are read-only; outputs are reproducible.** Nothing in `data/inputs/` is ever touched or edited by hand or code. Everything in `data/outputs/` must be completely reproducible from `data/inputs/` and `pipeline/` using standard Makefile targets.
* **`web/` is the single deployment root.** Whatever gets deployed to the web host lives in `web/` (plus static crawler pages generated during deploy). If an asset isn't there, it doesn't get served.
* **Standard commands live in the Makefile.** A new lab member should only need four commands to get moving: `make setup`, `make smoke`, `make test`, and `make build`.
* **Decide public vs. private** If a repository contains licensed datasets, internal lab notes, or an unpublished manuscript, keep the working repo private. When it's time to publish, produce the public repository via an allowlist export script—never by toggling a private GitHub repo to public. Git history keeps deleted files forever.
* **Quarantine secrets, licensed data, and large binaries.** Never commit credentials, licensed inputs, or files over 50 MB. Environment variables and API keys live in `.env` (gitignored). `.env.example` tracks required variable names with empty values. Large published artifacts go to Zenodo or object storage (Cloudflare R2 or AWS S3), and the README records the DOI or URL.

---

## 2. Standard Repository Layout

```text
<tool>/
|-- README.md                 # What it is, live URL, quick start, citation, license
|-- LICENSE
|-- CITATION.cff
|-- CHANGELOG.md
|-- DATA_SOURCES.md
|-- Makefile                  # Standard targets: setup, smoke, test, build, deploy
|-- pyproject.toml            # Python packaging & dependencies (or requirements.txt)
|-- requirements.txt          # Core pipeline and API runtime dependencies
|-- requirements-dev.txt      # Pytest, linters, and developer-only tools
|-- Dockerfile                # Optional: container definition for pipelines or APIs
|-- docker-compose.yml        # Optional: local multi-service orchestration
|-- .env.example              # Template of required env vars with empty values
|-- .gitignore
|-- .gitattributes
|
|-- data/
|   |-- inputs/               # Raw, immutable source files (never modified)
|   |   `-- benchmarks/       # Benchmark ground truth and gold-standard evaluation sets
|   `-- outputs/              # build products like lookup tables
|       `-- benchmarks/       # Benchmark evaluation run metrics, scorecards, and logs (these should also go directly in the paper if being used)
|-- pipeline/                 # Code for data ETL: source loaders, normalization, export
|-- web/                      # The actual app and client assets served to production
|-- benchmarks/               # Code for benchmarking: Evaluation code, runners, and METHODOLOGY.md
|-- scripts/                  # Code for Operational tasks: upload, deploy, sync, git hooks
|   |-- hooks/                # Local git hooks
|   |-- replay/               # Targeted patches to outputs/ without a full rebuild
|   `-- audits/               # Data-quality and regression checks run by hand
|-- tests/
|-- docs/                     # Design specs, tutorials, audits, deployment SOPs
|   `-- case_studies/         # Worked examples, tutorials, and demonstration workflows
|-- paper/
|-- logs/
`-- .github/workflows/        # CI/CD: automated tests etc
```

### Optional Extensions & Structural Rules

* **`api/` & `mcp_server/`:** Only add `api/` (with its own isolated `requirements.txt`) if the project serves dynamic REST or GraphQL endpoints. Only add `mcp_server/` if building an LLM agent interface. Omit both if the web tool is purely static.
* **Why `benchmarks/` stays at the root:** `benchmarks/` contains executable evaluation harnesses and test runners. `docs/` is reserved for human-readable text.
* **Why `case_studies/` lives in `docs/`:** Most case studies here are narrative walkthroughs, biological interpretations, and parameter recipes. Some include demonstration scripts. Grouping them inside `docs/case_studies/` keeps the root tidy and frames them as user guides.
* **`paper/` stays private:** Do not track manuscripts in public repositories. Keep them in the private working repo and leave them off the public allowlist export.

---

## 3. Directory Rules

### `data/inputs/`
* One lowercase subfolder per data source: `data/inputs/drugbank/`, `data/inputs/wwad/`.
* Ground-truth truth-sets and gold standards used for evaluation live under `data/inputs/benchmarks/`.
* Keep the supplier's original filename when it has no spaces; otherwise rename it (`drugbank_vocabulary.csv`) and record the original name in `DATA_SOURCES.md`.
* Download and fetch scripts live in `scripts/`, never inside the data directory itself.
* Licensed and large files (>50 MB) must be gitignored. The repository documentation must explain how to obtain them.

### `data/outputs/`
* Name files `<tool>_<content>.<ext>` (e.g., `syndex_annotations.parquet`).
* Evaluation results and performance metrics generated by benchmark runs live under `data/outputs/benchmarks/`.
* Commit a small canonical output artifact only when unit tests or a static release require it. Never commit large files or files that churn on every rebuild—publish them to object storage and record the location.
* Review sheets and curation CSVs go in `data/outputs/reviews/`.
* Never hand-edit an output file. If something needs fixing, modify the code in `pipeline/` or write a targeted replay script under `scripts/replay/`.

### `pipeline/`
* Every entry point (any script run directly from the command line) must start with a docstring stating its inputs and outputs.
* Include a `make smoke` target that runs the pipeline on small bundled fixtures, requires zero network and no licensed data, and finishes quickly.
* Consider this as the factory that runs the build, reads from data/input, writes to data/output.
* The web tool has no data or serves corrupted tables if the scripts here fail.

### `web/`
* Contains the production app: static assets, CSS, JavaScript, icons, `robots.txt`, platform configurations (`wrangler.toml`), and edge functions.
* Split monolithic interfaces into `web/css/` and `web/js/` once the code outgrows a single HTML file.
* Vendor a third-party library locally only when same-origin constraints prevent using a CDN; document it with a one-line explanation in the README.
* **Search and Crawling:** Pre-rendered HTML pages built for search engines are deploy artifacts. Generate them during the deploy step into the directory/branch the host serves, and keep them gitignored. Public URLs could be listed in `sitemap.xml`, and sitemap can be referenced by `robots.txt`. Do not put public data behind logins or use `noindex`.
* **Logic Parity (Static Tools Only):** If an algorithm is implemented in both Python and JavaScript, check the implementations do not drift apart. If the UI relies on an `api/` backend instead, keep the logic strictly in Python and skip the duplicate JS code.

### `benchmarks/`
* Contains evaluation scripts (e.g., `run_eval.py`) and a clear `METHODOLOGY.md` explaining the evaluated metrics, datasets, and reproduction commands.
* Reads immutable truth-sets from `data/inputs/benchmarks/` and writes run outputs directly to `data/outputs/benchmarks/`. No data files or run logs should live inside `benchmarks/` itself.
* Any benchmark numbers cited in a paper or README must trace directly to a reproducible file in `data/outputs/benchmarks/`.

### `scripts/`
* Operational tasks run by hand: release tagging, manual deployments, overnight builds, remote storage syncs, and data audits.
* Every shell script must lead with a header comment stating its purpose and required environment variables.
* Source credentials dynamically from the environment (`set -a; source .env; set +a`), never hardcoded.

### `tests/`
* `make test` runs the full test suite (Pytest + any JavaScript tests).
* The Python version specified in the `README.md` must match the version CI installs.
* Put developer testing tools like `pytest` in `requirements-dev.txt`, installed via `make setup`. Tests with optional dependencies must skip explicitly when those dependencies aren't present.
* Licensing checks and data-regression checks, if any, belong in `tests/` too.

### `docs/`
* `docs/design/` holds one concise specification per major architectural decision: what was decided and why.
* Contains tutorials, audit reports, and deployment SOPs.
* Do not commit transient AI execution plans, task checklists. Keep version release notes consolidated in `CHANGELOG.md`.
* `docs/case_studies/`: Self-contained subfolders containing a `README.md` walkthrough, example inputs, and any standalone demonstration scripts. Case studies may import the tool package to illustrate workflows, but the core pipeline and web app should not import from a case study.

### `paper/`
* Kept strictly in the private repository and excluded from the public allowlist.

---

## 4. Naming Conventions

| Item | Convention | Example |
| :--- | :--- | :--- |
| **Directories** | lowercase, snake_case | `data/inputs/`, `case_studies/` |
| **Python Files** | `snake_case.py`; tests `test_*.py` | `pipeline/normalize.py`, `tests/test_loader.py` |
| **Data Files** | `<tool>_<content>.<ext>`, no spaces | `data/outputs/syndex_features.parquet` |
| **Dated Files** | `YYYY-MM-DD-<name>.<ext>` (chronological sort) | `2026-10-30-data-audit.json` |
| **Environment Variables** | `<TOOL>_*` prefix, listed in `.env.example` | `SYNDEX_API_KEY`, `SYNDEX_DB_URL` |
| **Git Branches** | `main` (stable), `feature/<topic>`, `fix/<topic>` | `feature/gtex-v8-loader` |
| **Releases** | Semantic tags (`vX.Y.Z`) + `CHANGELOG.md` entry | `v1.2.0` |

*Tool Renaming Protocol:* When renaming a tool, say so at the top of `README.md`. List any external identifiers that must retain the legacy name (domains, cloud storage buckets, permanent IRIs, Docker registries), and supply an automated migration script for old outputs (e.g., `scripts/replay/rename_outputs_to_<tool>.py`).

---

## 5. What May Be Committed

* **Under 10 MB (Direct Git):** Configs, schemas, small unit-test fixtures, and lightweight lookup tables needed by tests.
* **10–50 MB (Caution):** Permitted only when strictly necessary for tests or static releases, and only if the file does not change on every rebuild. Use Git LFS. If a file of this size is regenerated on every build, host it externally instead.
* **Over 50 MB (Strictly External):** Zenodo, Hugging Face Datasets, or S3/R2 storage, with the DOI or URL recorded in `README.md` and `CITATION.cff`.
* **`.gitignore` Rules:** Exclude `.env`, `.venv/`, `node_modules/`, `__pycache__/`, `.DS_Store`, `logs/`, licensed inputs, and generated crawler pages. Any non-obvious ignore rule must include an explanatory comment.

---

## 6. Public and Private Repositories

1. Keep the working development repository private whenever it contains proprietary inputs, sensitive configurations, internal docs, or pre-publication manuscripts.
2. Build the public repository by exporting allowlisted paths to an orphan branch or dedicated public remote.
3. Keep `paper/` and `docs/internal/` completely off the public allowlist.

## 7. Clarification: `pipeline/` vs. `benchmarks/` vs. `scripts/`

Technically speaking, every file inside `pipeline/`, `benchmarks/`, and `scripts/` is executable Python, Bash, or R code. However, they are separated because they have fundamentally different lifecycles, data contracts, and failure modes:

* **`pipeline/` (e.g., `pipeline/normalize.py`):**  
  Runs during automated builds (`make build`, `make smoke`). Reads raw inputs (`data/inputs/`), transforms features, and writes production lookup artifacts (`data/outputs/syndex_interactions.parquet`).  
  *Failure impact:* The web application has no data or serves corrupted tables.

* **`benchmarks/` (e.g., `benchmarks/run_eval.py`):**  
  Runs during scientific validation. Reads ground-truth gold standards (`data/inputs/benchmarks/`), evaluates predictions from `data/outputs/`, calculates metrics (AUROC, AUPRC, top-100 precision), and outputs results to `data/outputs/benchmarks/results.csv`.  
  *Failure impact:* The web tool works fine, this is for the manuscript.

* **`scripts/` (e.g., `scripts/upload_to_r2.sh`):**  
  Operational and maintenance utilities run on demand by a human or CI job. Moves completed products from `data/outputs/` to external storage (Cloudflare R2, Zenodo). It never modifies biological data or computes evaluation metrics.  
  *Failure impact:* Core data remains intact but failure of operational task to update.


## Architecture Overview

```mermaid
flowchart TD
    %% ========================================================
    %% STYLE DEFINITIONS
    %% ========================================================
    classDef dataTier fill:#f0f9ff,stroke:#0284c7,stroke-width:2px,color:#0c4a6e;
    classDef execTier fill:#f8fafc,stroke:#334155,stroke-width:2px,color:#0f172a;
    classDef webTier fill:#ecfdf5,stroke:#059669,stroke-width:2px,color:#064e3b;
    classDef opsTier fill:#fffbeb,stroke:#d97706,stroke-width:2px,color:#78350f;
    classDef privTier fill:#fef2f2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d;

    %% ========================================================
    %% 1. REPOSITORY DATA TIER
    %% ========================================================
    subgraph DataStorage["📁 data/ (Storage Engine)"]
        subgraph InStore["data/inputs/ (Strictly Immutable)"]
            RawSrc["External Raw Datasets<br/><code>data/inputs/&lt;source&gt;/</code>"]:::dataTier
            BenchTruth["Evaluation Ground Truth<br/><code>data/inputs/benchmarks/</code>"]:::dataTier
        end

        subgraph OutStore["data/outputs/ (Reproducible Artifacts)"]
            ProdData["Processed Tables & Indexes<br/><code>data/outputs/&lt;tool&gt;_*.parquet</code>"]:::dataTier
            EvalScores["Benchmark Scorecards<br/><code>data/outputs/benchmarks/</code>"]:::dataTier
        end
    end

    %% ========================================================
    %% 2. PIPELINE & EVALUATION ENGINE
    %% ========================================================
    subgraph Engine["⚙️ Execution Logic"]
        Pipeline["pipeline/ (Core ETL Factory)<br/>• normalize.py<br/>• stable_ids.py<br/>• export_web.py"]:::execTier
        BenchCode["benchmarks/ (Scientific Validation)<br/>• run_eval.py<br/>• METHODOLOGY.md"]:::execTier
        TestSuite["tests/ (Automated Quality Guards)<br/>• Pytest suite<br/>• Data regression tests<br/>• Schema & license audits"]:::execTier
    end

    %% ========================================================
    %% 3. OPERATIONAL TOOLBOX
    %% ========================================================
    subgraph Ops["🛠️ scripts/ (Operational Toolbox)"]
        Hooks["scripts/hooks/<br/>(Pre-commit logic parity)"]:::opsTier
        Replay["scripts/replay/<br/>(Direct output patching)"]:::opsTier
        Audits["scripts/audits/<br/>(Manual data sanity checks)"]:::opsTier
        Uploader["scripts/upload_to_r2.sh<br/>(Remote sync & release)"]:::opsTier
    end

    %% ========================================================
    %% 4. WEB SERVING TIER
    %% ========================================================
    subgraph ServingTier["🌐 web/ (Deployment Root)"]
        StaticGen["CI Pre-render Step<br/><code>scripts/generate_static_pages.py</code>"]:::webTier
        WebDir["web/ (Production Assets)<br/>• index.html (SPA UI)<br/>• js/ & css/ assets<br/>• static_pages/ (Crawlable HTML)<br/>• sitemap.xml & robots.txt"]:::webTier
        Host["GitHub Pages CDN<br/>(Public Web Portal)"]:::webTier
    end

    %% ========================================================
    %% 5. GOVERNANCE & PRIVATE BOUNDARIES
    %% ========================================================
    subgraph Governance["📚 Documentation & External Release"]
        Docs["docs/<br/>• Architecture Specs<br/>• Deployment SOPs"]:::execTier
        Cases["docs/case_studies/<br/>• User Walkthroughs<br/>• Standalone Notebooks"]:::execTier
        Paper["paper/ (Private Repo Only)<br/>• LaTeX manuscript<br/>• Figures & drafts"]:::privTier
        Zenodo["External Storage / Zenodo<br/>(Large Datasets > 50MB)"]:::opsTier
    end

    %% ========================================================
    %% EXPLICIT FLOW CONNECTIONS
    %% ========================================================
    
    %% Pipeline Read/Write
    RawSrc -->|"1. Reads raw data"| Pipeline
    Pipeline -->|"2. Writes built tables"| ProdData

    %% Benchmark Read/Write
    BenchTruth -->|"Reads gold standard"| BenchCode
    ProdData -->|"Reads predictions"| BenchCode
    BenchCode -->|"Writes scorecards/CSV"| EvalScores

    %% Operational Maintenance Links
    Replay -->|"Patches outputs directly without rerun"| ProdData
    Audits -.->|"Inspects data distribution (read-only)"| ProdData
    Uploader -->|"Uploads large files (>50MB)"| Zenodo
    ProdData -.->|"Source for large upload"| Uploader

    %% Quality & Parity Checks
    TestSuite -.->|"Validates row counts & invariants"| ProdData
    Hooks -.->|"Blocks commit if JS/Python logic drifts"| WebDir

    %% Web Serving Pipeline
    ProdData -->|"Reads tables to build static HTML"| StaticGen
    StaticGen -->|"Generates crawlable pages & sitemap"| WebDir
    ProdData -->|"Bundled / Range-queried in app"| WebDir
    WebDir -->|"Serves complete portal"| Host

    %% Explanatory & Private Boundaries
    Pipeline -.->|"Imported by (one-way)"| Cases
    EvalScores -.->|"Cited in manuscript"| Paper
```
