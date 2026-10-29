# lab-github-guide
Guide for lab members to be able to use github

## Why we use GitHub

All lab code lives in the lab's GitHub organization so that analyses are reproducible, reviewable, and survive people leaving. If it isn't on GitHub, assume it will be lost.

What belongs on GitHub:

- Analysis scripts, notebooks, and pipelines (R, Python, shell, Snakemake/Nextflow)
- Environment files (`requirements.txt`, `environment.yml`, `renv.lock`)
- Documentation, protocols written as Markdown, and small config files
- Figure-generating code (not the figures themselves, unless small and final)

What does **not** belong on GitHub: patient data or anything containing PHI, raw sequencing or imaging files, large intermediate outputs, and credentials. See *Data, PHI and security rules* below.

## One-time setup

Everyone does these steps once, in their first week. Budget about 30 minutes.

1. **Create a GitHub account** at github.com. Use a professional username; you can add your BIDMC/Harvard email as a secondary address.
2. **Turn on two-factor authentication** (Settings → Password and authentication). GitHub requires it for organization members.
3. **Ask to be added to the lab organization.** Send your username to the lab's GitHub admin; you'll get an email invite to accept.
4. **Install Git.**
    - macOS: run `xcode-select --install` in Terminal, or `brew install git`
    - Windows: install Git for Windows from git-scm.com (includes Git Bash)
    - Linux / cluster: usually preinstalled; check with `git --version`
5. **Tell Git who you are** (use the same email as your GitHub account):

    ```bash
    git config --global user.name "Your Name"
    git config --global user.email "you@example.com"
    git config --global init.defaultBranch main
    ```

6. **Set up authentication with an SSH key** so you don't type passwords. Do this on every machine you use, including the cluster:

    ```bash
    ssh-keygen -t ed25519 -C "you@example.com"
    cat ~/.ssh/id_ed25519.pub
    ```

    Copy the printed line into GitHub → Settings → SSH and GPG keys → New SSH key. Test it with `ssh -T git@github.com`.

7. **Optional but recommended:** install GitHub Desktop or use the Git panel in VS Code / RStudio if you prefer a graphical interface. The concepts below are the same either way.

## Core concepts

Git is the tool on your computer that tracks changes; GitHub is the website that hosts a shared copy. Ten terms cover almost everything you'll do.

| Term | What it means |
| --- | --- |
| Repository (repo) | A project folder whose full history Git tracks. One repo per project or paper. |
| Clone | Download a copy of a repo from GitHub to your machine. |
| Commit | A saved snapshot of your changes, with a message explaining why. |
| Branch | A parallel line of work. `main` is the stable version; you work on your own branch. |
| Push | Send your local commits up to GitHub. |
| Pull | Bring other people's commits from GitHub down to your machine. |
| Pull request (PR) | A request to merge your branch into `main`, where others can review it. |
| Merge | Combine one branch's changes into another. |
| Merge conflict | Two people changed the same lines; Git asks you to pick the right version. |
| `.gitignore` | A file listing paths Git should never track (data, outputs, secrets). |

## Daily workflow

The rule: never work directly on `main`. Pull, branch, commit small, push, open a pull request.

```mermaid
flowchart LR
    A[Pull latest main] --> B[Create a branch]
    B --> C[Commit changes]
    C --> D[Push the branch]
    D --> E[Open a pull request]
    E --> F[Lab member reviews]
    F -- changes requested --> C
    F -- approved --> G[Merge into main]
    G -. next task .-> A
```

Review feedback loops back to more commits on the same branch; only approved work is merged into `main`.

**Start a project (once per repo)**

```bash
git clone git@github.com:<lab-org>/<repo-name>.git
cd <repo-name>
```

1. Get the latest version of `main`:

    ```bash
    git switch main
    git pull
    ```

2. Create a branch for the task:

    ```bash
    git switch -c yourname/short-description
    ```

3. Work, then check what changed: `git status` and `git diff`.
4. Stage and commit in small, meaningful pieces:

    ```bash
    git add path/to/file.py
    git commit -m "Add batch correction step to QC script"
    ```

5. Push your branch to GitHub (the first push sets the upstream):

    ```bash
    git push -u origin yourname/short-description
    ```

