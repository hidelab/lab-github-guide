# Hide Lab Analysis and External Collaborator Repository Standard

This document sets out how we structure, maintain and share analysis repositories in the `hidelab` GitHub organization. The aims are reproducible analyses, no DUA/PHI data ever reaching GitHub, and clear ownership when projects are handed off or lab members leave.

---

## 1. Principles

1. One project per repository. Each manuscript, sub-project or collaborator deliverable gets its own repository, named `hidelab/<LeadAuthor>_<Topic>_<Year>` (e.g. `Adewale-Castanho_Centanrian_2026`). Don't bundle unrelated projects into one repository.
2. Code only. Repositories hold source code, environment files and configuration templates. Never commit raw data, processed matrices, clinical or phenotype tables, intermediate objects (`.rds`, `.h5ad`, `.parquet`), or generated figures and tables.
3. Keep the folder structure. Repositories still contain `data/` and `output/` folders, kept in place with `.gitkeep` files and `.gitignore` rules, so scripts run without missing-directory errors.
4. Handoffs are a snapshot. When a collaborating lab's analyst takes over, we give them a self-contained copy of the code plus the data package. We don't take on open-ended maintenance after that.

---

## 2. Directory layout

Every analysis repository, internal or shared, follows this layout:

```text
<LeadAuthor>_<Topic>_<Year>/
├── README.md                  # Project overview, expected data layout, how to run
├── .gitignore                 # Ignores everything in data/ and output/ except .gitkeep
├── environment.yml            # Conda/Mamba environment (or renv.lock / Dockerfile)
├── config/
│   ├── paths.example.yaml     # Template with placeholder paths (committed)
│   └── paths.yaml             # Real local paths (ignored, never committed)
├── scripts/                   # Numbered or modular analysis scripts (01_preprocess.R, etc.)
│   └── utils/                 # Helper functions
├── data/
│   └── .gitkeep
└── output/
    └── .gitkeep
```

### Paths and the README

Real file locations (R-drive, OneDrive, cluster paths) go only in `config/paths.yaml`, which is ignored by Git. Each user creates it from `paths.example.yaml`. The README describes what files the pipeline expects and where they sit relative to `data/`, but it does not list our internal server or drive paths. Those paths are shared with collaborators separately, as part of the data handoff.

### Required `.gitignore` rules

These rules keep the folder structure in Git while blocking data and results:

```gitignore
# Keep data/ and output/ folders, ignore their contents
data/*
!data/.gitkeep

output/*
!output/.gitkeep

# Local path configuration
config/paths.yaml

# Data, binary and environment files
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

## 3. Sharing with external collaborators

External sharing uses one of two tiers.

### Tier A: Handoff and archive (default for completed papers and minor revisions)

Use this when our analysis is done and the collaborating lab's analyst is taking over revisions or downstream work.

Packaging:

1. Check that every script in `scripts/` runs cleanly against the layout above, and that the README maps scripts to the final manuscript figures.
2. Stage the input data package on the lab R-drive and send it through an approved institutional channel (OneDrive or secure institutional transfer). Data never goes through GitHub. Send the actual file locations with the data, not in the repository.
3. Cut a tagged GitHub Release (`.tar.gz` / `.zip`) and give it to the collaborator. They should clone or import the code into a repository of their own rather than fork ours.
4. Set the `hidelab` repository to Archived (read-only). The lab keeps the repository and its full history.

Transferring ownership of the repository to the collaborator is an exception, not the default. It hands over the full history and leaves the lab without its own copy, so it needs PI approval.

Support:

- We offer one 15 to 30 minute walkthrough to confirm file locations and pipeline parameters.
- Setting up environments on the other lab's cluster, troubleshooting, and later manuscript revisions are the receiving lab's responsibility.

### Tier B: Active co-development (joint projects before submission)

Use this only when both labs are writing code together before first submission.

Access:

- Add the external analyst as an Outside Collaborator with Write permission on that one private repository.
- Never give external collaborators Admin or Maintain permission, and never add them as organization Members.
- Turn on branch protection for `main` (pull request required before merging). On private repositories this needs the organization to be on GitHub Team, which academic organizations can get free through GitHub Education. Outside collaborators on private repositories may also count toward paid seats, so check with the Lab Infrastructure Lead before adding people.
- Collaborators should clone the repository, not fork it. GitHub deletes a user's private forks when their access to the parent repository is removed, so any work kept only in a fork would be lost.

Transition:

- Within 30 days of submission or handoff, downgrade external access to Read or move the project to Tier A.

---

## 4. Access control and offboarding

### Organization rules

- Each lab member uses one personal GitHub account, with their institutional email added as a verified address. Because the account isn't tied to the institutional email, it keeps working after someone leaves.
- Two-factor authentication is required for everyone in the organization.
- Organization Admin is limited to the PI and the Lab Infrastructure Lead. Everyone else in the lab holds the Member role.

### Offboarding a departing member

Complete these before the member's last day:

- [ ] Repository audit: list every repository the member created or maintains in the lab handoff tracker.
- [ ] Code-only check: confirm no data, clinical metadata or output files were ever committed (`git log --stat`).
- [ ] Collaborator handoffs: run Tier A handoffs (release archive, data transfer, README) for any external collaborator projects.
- [ ] Ownership: reassign maintainer responsibility for ongoing internal repositories to the incoming project lead or the Lab Infrastructure Lead.
- [ ] Access: on the last day, remove the member from the organization and re-add them as a Read-only Outside Collaborator only on manuscript repositories where they remain a co-author.
