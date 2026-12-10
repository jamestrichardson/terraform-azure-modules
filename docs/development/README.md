# Development Standards

This section documents the development standards and working agreement for this repository. It is intended to be a practical draft that the team can review, comment on, and adjust before treating it as a committed team agreement.

These standards should help contributors understand how we prefer to work, how changes move from an idea to `main`, and what quality bar maintainers should expect before a module is released for reuse.

## Purpose

The goals of this section are to:

- Make implicit team expectations explicit.
- Keep pull requests consistent, reviewable, and safe to merge.
- Protect `main` while keeping day-to-day development lightweight.
- Encourage short feedback loops through pre-commit checks, automated validation, and focused reviews.
- Provide a shared baseline for module quality, documentation, security, and release practices.
- Give the team a starting point for discussion rather than a finished rulebook.

## Proposed Development Model

This repository should use a GitHub Flow style workflow:

1. `main` is the protected source of truth.
2. Contributors create short-lived branches from `main`.
3. Changes are proposed through pull requests.
4. Automated checks and human review happen before merge.
5. Merged changes are released through version tags when appropriate.

GitHub Flow fits this repository because Terraform modules benefit from small, incremental changes and fast review. Long-lived integration branches usually add overhead without much benefit unless the team is coordinating a larger migration or release train.

## Contents

| Document | Description |
|----------|-------------|
| [Local Development Workflow](./local-development.md) | Step-by-step local development, push, and pull request workflow |
| [Working Agreement](./working-agreement.md) | Shared team expectations for collaboration, ownership, quality, and decision making |
| [Branching Strategy](./branching-strategy.md) | Proposed branch model, naming convention, merge strategy, and release branch guidance |
| [Pull Request Etiquette](./pull-request-etiquette.md) | Expectations for PR authors, reviewers, approvals, and review conversations |
| [Branch Protection](./branch-protection.md) | Recommended branch protection rules for `main` and protected release branches |
| [Engineering Standards](./engineering-standards.md) | Terraform module, documentation, security, testing, versioning, and automation standards |

## Draft Status

Until this section is reviewed with the team, treat it as a proposed working agreement. When the team agrees on the standards, update this page with the decision date and any explicit exceptions.

Suggested acceptance path:

1. Open a pull request containing this documentation.
2. Ask the team to comment on expectations that feel too strict, too loose, unclear, or missing.
3. Resolve comments into explicit changes.
4. Merge the agreed version.
5. Revisit the agreement on a regular cadence, such as quarterly or after a major incident, release, or onboarding cycle.

## Open Decisions

The following items should be confirmed before the standards are considered final:

- Minimum number of required reviewers for normal changes.
- Whether high-risk changes require a second approval.
- Whether CODEOWNERS should be introduced.
- Whether signed commits are required or optional.
- Whether release tags are created manually or through automation.
- Which CI checks are required before merge.
- Whether squashed commits are the only allowed merge method.
