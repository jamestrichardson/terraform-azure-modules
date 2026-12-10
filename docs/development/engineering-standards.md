# Engineering Standards

These standards describe the expected quality bar for Terraform modules, examples, documentation, security, testing, release management, and repository automation.

## Repository Shape

This repository separates reusable modules, runnable examples, and supporting documentation:

- `modules/`: reusable Terraform modules.
- `examples/`: complete examples aligned with modules.
- `docs/`: contributor, architecture, and development documentation.

Module and example naming should follow [Module Naming Convention](../module-naming.md).

## Module Standards

Each module should include:

- `main.tf`
- `variables.tf`
- `outputs.tf`
- `versions.tf`
- `README.md`

Optional files can be added when they improve clarity:

- `locals.tf` for meaningful derived values.
- `data.tf` for data sources.
- `providers.tf` only when provider configuration guidance is necessary.

Modules should:

- Focus on one Azure service responsibility or closely related resource group.
- Expose typed variables with useful descriptions.
- Use validation blocks for constrained inputs.
- Prefer secure defaults.
- Avoid broad permissions by default.
- Mark sensitive outputs as sensitive.
- Avoid leaking secrets through outputs, logs, examples, or generated docs.
- Keep resource names, tags, diagnostics, and identity behavior predictable.
- Use `for_each` for stable addressing when creating multiple named resources.
- Avoid needless dynamic blocks when explicit structure is clearer.
- Minimize replacement risk for existing consumers.

## Version Requirements

Each module should declare:

- Minimum Terraform version.
- Required provider source and version constraints.

Version constraints should be strict enough to avoid untested provider behavior but flexible enough to receive compatible fixes. Prefer pessimistic or bounded ranges when appropriate.

