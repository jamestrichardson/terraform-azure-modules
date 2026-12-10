# Branching Strategy

This repository should use GitHub Flow as the default branching strategy. The model is simple: protect `main`, create short-lived branches, review changes through pull requests, and tag releases when module consumers need a stable version.

## Chosen Strategy

Use:

- `main` as the protected source of truth.
- Short-lived feature, fix, documentation, and maintenance branches.
- Pull requests for all changes to `main`.
- Squash merges by default.
- Semantic version tags for released module versions.

Avoid:

- Long-running `develop` branches.
- Permanent feature branches.
- GitFlow release branches for ordinary module work.
- Direct commits to `main`.

This keeps the repository easy to reason about. Module consumers can pin versions, while maintainers keep active development close to `main`.

## Branch Types

Use branch names that describe the kind of change and the affected area.

| Branch Type | Pattern | Example |
|-------------|---------|---------|
| Feature | `feature/<scope>-<summary>` | `feature/key-vault-private-endpoints` |
| Bug fix | `fix/<scope>-<summary>` | `fix/container-app-secret-output` |
| Documentation | `docs/<scope>-<summary>` | `docs/development-standards` |
| Maintenance | `chore/<scope>-<summary>` | `chore/pre-commit-update` |
| Refactor | `refactor/<scope>-<summary>` | `refactor/network-module-locals` |
| Security | `security/<scope>-<summary>` | `security/storage-account-tls-defaults` |

Guidelines:

- Use lowercase kebab-case.
- Keep the branch name short but descriptive.
- Include an issue number when useful, such as `fix/123-container-app-env`.
- Prefer one branch per pull request.

## Main Branch

`main` should always be:

- Protected.
- Buildable and valid.
- The source for new branches.
- The branch consumers can inspect to understand the current intended state.

Direct pushes to `main` should not be allowed except through an explicitly approved emergency process.

## Short-Lived Branches

Branches should be kept short-lived to reduce merge conflicts and review fatigue.

Recommended expectations:

- Rebase or merge from `main` regularly while working.
- Open a draft PR early for visibility when a change is larger than expected.
- Prefer smaller follow-up PRs over expanding scope.
- Delete branches after merge.

If a branch lives for more than a few days, the author should either open a draft PR or provide a brief status update in the relevant issue.

## Merge Strategy

Use squash merge by default.

Squash merging gives `main` a clean, review-oriented history where each pull request becomes one meaningful commit. This is usually more useful for a module repository than preserving every local checkpoint commit.

Recommended squash commit format:

```text
<type>(<scope>): <summary>
```

Examples:

```text
feat(key-vault): add diagnostic settings support
fix(container-app): mark secret output sensitive
docs(development): add branch protection standards
chore(pre-commit): update terraform hook versions
```

Types should generally follow:

- `feat`: additive user-facing or module-facing functionality.
- `fix`: bug fix or correction.
- `docs`: documentation-only change.
- `chore`: maintenance with no module behavior change.
- `refactor`: internal restructuring without behavior change.
- `test`: test-only change.
- `ci`: automation or workflow change.
- `security`: security hardening or remediation.

## Release Branches

Release branches should be rare. Prefer tags from `main`.

Use a release branch only when:

- A supported version needs a targeted hotfix.
- A release candidate needs stabilization while `main` continues moving.
- A downstream migration requires coordinated release timing.

Suggested pattern:

```text
release/v<major>.<minor>
```

Example:

```text
release/v1.4
```

Release branches should also be protected and should receive only narrowly scoped fixes.

## Hotfixes

For urgent fixes:

1. Create a branch from the affected release point or from `main`, depending on where the fix must land.
2. Keep the change minimal.
3. Open a pull request with clear risk and validation notes.
4. Require maintainer approval.
5. Tag a patch release after merge if consumers need a new pinned version.
6. Backport or forward-port the fix if more than one supported line is affected.

## Experimental Work

Experimental branches are fine for exploration, but they should not become shadow integration branches.

Recommended practice:

- Prefix experimental branches with `experiment/`.
- Open a draft PR if feedback is wanted.
- Do not require consumers to depend on experimental branches.
- Convert experiments into normal feature branches once the direction is chosen.

## When Not to Use GitHub Flow

GitHub Flow may need adjustment if the repository starts supporting multiple actively maintained major versions or tightly scheduled release trains. If that happens, the team should explicitly document:

- Which release branches are supported.
- How long support lasts.
- How fixes are backported.
- Who approves releases.
- How consumers are notified.
