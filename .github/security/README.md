# CI security checks

The `CI Security` workflow (`.github/workflows/security.yml`) runs on every pull
request, on pushes to `main`, `staging` and `development`, and on manual runs.

The other Databrary repositories run the same two checks through shared actions
in private NYU-Databrary repositories. This public repository cannot use those
actions, so it keeps its own copy of the tooling in this directory. A fix to the
shared actions may need to be repeated here.

## Checks

**Workflow supply-chain policy** (`check_workflows.py`) fails when a workflow:

- uses an external action that is not pinned to a full commit SHA, or a Docker
  action that is not pinned to a digest
- uses `tj-actions/changed-files`
- puts a secret or `github.token` in a workflow-level or job-level `env`
  (credentials belong on the step that needs them)
- has no explicit `permissions`, or grants write access at workflow level
  (grant it on the job that needs it)
- checks out code without `persist-credentials: false`

The same job runs the helper tests, actionlint and shellcheck.

**Gitleaks** (`scan-secrets.sh`) scans the commits a pull request or push adds.
A manual run scans all history. If the base commit is missing, for example after
a force push, it scans all history. The scanner runs from the image pinned in
`Dockerfile`, with no network and no credentials. Logs show the location of a
finding, never its value. Inline `gitleaks:allow` comments and `.gitleaksignore`
are ignored. The only way to exempt a finding is an allowlist in `gitleaks.toml`.

## Credentials

The `GH_TOKEN` secret is used only by the Semantic Release step, on pushes to
`main` and `staging`. Checkout uses the built-in read-only token and does not
persist it. In the docs workflow only the deploy job gets `pages: write` and
`id-token: write`.

## Dependency updates

Dependabot opens weekly pull requests against `development` for Python packages
(`poetry.lock`), GitHub Actions and the Gitleaks image in `Dockerfile`. Minor and
patch updates are grouped; major updates come as separate pull requests. The
security tooling's Python packages are in the optional Poetry group
`ci-security`.

## Running the checks locally

```bash
poetry install --with ci-security
poetry run python -B .github/security/check_workflows.py
poetry run python -B -m unittest discover -s .github/security -p 'test_*.py' -v
```

To run the real scanner (needs Docker and bash 4 or later, so not the macOS
system bash):

```bash
GITLEAKS_BINARY="$PWD/.github/security/run-gitleaks.sh" \
SCAN_FULL_HISTORY=true bash .github/security/scan-secrets.sh
```

Exit code 1 means findings. Any other nonzero exit code means the scan did not
complete.

To scan all history on GitHub:

```bash
gh workflow run security.yml --repo databrary/databrarypy --ref development
```