Example:

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = ">= 3.100, < 5.0"
    }
  }
}
```

The exact provider range should reflect what the module has been tested with.

## Variable Standards

Variables should:

- Have explicit types.
- Have clear descriptions.
- Use defaults only when the default is safe and broadly useful.
- Include validation for allowed values, naming constraints, size limits, and mutually exclusive settings where Terraform can express them.
- Avoid ambiguous names such as `config`, `settings`, or `name_prefix` unless the shape is documented clearly.

Prefer object variables when the input is naturally a single concept. Prefer separate variables when independent values are easier to review and validate.

## Output Standards

Outputs should:

- Return values consumers are likely to need.
- Avoid exposing secrets.
- Be marked `sensitive = true` when appropriate.
- Include descriptions.
- Use stable names that can survive module evolution.

Do not output entire resource objects unless there is a clear consumer need. Narrow outputs are easier to keep compatible.

## Example Standards

Each module should have a matching example under `examples/<module-name>/` unless the module is intentionally internal or abstract.

Examples should:

- Be runnable with standard Terraform commands.
- Demonstrate realistic wiring.
- Use placeholder values safely.
- Avoid real secrets, production IDs, and organization-specific values.
- Include a README explaining purpose and usage.
- Stay aligned with the module interface.

Examples are part of the contract. If an example no longer works, consumers will distrust the module.

## Documentation Standards

Documentation should be updated in the same PR as the behavior change.

Module README files should include:

- What the module creates.
- When to use it.
- A minimal usage example.
- Link to the matching example.
- Security or operational caveats when relevant.
- Terraform docs hook block for generated inputs and outputs.

Generated documentation is managed by `terraform_docs` through pre-commit. Do not manually edit generated sections except through source Terraform changes.

Repository-level documentation should be updated when:

- A new module or example is added.
- Naming or architecture conventions change.
- Development process changes.
- Branch, release, or review standards change.

## Formatting and Linting

Contributors should run:

```bash
pre-commit run --all-files
```

At minimum, Terraform changes should satisfy:

- `terraform fmt`
- `terraform validate`
- `terraform_docs`
- `tflint`
- `trivy`

The configured pre-commit hooks are the local source of truth for expected checks. CI should mirror those checks.

## Security Standards

Security should be reviewed as part of every module change.

Default posture:

- Least privilege.
- No plaintext secrets.
- No secret values in outputs unless explicitly sensitive and necessary.
- Private or restricted network exposure by default when practical.
- Diagnostic settings supported for production-facing resources when feasible.
- Managed identity preferred over static credentials when supported.
- Encryption enabled by default where the provider and service support it.
- Role assignments scoped narrowly.
- Secure transport required.

Security-sensitive changes include:

- Permissions and role assignments.
- Network access and firewall behavior.
- Identity and authentication changes.
- Secret handling.
- State or backend guidance.
- Public endpoint exposure.
- Encryption settings.
- Provider authentication behavior.

These changes should receive extra review.

## Compatibility Standards

Terraform modules are consumed by other repositories, so compatibility matters.

Treat these as breaking changes:

- Removing or renaming an input.
- Changing an input type incompatibly.
- Removing or renaming an output.
- Changing default behavior in a way that changes deployed infrastructure.
- Changing resource addressing in a way that forces replacement.
- Tightening validation in a way that rejects previously valid consumer configurations.
- Raising minimum Terraform or provider versions beyond what consumers reasonably use.

Breaking changes should include:

- Clear PR callout.
- Migration notes.
- Release note.
- Major version bump when versioning is formalized.

Prefer deprecation before removal when possible.

## Testing and Validation

Testing should scale with risk.

Recommended baseline:

- Run pre-commit checks for all changes.
- Run targeted `terraform validate` for affected modules and examples.
- Ensure examples initialize with backend disabled where possible.
- Review plan behavior manually for high-risk changes when a safe test environment is available.

Recommended future improvements:

- Add CI workflows that run pre-commit on pull requests.
- Add module-level validation matrix for changed modules.
- Add lightweight integration tests for high-value modules.
- Add scheduled security scans.
- Add documentation drift checks.

## Release and Versioning Standards

Use semantic versioning once module releases are formalized.

Version meaning:

- `MAJOR`: breaking changes.
- `MINOR`: backward-compatible features.
- `PATCH`: backward-compatible fixes, documentation corrections, or security hardening that does not break consumers.

Recommended tag format:

```text
v<major>.<minor>.<patch>
```

Example:

```text
v1.2.3
```

Release notes should include:

- Summary of changes.
- New modules or features.
- Fixes.
- Breaking changes.
- Migration notes.
- Security notes.

## Dependency Management

Dependency updates should be intentional.

Guidelines:

- Review Terraform and provider release notes for meaningful version bumps.
- Avoid combining dependency updates with unrelated feature changes.
- Let automation open dependency PRs if available.
- Treat major provider upgrades as high-risk changes.
- Confirm generated docs and lock files are updated when required.

## Secrets and Sensitive Data

Never commit:

- Credentials.
- API keys.
- Client secrets.
- Private keys.
- Real customer or production identifiers that should not be public.
- Terraform state files.
- Plan files containing sensitive values.

If a secret is committed, treat it as compromised:

1. Revoke or rotate it.
2. Remove it from the repository.
3. Document remediation in the appropriate private channel.
4. Review whether additional scanning or branch protection is needed.

## Deprecation Standards

When removing or replacing an interface:

- Mark it as deprecated first when practical.
- Document the replacement.
- Keep compatibility through at least one minor release cycle if releases are formalized.
- Provide migration guidance.
- Remove only in a major release or explicitly approved breaking change.

## Issue and Backlog Standards

Issues should be used for:

- Larger module changes.
- Bugs with unclear cause.
- Breaking changes.
- Cross-repository work.
- Follow-up items from PR review.
- Standards or architecture decisions.

Small documentation fixes and obvious corrections can go straight to PR.

## Tooling Standards

Preferred local workflow:

```bash
pre-commit install
pre-commit run --all-files
```

Preferred Terraform workflow for targeted validation:

```bash
terraform fmt -recursive
terraform init -backend=false
terraform validate
```

Run targeted commands from the module or example directory being changed when possible.

## Continuous Improvement

These standards should evolve as the repository matures.

Review them when:

- Contributors repeatedly ask the same process question.
- PR review reveals unclear expectations.
- CI catches a new class of issue manually.
- A release or incident exposes a gap.
- The team adds new module categories or consumer patterns.
