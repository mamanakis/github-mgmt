# GitHub Secrets Sync (Hub-and-Spoke)

A lightweight, serverless hub-and-spoke workflow for syncing shared GitHub Actions secrets (such as `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`) across multiple personal repositories—no paid GitHub Organization plan or local CLI tooling required.

## How It Works

1. **Hub:** This repository holds the master copies of your shared secrets in **Actions secrets** and your list of target repositories in an **Actions repository variable** (`TARGET_REPOS`)—keeping your Git history completely free of personal repo names and commit churn.
2. **Spoke Sync:** Manually triggering the **Sync Shared Secrets** workflow (`workflow_dispatch`) authenticates with a Fine-Grained Personal Access Token (`SYNC_PAT`) and pushes the secrets to every repository listed in `TARGET_REPOS` using the GitHub CLI (`gh secret set`).
3. **Report:** Each run outputs a pass/fail table to the Actions Job Summary and supports a `dry_run` mode.

## Setup

### 1. Fork or Copy This Repository
Fork, clone, or use this repository as a template under your own GitHub account.

### 2. Create a Fine-Grained PAT
1. Go to **GitHub Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Under **Repository access**, select **Only select repositories** (pick the repos you want to sync to) or **All repositories**.
3. Under **Repository permissions**, set **Secrets** to **Read and write** (leave all other permissions as *No access*).
4. Generate and copy the token.

### 3. Add Hub Secrets
In this repository, go to **Settings → Secrets and variables → Actions → Secrets** and add:

| Secret | Value |
| :--- | :--- |
| `SYNC_PAT` | The Fine-Grained PAT created in Step 2 |
| `DOCKERHUB_USERNAME` | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | A **Public Repo Read-only** Docker Hub Personal Access Token |

### 4. Configure Target Repositories
In the same **Settings → Secrets and variables → Actions** page, switch to the **Variables** tab and create a new repository variable:

* **Name:** `TARGET_REPOS`
* **Value:** One `owner/repo` per line (blank lines and `#` comments are ignored):

```text
# Repositories to receive shared Docker Hub credentials
your-username/repo-one
your-username/repo-two
```

*(Optional)* You can also update this variable from your terminal anytime using the GitHub CLI:
```bash
gh variable set TARGET_REPOS --body "$(cat <<'EOF'
your-username/repo-one
your-username/repo-two
EOF
)"
```

### 5. Run the Sync
1. Open the **Actions** tab → **Sync Shared Secrets** → **Run workflow**.
2. Check **dry_run** on your first run to verify `TARGET_REPOS` parses cleanly.
3. Run again with **dry_run** unchecked to push the secrets.

## Rotating Secrets
When a token expires or needs rotation, update the value once in this hub repository's **Actions secrets** and click **Run workflow**.

## Security Notes
- **Never commit plaintext secrets** to this repository.
- **Trigger restriction:** Keep this workflow restricted to `workflow_dispatch` so only users with write access can run it.
- **Public visibility:** Repository variables are not masked in workflow logs. If this hub repository is public, the target repository names printed in the Actions Job Summary are publicly visible. Keep the hub private if you do not want private repository names exposed.

## License
[MIT](LICENSE)
