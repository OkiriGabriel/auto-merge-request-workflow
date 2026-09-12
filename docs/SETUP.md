# Setup

Complete these steps once after you create a repository from this template.

## 1. Mark the repository as a template (optional)

If you want others to copy this repo, open **Settings → General → Template repository**.

## 2. Create the promotion branches

The default callers expect these branches:

- `test`
- `dev`
- `UAT`
- `main`

Create any that are missing before the first run.

## 3. Allow Actions to create pull requests

**Settings → Actions → General**

- Workflow permissions: **Read and write permissions**
- Enable **Allow GitHub Actions to create and approve pull requests**

## 4. Protect the target branches

**Settings → Branches**

Protect `dev` and `main` (or your target branches):

- Require a pull request before merging
- Require approvals if that matches your process
- Do not allow bypassing the protection unless you have a specific reason

## 5. Create GitHub Environments

**Settings → Environments**

| Environment | Used by | Suggested reviewers |
| --- | --- | --- |
| `development` | Promote test to dev | Dev leads |
| `production` | Promote UAT to production | Release owners |

Add required reviewers on each environment. The workflow pauses there until someone approves the run.

## 6. Optional personal access token

Add a repository secret named `PAT_TOKEN` only if a newly opened pull request must trigger other workflows. GitHub's default `GITHUB_TOKEN` does not start further workflows from events it creates.

The token needs `contents:write` and `pull-requests:write` on the repository.

## 7. Confirm labels can be created

The workflow creates `deployment`, `development`, and `production` labels if they do not exist. No extra setup is required unless your organization restricts label creation.
