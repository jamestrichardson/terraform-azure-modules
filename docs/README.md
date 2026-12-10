# Documentation

This directory contains additional documentation for the Terraform modules in this repository.

## Contents

| Document | Description |
|----------|-------------|
| `development/` | Local development workflow, standards, working agreement, branching, PR, and branch protection guidance |
| `module-naming.md` | Naming convention for modules and examples |
| `repository-architecture.md` | Repository layout, module lifecycle, and discoverability rules |

## Auto-generated Docs

Module documentation is auto-generated from the Terraform source using [`terraform-docs`](https://terraform-docs.io/) via the [`terraform_docs`](https://github.com/antonbabenko/pre-commit-terraform?tab=readme-ov-file#terraform_docs) pre-commit hook. Each module's `README.md` contains a `<!-- BEGINNING OF PRE-COMMIT-TERRAFORM DOCS HOOK -->` / `<!-- END OF PRE-COMMIT-TERRAFORM DOCS HOOK -->` block that is updated automatically on commit.
