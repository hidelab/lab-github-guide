# Hide Lab Analysis & External Collaborator Repository Standard

This standard defines how analysis repositories are structured, maintained, and shared with external collaborating laboratories within the `hidelab` GitHub organization. Its primary goals are **reproducibility**, **strict protection of DUA/PHI data**, and **clear ownership boundaries** during project handoffs and member offboarding.

---

## 1. Core Principles

1. **One Project, One Repository:** Each standalone manuscript, sub-project, or collaborator deliverable must live in its own dedicated repository (`hidelab/<LeadAuthor>_<Topic>_<Year>`, e.g., `Adewale_Castanho_2026`). Never bundle unrelated projects inside a single repository.
2. **Code Only — Zero Data or Outputs in Git:** GitHub repositories store **source code, environment definitions, and lightweight configuration templates only**. Never commit raw data, processed matrices, clinical/phenotype tables, intermediate objects (`.rds`, `.h5ad`, `.parquet`), or generated figures/tables.
3. **Directory Scaffolding via `.gitkeep`:** Repositories should still maintain standard `data/` and `output/` folder structures so scripts run out-of-the-box without directory-not-found errors, using `.gitkeep` placeholders and strict `.gitignore` rules.
4. **Symmetrical Handoff Boundaries:** When handing off completed analyses or minor revisions to an external lab's bioinformatician, Hide Lab provides a clean, self-contained code and data snapshot rather than ongoing open-ended repository maintenance.

---

## 2. Standard Directory Layout

Every analysis repository intended for internal use or external collaboration must follow this layout:

```text
<LeadAuthor>_<Topic>_<Year>/
├── README.md                  # Project overview, R-drive/OneDrive data paths, & execution steps
├── .gitignore                 # Blocks all contents inside data/ and output/ (except .gitkeep)
├── environment.yml            # Conda/Mamba environment (or renv.lock / Dockerfile)
├── config/
│   └── paths.example.yaml     # Parameterized input/output paths (no sensitive paths committed)
├── scripts/                   # Numbered or modular analysis scripts (01_preprocess.R, etc.)
│   └── utils/                 # Helper functions
├── data/
│   └── .gitkeep               # Empty tracked folder; all data files ignored by Git
└── output/
    └── .gitkeep               # Empty tracked folder; all results/figures ignored by Git
```

### Mandatory `.gitignore` Rules for `data/` and `output/`

Include the following rules in every repository `.gitignore` so the directory hierarchy is preserved while blocking accidental uploads of data or results:

```gitignore
# Ignore all data and output contents while preserving directory structure
data/*
!data/.gitkeep

output/*
!output/.gitkeep

# Common large data, binary, and environment artifacts
*.rds
*.rda
*.RData
*.h5
*.h5ad
*.parquet
*.tsv
*.csv
*.fastq*
*.bam
*.vcf*
.Rhistory
.DS_Store
__pycache__/
```

---

## 3. External Collaborator Sharing Policy

To prevent repository sprawl and clarify post-handoff responsibilities, external sharing follows a **Two-Tier Model**:

### Tier A: Cold Handoff / Archive *(Default for Completed Papers & Minor Revisions)*
Use this mode when Hide Lab’s primary analysis is complete and the collaborating lab's analyst is taking over revisions or downstream execution.

* **Packaging:**
  1. Ensure all scripts in `scripts/` run cleanly against the folder layout above and map to final manuscript figures in `README.md`.
  2. Stage the corresponding input data package on the lab R-drive (`/data/work/HideLab/...`) and transfer it via approved institutional channels (e.g., OneDrive / secure institutional transfer—never via GitHub).
  3. Either **transfer ownership** of the standalone repository to the collaborator's GitHub account/organization, or cut a tagged **GitHub Release archive** (`.tar.gz` / `.zip`) and set the `hidelab` repository to **Archived (Read-Only)**.
* **Support Boundary:**
  * Hide Lab provides a single **15–30 minute handoff walkthrough** to verify file locations and pipeline parameters.
  * Environment setup on external clusters, troubleshooting, and future manuscript revisions belong to the receiving lab.

### Tier B: Active Co-Development *(Pre-Submission Joint Projects)*
Use this mode only when both labs are actively writing code together prior to initial submission.

* **Access Scope:**
  * Add the external analyst as an **Outside Collaborator** with **Write** permission on that **single private repository only**.
  * Never grant `Admin` or `Maintain` permissions, and never add external collaborators as organization-level `Members`.
  * Enable branch protection on `main` (require pull requests before merging).
* **Transition Rule:**
  * Within **30 days** of paper submission or analytical handoff, downgrade external access to **Read** or convert the repository to **Tier A (Archived)**.

---

## 4. Access Control & Offboarding Checklist

### Organization Governance
* **Single Identity Rule:** Each lab member uses one verified GitHub account linked to their institutional email.
* **Role Separation:** Organization `Admin` access is restricted to the PI and Lab Infrastructure Lead; active lab personnel hold standard `Member` roles.

### Departing Member Offboarding Protocol
Before a lab member's final day, complete the following steps:

- [ ] **Repository Audit:** List all repositories created or maintained by the departing member in the lab handoff tracker.
- [ ] **Clean Code-Only Check:** Confirm no datasets, clinical metadata, or output files were committed to Git history (`git log --stat`).
- [ ] **Collaborator Handoffs:** Package and execute **Tier A** handoffs (standalone repo + OneDrive/R-drive data path + `README.md`) for any external collaborator projects.
- [ ] **Ownership Transfer:** Reassign primary maintainer responsibility for ongoing internal repos to the incoming project lead or Lab Infrastructure Lead.
- [ ] **Access Downgrade:** On the member's last day, revoke organization-wide `Member` status and re-add them strictly as a `Read`-only **Outside Collaborator** on any specific manuscript repositories where they remain active co-authors.