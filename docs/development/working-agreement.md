# Working Agreement

This working agreement describes how contributors and maintainers should collaborate in this repository. It is intentionally written as a team standard, not as tooling configuration. Some expectations may later be enforced through branch protection, CI, CODEOWNERS, or release automation.

## Principles

- Keep `main` releasable.
- Prefer small, focused changes over large mixed-purpose pull requests.
- Optimize for clarity in code, documentation, review comments, and decisions.
- Treat documentation as part of the deliverable.
- Design modules for safe reuse by other teams, not only for the first consumer.
- Favor secure defaults and least privilege.
- Preserve backward compatibility unless a breaking change is intentional, reviewed, and clearly documented.
- Use automation to catch repeatable issues and human review to evaluate design, risk, and maintainability.

## Team Expectations

Contributors agree to:

- Start work from the latest `main`.
- Use a short-lived branch for each focused change.
- Run relevant local checks before requesting review.
- Keep generated documentation current.
- Explain why a change is needed, not only what files changed.
- Call out breaking changes, security-sensitive changes, and migration steps clearly.
- Respond to review feedback in good faith.
- Avoid force-pushing over active review history unless the reviewer has enough context to continue.

Reviewers agree to:

- Review the intent, design, safety, tests, and documentation.
- Separate blocking issues from preferences.
- Explain why a requested change matters.
- Be timely, or say when they cannot review.
- Approve only when they are comfortable with the change entering `main`.
- Use follow-up issues for non-blocking improvements that should not delay the current PR.

Maintainers agree to:

- Keep repository standards visible and current.
- Maintain branch protection and CI rules that reflect the team agreement.
- Resolve disagreements by clarifying tradeoffs and documenting final decisions.
- Avoid merging around unresolved material risks.
- Help new contributors understand expected patterns.

## Definition of Ready

A change is ready for implementation when:

- The problem or goal is understood.
- The intended module, example, or documentation area is known.
- Any compatibility risk is identified.
- Acceptance criteria are clear enough for review.
- Required design discussion has happened for broad or breaking changes.

For small improvements, an issue is not required if the pull request explains the motivation clearly.

## Definition of Done

A change is done when:

- Terraform code is formatted.
- Terraform validation, linting, security scanning, and documentation generation have passed where applicable.
- Module README files and examples are updated.
- Inputs, outputs, and defaults are documented.
- Backward compatibility has been preserved or the breaking change is explicitly documented.
- Security-sensitive behavior has been reviewed.
- The pull request has the required approvals.
- All required conversations are resolved.
- The final commit history is understandable.

## Decision Making

The team should prefer lightweight decisions for reversible changes and more deliberate review for changes that affect consumers.

Use pull request discussion for ordinary implementation choices. Use a dedicated issue, design note, or architecture decision record for decisions that:

- Change module interfaces broadly.
- Introduce a new repository-wide pattern.
- Change release, versioning, or branch strategy.
- Affect security posture.
- Require consumers to migrate.

When the team disagrees, document the options, tradeoffs, decision, and reason. The goal is not to make every choice permanent; it is to leave enough context for future maintainers.

## Communication Norms

- Prefer public repository discussions over private side conversations when the decision affects the repository.
- Summarize important offline decisions in the relevant issue or pull request.
- Use direct, respectful language in review.
- Ask clarifying questions before assuming intent.
- Label urgent production or security issues clearly.
- Keep review comments focused on the change under review.

## Ownership

Ownership should be explicit enough that every change has a responsible reviewer, while still allowing the whole team to improve shared modules.

Recommended ownership model:

- Repository maintainers own branch protection, release standards, and repository-wide patterns.
- Module owners or subject matter experts review changes to modules they know well.
- Security-sensitive changes receive review from someone familiar with Azure security and least-privilege design.
- Documentation changes can be reviewed by any maintainer, unless they change agreed process or policy.

If CODEOWNERS is introduced, it should route reviews without becoming a bottleneck.

## Risk Levels

Use risk level to decide how much review and validation a change needs.

| Risk Level | Examples | Expected Handling |
|------------|----------|-------------------|
| Low | Documentation edits, typo fixes, README links, non-functional examples | One review or maintainer merge after checks |
| Medium | New variables, new outputs, additive module resources, example updates | Standard review, automated checks, docs updated |
| High | Breaking input/output changes, resource replacement risk, permission changes, network exposure changes | Extra scrutiny, migration notes, second approval recommended |
| Critical | Secret handling, provider authentication, state handling, broadly consumed release change | Security review, explicit maintainer approval, release plan |

## Exceptions

Exceptions are allowed, but they should be visible. If the team bypasses a standard, the pull request should explain:

- Which standard is being bypassed.
- Why the exception is necessary.
- What risk is accepted.
- Whether follow-up work is required.

Emergency fixes should still receive post-merge review and cleanup if normal review was shortened.