6. On GitHub, open a pull request into `main`, request a reviewer, and address comments by pushing more commits to the same branch.
7. After approval, merge on GitHub, then delete the branch and update locally:

    ```bash
    git switch main
    git pull
    git branch -d yourname/short-description
    ```

Commit at least once at the end of every working day, and push, so your work is backed up.

## Lab conventions

Consistent names and structure let anyone in the lab pick up anyone else's project.

| Item | Convention | Example |
| --- | --- | --- |
| Repo name | lowercase, hyphens, project-first | `sepsis-rnaseq-2026` |
| Visibility | Private by default; public only when a paper is submitted and the PI approves | — |
| Branch name | `yourname/what-it-does` | `giulia/add-matrix` |
| Commit message | Imperative, says what and why | `Adding the similarity matrix to the UI` |
| Default branch | `main`, protected (changes only via pull request) | — |

**Every repo needs a README** at the top level covering: what the project is, who owns it, how to set up the environment, how to run the analysis, and where the data lives (a path on the secure server, never the data itself).

**<ins>Suggested</ins> folder layout (this is a guide and not a mandate, for instance you can use output instead of results if it makes more sense to you but the results of this may not go on github and hence include it in .gitignore)**

```
project-name/
├── README.md
├── .gitignore
├── environment.yml      # or requirements.txt / renv.lock
├── scripts/             # analysis code
├── notebooks/           # exploratory work
├── config/              # parameters, paths (no secrets)
├── docs/                # methods notes
├── data/                # ignored by git
└── results/             # ignored by git
```

For Jupyter notebooks, clear outputs before committing (they can contain data previews).

## Data, PHI and security rules

GitHub is not an approved place for protected health information. These rules apply to every repo, private or public.

**Never commit:**

- Any PHI or patient-level data: names, MRNs, dates of birth, dates of service, addresses, or any of the 18 HIPAA identifiers, even in a "test" file, a notebook output, or a log
- Raw or processed data files (`.csv`, `.xlsx`, `.rds`, `.h5ad`, FASTQ, BAM, DICOM, etc.)
- Passwords, API keys, tokens, database connection strings, or `.env` files
- Files over ~50 MB (GitHub rejects files over 100 MB)

**Start every repo with a `.gitignore`** that blocks data and secrets, for <ins>example</ins>:

```
data/
results/
*.csv
*.xlsx
*.rds
*.h5ad
*.fastq*
*.bam
.env
.ipynb_checkpoints/
.DS_Store
```

## Collaboration: pull requests, review, issues

Every change to `main` goes through a pull request reviewed by at least one other lab member.

**Issues** are the lab's to-do list for code. Open one for bugs, feature ideas, or analysis questions, assign an owner, and use labels such as `bug`, `enhancement`, and `question`.

## Troubleshooting

Most problems have a quick fix; when unsure, ask before running anything with `--force` or `reset --hard`.

| Problem | What to do |
| --- | --- |
| `Permission denied (publickey)` | Your SSH key isn't on GitHub for this machine. Redo setup step 6 of one time setup and test with `ssh -T git@github.com`. |
| Push rejected: "updates were rejected" | Someone pushed first. Run `git pull`, resolve any conflicts, then push again. |
| Merge conflict | Open the file, find the `<<<<<<<`, `=======`, `>>>>>>>` markers, keep the right lines, delete the markers, then `git add` the file and `git commit`. |
| Committed to `main` by accident (not pushed) | `git switch -c yourname/new-branch` to keep the work, then `git switch main` and `git reset --hard origin/main`. |
| Wrong last commit message (not pushed) | `git commit --amend -m "Better message"` |
| File too large to push | Remove it, add it to `.gitignore`. |

## Cheat sheet

| Command | What it does |
| --- | --- |
| `git clone <url>` | Copy a repo to your machine |
| `git status` | See what's changed and what's staged |
| `git diff` | See line-by-line changes |
| `git switch main` | Move to the main branch |
| `git pull` | Get the latest changes from GitHub |
| `git switch -c <branch>` | Create and move to a new branch |
| `git add <file>` | Stage a file for the next commit |
| `git commit -m "msg"` | Save a snapshot |
| `git push -u origin <branch>` | Push a new branch to GitHub |
| `git log --oneline --graph` | View history compactly |
| `git branch -d <branch>` | Delete a merged branch |
