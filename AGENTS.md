# AGENTS.md — Crispvane Labs Repository Starter Template

Template repository providing the Zero-PII baseline (`CODEOWNERS`, Dependabot, pre-commit hooks, and SHA-pinned security audit workflows) for new `crispvane-labs` repositories.

## Core Engineering & Governance Rules (Mandatory)

- **Zero-PII Hygiene:** Never commit Personal Identifying Information (PII) in source code, comments, docs, test fixtures, screenshots/image metadata, build artifacts, or commit messages. This includes personal legal names, personal emails, street addresses, phone numbers, local OS usernames or home-directory paths, personal analytics/account IDs, or secrets/tokens.
- **Commit Identity:** Use a neutral contributor name and a GitHub `noreply` email (e.g. `Crispvane Labs Contributors <contributors@users.noreply.github.com>`).
- **Minimal Permissions & Dependencies:** Keep runtime dependencies minimal or zero where possible; request only the narrowest permissions required for the single stated purpose.
- **Security & CI Hygiene:** Pin third-party GitHub Actions to full commit SHAs, keep secrets out of version control, and never add telemetry or tracking.
- **Documentation Integrity:** Preserve existing comments, docstrings, and licence headers unrelated to your change.
- **Before Opening a PR:** Run the repository's verification commands below and confirm a clean `git status` with no untracked build/test artifacts.

## Repository-Specific Guidelines

- Keep every GitHub Action pinned to a full 40-character commit SHA with a trailing version comment.
- Keep shell scripts POSIX/bash-safe (`set -euo pipefail`) and free of machine-specific paths.
- Ensure starter templates remain generic and free of repo-specific or personal identifiers.
