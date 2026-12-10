# Pull Request Etiquette

Pull requests are the main collaboration point for this repository. A good PR should make the change easy to understand, easy to review, and safe to merge.

## Author Expectations

Before requesting review, the PR author should:

- Keep the PR focused on one purpose.
- Explain the motivation and expected behavior.
- Link the related issue, ticket, or discussion when one exists.
- List important implementation choices and tradeoffs.
- Call out breaking changes, migrations, deprecations, and security-sensitive changes.
- Update module README files, examples, and docs when behavior changes.
- Run relevant local checks.
- Mark the PR as draft if it is not ready for final review.
- Avoid mixing formatting-only changes with functional changes unless formatting is the purpose of the PR.

## Recommended PR Description

Use a clear description that answers:

- What changed?
- Why did it change?
- How was it validated?
- What should reviewers pay attention to?
- Does this affect compatibility, security, or release notes?

Suggested template:

```markdown
## Summary

- Summary bullet

## Validation

- [ ] `pre-commit run --all-files`
- [ ] Targeted Terraform validation completed
- [ ] Documentation updated

## Risk

- Compatibility:
- Security:
- Migration required:

## Reviewer Notes

- Reviewer note
```

The template can be adapted, but the information should not disappear.

## PR Size

Smaller PRs should be the default.

Recommended size targets:

- Documentation-only PRs can be reviewed quickly if they are focused.
- Terraform module changes should usually stay within one module plus its example and docs.
- Repository-wide refactors should be split into mechanical and behavioral changes when possible.
- Breaking changes should avoid unrelated cleanup.

If a PR becomes large, the author should explain why it could not be split.

## Review Expectations

Reviewers should look for:

- Correctness and expected Terraform behavior.
- Backward compatibility and migration impact.
- Azure security posture and least privilege.
- Clear variable types, defaults, validation, and descriptions.
- Sensitive outputs marked appropriately.
- Documentation and examples matching the implementation.
- Generated documentation kept current.
- Tests, validation, linting, and security scanning appropriate to the risk.
- Consistency with existing module patterns.

Review comments should be explicit about whether they are blocking.

Recommended labels in review comments:

- `blocking`: must be addressed before merge.
- `question`: needs clarification.
- `suggestion`: improvement, usually non-blocking.
- `nit`: small style or wording issue.
- `follow-up`: worth tracking separately.

## Approval Standards

A reviewer should approve when:

- They understand the change.
- Required checks have passed or failures are understood and documented.
- Blocking comments have been resolved.
- The change meets the repository standards.
- The risk is appropriate for the release path.

Recommended minimums:

- Low-risk changes: one maintainer approval.
- Medium-risk changes: one approval from a maintainer or knowledgeable reviewer.
- High-risk changes: two approvals, including a maintainer.
- Critical security, state, or release changes: maintainer approval plus security-focused review.

The team should decide which of these minimums are enforced by branch protection.

## Handling Feedback

Authors should:

- Respond to every blocking comment.
- Prefer code changes over long arguments when the requested change is reasonable.
- Ask for clarification when feedback is ambiguous.
- Explain when they disagree and propose an alternative.
- Re-request review after substantial updates.

Reviewers should:

- Avoid surprise scope expansion late in review.
- Consolidate related comments when possible.
- Distinguish personal preference from repository standard.
- Re-review promptly after requested changes are made.

## Draft Pull Requests

Use draft PRs for:

- Early design feedback.
- Work that spans multiple commits and is not ready to merge.
- Larger changes where maintainers should see direction before final polish.

Draft PRs should still include enough context for reviewers to understand the goal.

## Merge Readiness Checklist

A PR is ready to merge when:

- Required approvals are present.
- Required checks pass.
- Generated docs are current.
- Conversations are resolved.
- No unrelated changes are included.
- The final PR title is suitable for the squash commit.
- Release notes or migration notes are present when needed.

## AI-Assisted Contributions

AI-assisted code or documentation is allowed when the contributor remains accountable for the result.

Contributors should:

- Review generated content carefully before submitting.
- Validate commands, examples, and references.
- Avoid adding invented facts, unsupported policy, or untested Terraform behavior.
- Mention material AI assistance in the PR description when it helps reviewers understand the authorship or review risk.

AI assistance does not change the quality bar for correctness, security, maintainability, or documentation.
