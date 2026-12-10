# Local Development Workflow

This guide describes the expected workflow for developing locally, pushing a branch, and opening a pull request against `main`.

Use this flow for normal Decion source code and module repository changes unless a repository-specific guide says otherwise.

## Workflow Summary

1. Start from the latest `main`.
2. Create a short-lived branch.
3. Make a focused change locally.
4. Run the relevant checks.
5. Commit with a clear message.
6. Push the branch.
7. Open a pull request against `main`.
8. Respond to review feedback.
9. Merge after approval and passing checks.
10. Delete the branch after merge.

## 1. Get the Repository Locally

Clone the repository if you do not already have it:

```bash
git clone <repository-url>
cd <repository-directory>
```

If the repository is already cloned, move into it:

```bash
cd <repository-directory>
```

Confirm the remote points to the expected GitHub repository:

```bash
git remote -v
```

## 2. Start from `main`

Before creating a branch, update local `main`:

```bash
git switch main
git pull --ff-only origin main
```

If the repository uses a fork model, keep an `upstream` remote for the shared repository and use:

```bash
git switch main
git pull --ff-only upstream main
```

## 3. Create a Working Branch

Create a branch from the updated `main`:

```bash
git switch -c <branch-type>/<scope>-<summary>
```

Examples:

```bash
git switch -c feature/api-health-check
git switch -c fix/container-app-env-vars
git switch -c docs/development-workflow
git switch -c chore/pre-commit-update
```

Use the branch naming guidance in [Branching Strategy](./branching-strategy.md).

## 4. Set Up Local Tooling

Install project prerequisites before making changes.

For this Terraform module repository, see [Contributing](../../CONTRIBUTING.md) for required tools:

- Terraform
- terraform-docs
- tflint
- trivy
- pre-commit

Install pre-commit hooks:

```bash
pre-commit install
```

For application source code repositories, use the repository's own setup commands. Common examples include:

```bash
npm install
pip install -r requirements.txt
docker compose up -d
```

The repository README should be the source of truth for application-specific setup.

## 5. Make a Focused Change

Keep the branch focused on one purpose.

Good examples:

- Add one module and its matching example.
- Fix one bug in an existing module.
- Update one development standard.
- Add one API behavior with its tests.

Avoid combining unrelated work, such as a feature change, dependency upgrade, formatting sweep, and documentation rewrite in the same PR.

## 6. Validate Locally

Run checks before pushing.

For this Terraform module repository:

```bash
pre-commit run --all-files
```

For targeted Terraform validation, run commands from the affected module or example directory:

```bash
terraform init -backend=false
terraform validate
```

For application source code repositories, run the checks the repository expects. Common examples include:

```bash
npm test
npm run lint
python -m pytest
docker compose config
```

If a check cannot be run locally, call that out in the PR description and explain why.

## 7. Review the Local Diff

Before committing, review what changed:

```bash
git status
git diff
```

Look for:

- Unrelated file changes.
- Generated files that should or should not be committed.
- Secrets or local-only values.
- Debug logging.
- Temporary comments.
- Formatting-only changes mixed with behavior changes.

## 8. Commit the Change

Stage only the files that belong to the change:

```bash
git add <paths>
```

Commit with a clear message:

```bash
git commit -m "<type>(<scope>): <summary>"
```

Examples:

```bash
git commit -m "feat(api): add health check endpoint"
git commit -m "fix(container-app): preserve environment variables"
git commit -m "docs(development): add local workflow guide"
```

See [Branching Strategy](./branching-strategy.md) for commit type guidance.

## 9. Push the Branch

Push the branch to the remote:

```bash
git push -u origin <branch-name>
```

If using a fork model, push to your fork:

```bash
git push -u origin <branch-name>
```

Then open a pull request from your branch into the shared repository's `main` branch.

## 10. Open the Pull Request

Open the PR against `main`.

The PR should include:

- Summary of the change.
- Why the change is needed.
- Validation performed.
- Risks, compatibility concerns, or migration notes.
- Screenshots or logs when helpful.
- Clear callouts for security-sensitive behavior.

Use [Pull Request Etiquette](./pull-request-etiquette.md) as the review standard.

## 11. Keep the PR Current

If `main` changes while your PR is open, update your branch:

```bash
git fetch origin
git rebase origin/main
```

If the repository or team prefers merge commits for branch updates, use:

```bash
git fetch origin
git merge origin/main
```

After resolving conflicts and rerunning checks, push the update:

```bash
git push
```

If you rebased a branch that is already pushed, use:

```bash
git push --force-with-lease
```

Use force push carefully. Do not overwrite someone else's work.

## 12. Respond to Review

When reviewers comment:

- Answer questions directly.
- Make requested changes when they are reasonable.
- Explain tradeoffs when you disagree.
- Push follow-up commits to the same branch.
- Re-run checks after material changes.
- Re-request review when ready.

Resolve conversations only when the comment has been addressed or the reviewer agrees it is no longer needed.

## 13. Merge and Clean Up

After approval and passing checks, merge using the repository's approved merge method. The proposed default is squash merge.

After merge:

```bash
git switch main
git pull --ff-only origin main
git branch -d <branch-name>
```

Delete the remote branch if GitHub did not already delete it:

```bash
git push origin --delete <branch-name>
```

## Common Recovery Commands

Discard changes to one file only when you are sure they are not needed:

```bash
git restore <path>
```

Unstage a file without discarding edits:

```bash
git restore --staged <path>
```

See recent commits:

```bash
git log --oneline --decorate -n 10
```

See changes on your branch compared to `main`:

```bash
git diff origin/main...HEAD
```

## Local Development Checklist

Before opening a PR:

- Branch was created from the latest `main`.
- Change is focused.
- Local checks were run.
- Documentation was updated.
- Generated files are intentional.
- No secrets or local-only values are included.
- PR description explains validation and risk.
- PR targets `main`.
