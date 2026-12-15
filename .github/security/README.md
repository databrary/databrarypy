# CI security and dependency maintenance

## Ownership

This repository owns every file under `.github/security`. Its policy and scanner
run from the checked-out repository and require only public third-party tools.
There are no private shared actions, registry credentials, deployment-repository
checkouts, or dependencies on another project's CI. Updates to this tooling are
reviewed and maintained here.

## Dependency updates

Dependabot checks weekly. Minor/patch updates are grouped by ecosystem; major
updates remain separate PRs. Create the custom labels `dependencies`, `python`,
`github_actions`, and `docker` before enabling updates (missing labels are ignored
by GitHub). No custom Dependabot secrets are required.

- Python runtime, development, and optional `ci-security` dependencies use one
  `pyproject.toml` and `poetry.lock`. The security group adds only yamllint; no
  existing package version changes in this preparation. There is no separate
  requirements file duplicating Poetry's versions.
- GitHub Actions and the Gitleaks image are updated separately. The scanner image
  is recorded in this directory's one-line Dockerfile; the launcher runs that
  exact image rather than building an application image.

## Checks

`CI Security` runs on every PR, on pushes to the configured main/staging/development
branches, and manually. Its checks are:

- **Workflow supply-chain policy**: full SHA pins for external actions, digest
  pins for Docker actions, no prohibited changed-files action, no broad secret
  environments, minimal declared permissions, and checkout credentials disabled.
  Local helper tests, actionlint, and shellcheck run in the same job.
- **Gitleaks**: scans every commit in the PR base-to-head or push before-to-after
  range. Manual runs scan all reachable history. Missing/zero bases also scan
  available history, while invalid revisions and scanner errors fail the check.
  Tests include a synthetic credential removed from the latest tree, so scanning
  only the working tree cannot accidentally pass.

The scanner image is pinned by tag and verified digest in `Dockerfile`. The
container has network disabled, runs as the runner's user, and receives a read-only
repository/configuration plus only its own report directory for writes. No host
environment or tokens are forwarded into it. Logs show finding locations only;
raw scanner output/reports are removed, and reports are not uploaded automatically.
Inline allow comments and `.gitleaksignore` do not bypass the scan. Native GitHub
secret scanning complements this check.

## Credentials and publishing

The existing `GH_TOKEN` Actions secret is needed only for Semantic Release on
pushes to `main` or `staging`. Checkout uses the built-in read-only token and
`persist-credentials: false`; dependency installers never receive the release
PAT. Semantic Release constructs its authenticated push URL from the step's
`GH_TOKEN`, without persisting it in Git configuration. Documentation builds have
read permissions; only the Pages deployment job gets `pages: write` and
`id-token: write`.

The existing Python 3.12/3.13 matrix keeps its offline unit, lint, formatting,
typing, and 80% coverage checks on Dependabot PRs. Live integration tests remain
manual and do not receive credentials from this work.

## Local verification

```bash
poetry install --with ci-security
poetry run python -B .github/security/check_workflows.py
poetry run python -B -m unittest discover -s .github/security -p 'test_*.py' -v
```

With a local Linux Docker daemon, run the real scanner (exit 1 means findings;
other nonzero exits mean an incomplete scan):

```bash
DOCKER_HOST=unix:///var/run/docker.sock \
GITLEAKS_BINARY="$PWD/.github/security/run-gitleaks.sh" \
SCAN_FULL_HISTORY=true bash .github/security/scan-secrets.sh
```

A native Gitleaks 8.30.1 binary can also be supplied through `GITLEAKS_BINARY`.
Run `actionlint`, `shellcheck .github/security/*.sh`, and `git diff --check` when
editing workflows or helpers. Never run release or Pages publication commands as
part of local verification.

## Initial history audit

The initial scan of all locally reachable branches and tags found no credentials.
The real pinned Docker scanner and a synthetic removed-secret regression also
passed. Re-run the workflow after publication to scan the newly committed changes.

## Preparation validation

Workflow policy, actionlint, shellcheck, and 26 security-helper regressions passed.
The real pinned Docker scanner passed the removed-secret fixture, including its
redaction and failure handling. A separate scan of all prepared files was clean.
Python 3.12 offline tests passed (188 tests, 95.92% coverage), along with Ruff
lint/format and mypy. Poetry 2.2.1, the CI version, successfully installed only the
three locked security-tool packages into an empty environment. Existing package
versions and application source are unchanged.

## Manual publication and GitHub setup

Preparation does not commit, push, publish packages/sites, or change settings.
The preparation branch is `feature/DBAI-389-ci-security`, based on `main`.
Review tracked and untracked files before staging:

```bash
git status --short
git diff --check
git diff
git add .github pyproject.toml poetry.lock
git diff --cached --stat
git diff --cached
git commit -m "ci(security): add independent dependency and security checks (DBAI-389)"
git push -u origin feature/DBAI-389-ci-security
```

Pushing requires write access to `databrary/databrarypy`. If using a read-only
account, create/use your own fork and push there instead of changing the upstream:

```bash
gh repo fork databrary/databrarypy --clone=false --remote=false
github_user=$(gh api user --jq .login)
git remote add personal "https://github.com/$github_user/databrarypy.git"
git push -u personal feature/DBAI-389-ci-security
```

Open a PR against `databrary/databrarypy:main`. Publishing this feature branch
does not run package/site delivery; merging into a delivery branch can trigger
existing release/docs workflows and is a separate operator action.

After reviewing the PR checks, configure branch protection to require
`Workflow supply-chain policy`, `Gitleaks`, and the repository's existing applicable
checks. Verify that native secret scanning, push protection, Dependabot alerts,
and Dependabot security updates are enabled. These are manual repository settings;
this preparation makes no settings changes.

After the workflow reaches the default branch, a maintainer can run a GitHub
full-history scan explicitly:

```bash
gh workflow run security.yml --repo databrary/databrarypy --ref main
```

Verify the next Dependabot PR updates the expected manifest/lock and passes its
normal checks. Docker and Python updates here maintain the scanner/policy tooling;
there is no application-image vulnerability gate because this is a client library.
