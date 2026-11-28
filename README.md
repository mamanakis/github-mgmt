# GitHub Secrets Sync (Hub-and-Spoke)

A lightweight, serverless hub-and-spoke workflow for syncing shared GitHub Actions secrets (such as `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`) across multiple personal repositories—no paid GitHub Organization plan or local CLI tooling required.

## How It Works

1. **Hub:** This repository holds the master copies of your shared secrets in **Settings → Secrets and variables → Actions** and a plain list of target repositories in `repos.txt`.
2. **Spoke Sync:** Manually triggering the **Sync Shared Secrets** workflow (`workflow_dispatch`) authenticates with a Fine-Grained Personal Access Token (`SYNC_PAT`) and pushes the secrets to every repository listed in `repos.txt` using the GitHub CLI (`gh secret set`).
3. **Report:** Each run outputs a pass/fail table to the Actions Job Summary and supports a `dry_run` mode.

## Setup

### 1. Fork or Copy This Repository
Clone, fork, or use this repository as a template under your own GitHub account.

### 2. Create a Fine-Grained PAT
1. Go to **GitHub Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Under **Repository access**, select **Only select repositories** (pick the repos you want to sync to) or **All repositories**.
3. Under **Repository permissions**, set **Secrets** to **Read and write** (leave all other permissions as *No access*).
4. Generate and copy the token.

### 3. Add Hub Secrets
In this repository, go to **Settings → Secrets and variables → Actions** and add:

| Secret | Value |
| :--- | :--- |
| `SYNC_PAT` | The Fine-Grained PAT created in Step 2 |
| `DOCKERHUB_USERNAME` | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | A **Public Repo Read-only** Docker Hub Personal Access Token |

### 4. Configure Target Repositories
Edit `repos.txt` with one `owner/repo` per line (blank lines and `#` comments are ignored):

```text
# Repositories to receive shared Docker Hub credentials
your-username/repo-one
your-username/repo-two
