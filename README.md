# Spacelift repository checks

Shared repository checks for local Git hooks and GitHub Actions.

Both entrypoints call `bin/run-checks`. The local hook scans staged changes,
while the Action scans the repository's Git history. Betterleaks is the first
check, but the runner is intentionally check-agnostic so more controls can be
added without changing how repositories consume it.

## GitHub Action

Add this required check to a repository:

```yaml
name: Repository checks

on:
  pull_request:
    branches:
      - main
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  checks:
    name: Spacelift repository checks
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0

      - uses: spacelift-solutions/git-hooks@v1
```

`fetch-depth: 0` is required so checks can inspect the complete history. Make
the resulting workflow a required status check in the repository's ruleset.
CI is the enforcement boundary; local hooks can always be bypassed.

### Configure a repository

Download the `setup-repository_<os>_<arch>` binary for your platform from the
[latest release](https://github.com/spacelift-solutions/git-hooks/releases/latest),
make it executable, then use it to install the workflow and protect `main`.
From a source checkout, run:

```sh
go run ./cmd/setup-repository spacelift-solutions/example-repository
```

It creates or updates three repository rulesets, then writes the managed
workflow directly to `main`:

- `Require The Four Ghostman review` requires one team approval and dismisses
  approvals whenever new commits are pushed.
- `Require Spacelift repository checks` requires the shared status check while
  allowing The Four Ghostman team to bypass that check when necessary.
- `Restrict tag pushes` prevents tag creation, updates, and deletion except by
  The Four Ghostman team, `Spacelift-Solutions[Bot]`, and GitHub Actions.

The Four Ghostman team and `Spacelift-Solutions[Bot]` GitHub App can bypass
any ruleset when an emergency or bootstrap change cannot satisfy it
normally. Rulesets are updated before the workflow so the App can write the
bootstrap commit directly to protected `main`. GitHub Actions can bypass only
the tag ruleset, and workflows that push tags must still grant their
`GITHUB_TOKEN` `contents: write` permission.

The command refuses to replace an unmanaged workflow. Use `--dry-run` to
inspect the generated rulesets without changing the target repository.
Use `--rulesets-only` when the target already has an equivalent workflow under
a different path.

Authentication uses `GH_TOKEN`, then `GITHUB_TOKEN`. Alternatively, set
`TF_VAR_github_app_id`, `TF_VAR_github_app_installation_id`, and
`GITHUB_APP_PEM_FILE_PATH`; the command will mint a GitHub App installation
token from the PEM private key. The token or app installation must have
repository administration and contents access.

## Releases

The [release workflow](.github/workflows/release.yml) uses
[`NerdsWhoFish/quill`](https://github.com/NerdsWhoFish/quill) to validate the
cross-platform GoReleaser build on every pull request. A manual run from `main`
publishes Linux and macOS binaries for AMD64 and ARM64.

Choose **Release** or **Release Candidate**, then select a semantic-version
increment. Release candidates do not consume the corresponding final version,
and a failed publish removes its tag so the version can be retried.

## Local hook

Clone this repository once:

```sh
git clone https://github.com/spacelift-solutions/git-hooks.git \
  "${XDG_DATA_HOME:-$HOME/.local/share}/spacelift-git-hooks"
```

Run the installer once:

```sh
"${XDG_DATA_HOME:-$HOME/.local/share}/spacelift-git-hooks/install"
```

The installer:

- installs the repository's `Brewfile` with Homebrew;
- configures a managed global `core.hooksPath`;
- protects every repository that does not override `core.hooksPath`; and
- runs any existing global `pre-commit` hook first instead of
  replacing it.

Update the local checks by pulling this repository and rerunning `install`.
The managed files live under
`${XDG_DATA_HOME:-$HOME/.local/share}/spacelift/repository-checks`.
Repository-local `core.hooksPath` settings still take precedence, and
`git commit --no-verify` still bypasses local hooks.

Run the checks without installing the hook:

```sh
bin/run-checks staged
bin/run-checks repository
```

## Adding checks

Add an executable to `checks/`. The runner calls each executable with:

```text
<check> <staged|repository> <absolute-repository-path>
```

Add dependencies to `Brewfile` when a new check needs another tool. The Action
and local installer both provision it through `scripts/setup-tools`.

## Betterleaks configuration

The checks require Betterleaks v2, which never loads a config file on its own.
The check picks one explicitly, in this order:

1. `BETTERLEAKS_CONFIG` or `BETTERLEAKS_CONFIG_TOML`, when either is set.
2. `.betterleaks.toml`, then `.gitleaks.toml`, in the repository being checked.
3. `config/betterleaks.toml` from this repository.

A repository config must use the v2 format; `betterleaks config check --config .betterleaks.toml` reports anything v2 rejects.
`GITLEAKS_CONFIG` is no longer read.
The shared config extends Betterleaks' built-in defaults and is the place for organization-wide rules and exceptions.

Both staged and history scans load a regular `.betterleaksignore` file from
the repository root. An explicit `BETTERLEAKS_IGNORE_FILE` takes precedence.
The check skips symlinks when looking for the repository file.

For a verified test fixture, store its [Betterleaks v2 fingerprint](https://github.com/betterleaks/betterleaks/blob/v2.0.3/docs/scanning.md#ignore-exact-secret-values)
on its own line with a comment explaining the exception. Use the
`match.fingerprint` field from a redacted JSON report. The exception applies
to that exact value anywhere in the repository. Legacy commit and line
entries no longer work.

Scans never validate findings against credential providers, even when `BETTERLEAKS_VALIDATE` or `BETTERLEAKS_ANALYZE` is set.
