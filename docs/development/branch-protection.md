# Branch Protection

Branch protection keeps important branches stable and makes the team agreement enforceable. These recommendations assume `main` is the default branch and source of truth.

## Protected Branches

Protect:

- `main`
- Any active `release/*` branch
- Any branch used for published release automation

Do not protect short-lived feature branches unless there is a specific compliance or release need.

## Recommended Rules for `main`

The following rules should be enabled for `main`.

| Rule | Recommendation | Reason |
|------|----------------|--------|
| Require pull request before merge | Enabled | Ensures changes are reviewed and discussed |
| Required approvals | At least 1 | Prevents unreviewed changes entering `main` |
| Extra approval for high-risk changes | Team process or CODEOWNERS | Adds scrutiny for breaking, security, and state-sensitive changes |
| Dismiss stale approvals | Enabled | Ensures approval still applies after code changes |
| Require review from Code Owners | Enabled if CODEOWNERS exists | Routes changes to owners without relying on memory |
| Require conversation resolution | Enabled | Prevents unresolved review threads from being bypassed |
| Require status checks | Enabled | Ensures automated validation passes before merge |
| Require branches to be up to date | Preferred for required checks | Reduces surprise breakage after merge |
| Require linear history | Enabled if using squash/rebase merges | Keeps history readable |
| Restrict force pushes | Enabled | Protects shared history |
| Restrict deletions | Enabled | Prevents accidental branch removal |
| Include administrators | Preferred | Keeps emergency exceptions visible and intentional |

## Required Status Checks

At minimum, required checks should cover:

- File hygiene checks.
- Terraform formatting.
- Terraform validation.
- Terraform documentation generation.
- Terraform linting.
- Security scanning.

For this repository, required checks should align with the configured pre-commit hooks:

- `trailing-whitespace`
- `end-of-file-fixer`
- `check-merge-conflict`
- `check-yaml`
- `check-json`
- `mixed-line-ending`
- `terraform_fmt`
- `terraform_validate`
- `terraform_docs`
- `terraform_tflint`
- `terraform_trivy`
- `terraform_providers_lock`

If CI does not yet expose each hook as an individual status check, the team can require a single aggregate pre-commit or CI validation job first and split checks later.

## Merge Methods

Recommended repository setting:

- Allow squash merge.
- Disable merge commits unless the team has a specific need for them.
- Disable rebase merge unless maintainers prefer it and contributors understand the history implications.

Squash merge should be the default because each PR becomes one clear unit of change on `main`.

## CODEOWNERS

CODEOWNERS is recommended once module ownership is clear.

Potential ownership patterns:

- Repository-wide maintainers for global standards and CI.
- Module-specific owners for `modules/<name>/`.
- Example owners matching module owners for `examples/<name>/`.
- Security reviewers for authentication, authorization, network exposure, secrets, and state-handling patterns.

CODEOWNERS should be kept accurate. Stale ownership creates bottlenecks and false confidence.

## Administrative Bypass

Administrative bypass should be rare and documented.

Acceptable reasons may include:

- Production-impacting emergency fix.
- CI outage where the change has been validated another way.
- Security remediation that should not wait for normal process.

When bypassing protection, document:

- Why bypass was necessary.
- Which checks or reviews were skipped.
- How the change was validated.
- Whether follow-up review or cleanup is required.

## Release Branch Protection

If release branches are used, protect them with rules similar to `main`, plus tighter scope:

- Only maintainers can merge.
- Only hotfix, release note, or release automation changes are allowed.
- Required checks must pass.
- Backports must reference the original fix or issue.

Release branches should not become long-running development branches.

## Signed Commits

Signed commits are a team decision.

Recommended draft position:

- Do not require signed commits initially unless organization policy requires them.
- Revisit this if the repository becomes a formal release source for many downstream consumers.
- If required, document setup instructions for GPG, SSH signing, or organization-supported signing.

## Dependabot and Automation

Automation can open branches and PRs, but it should still pass through the same checks as human-authored changes.

Recommended expectations:

- Dependency update PRs require CI.
- Major version updates require human review.
- Security updates can be expedited but should still be reviewed.
- Automation tokens should use least privilege.
