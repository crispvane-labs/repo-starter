# Crispvane Labs — Project Starter

A reusable Zero-PII repository template for independent open-source, software engineering, and educational projects hosted under **Crispvane Labs** (`crispvane-labs`).

## Quick Local Bootstrap

Run the bootstrap script once immediately after creating or cloning a repository from this template:

```bash
./scripts/setup-zero-pii-git.sh
```

To configure your own GitHub privacy email instead of the default neutral contributor address, pass `GITHUB_NOREPLY_EMAIL`:

```bash
GITHUB_NOREPLY_EMAIL="12345678+yourhandle@users.noreply.github.com" ./scripts/setup-zero-pii-git.sh
```

This sets `core.hooksPath` to `.githooks` (activating [pre-commit](.githooks/pre-commit)) and configures a Zero-PII `@users.noreply.github.com` local commit identity so personal emails, home directory paths, secrets, and files `>= 50 MiB` are blocked before committing.

## Choosing a Licence

- **Default (`MIT`):** [LICENSE](LICENSE) provides the verbatim SPDX `MIT` licence (`Copyright (c) 2026 Crispvane Labs Contributors`). Keep `LICENSE` unchanged and delete `LICENSE-APACHE` for MIT-licensed repositories.
- **Alternative (`Apache-2.0`):** For repositories where explicit patent-grant and patent-retaliation clauses are preferred, replace `LICENSE` with [LICENSE-APACHE](LICENSE-APACHE) (`mv LICENSE-APACHE LICENSE`).

## Organization Governance & Security

Repositories created inside `crispvane-labs` automatically inherit the organization-wide community health defaults from `crispvane-labs/.github`:

- **Contributing, IP Provenance & Minor-Contributor Safeguards:** Governed by `crispvane-labs/.github/CONTRIBUTING.md`.
- **Vulnerability Reporting:** Report security issues privately via GitHub Private Vulnerability Reporting (`crispvane-labs/.github/SECURITY.md`).

### Code Owners & Shared Repository Rulesets

[.github/CODEOWNERS](.github/CODEOWNERS) assigns default pull-request review ownership across all repository files (including CI workflows, hooks, scripts, and licences) to `@crispvane-labs/maintainers`. To activate mandatory review on shared or family repositories:

- Create the `maintainers` team inside the `crispvane-labs` Organization and place Organization Owners in that team.
- Grant `@crispvane-labs/maintainers` **Write** or **Admin** access on the repository so GitHub resolves `CODEOWNERS` without syntax warnings.
- Configure a `main` Branch Ruleset enabling **Require a pull request before merging** and **Require review from Code Owners**, while placing student or external collaborator accounts in a separate scoped team (such as `sandbox-builders`).

## Statutory Consumer Guarantees Notice

Nothing in this template or its accompanying open-source licences purports to exclude, restrict, or modify any non-excludable consumer guarantee, right, or remedy conferred by the Australian Consumer Law (Schedule 2 to the *Competition and Consumer Act 2010* (Cth)) or other mandatory applicable law.

## Official Website & Legal Documentation

- **Official Website:** [https://www.crispvanelabs.com/](https://www.crispvanelabs.com/)
