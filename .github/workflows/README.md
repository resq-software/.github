# Reusable workflows

Org-wide CI building blocks. Callable from any `resq-software/*` repo.

Pin by commit SHA with a trailing version comment — the SHA is what runs,
and the comment is what lets Dependabot find the next version:

```yaml
uses: resq-software/.github/.github/workflows/<name>.yml@<sha>  # v<version>
```

The current version is **v1.0.0**, which tags commit `20ae467d59f14dc9157704ad4e9e473092dd589a`.
So a pin on today's interface reads:

```yaml
uses: resq-software/.github/.github/workflows/required.yml@20ae467d59f14dc9157704ad4e9e473092dd589a  # v1.0.0
```

Semver here describes the workflows as an interface: `MAJOR` for a breaking
input change, `MINOR` for a new input or job, `PATCH` for a fix that changes
no interface. Bump the SHA and the comment together — a comment naming a tag
that does not point at the pinned SHA is worse than no comment, because
Dependabot resolves it to the wrong thing.

`@main` is not a pin. It is a moving ref, it is what the **unpinned-uses**
finding below rejects, and the examples in this file used it until now.
See `docs/standards/05-workflow-releases.md` for the contract and
`docs/standards/06-versioning.md` for the tag grammar.

## `repo-standards.yml`

Template/standards conformance check. Validates that a repo has a detectable
`LICENSE`, a non-stub `README.md` with a title, and no leftover
`{{PLACEHOLDER}}` tokens or `ResQ README Template` scaffold markers.

It is already wired into `required.yml` (so every consumer repo inherits it
through the `required` status check) and into `required-gate.yml` (so this
repo dogfoods it). You don't call it directly unless you want a standalone
conformance job.

**Warn-by-default**, matching the org's audit → enforce pattern
(harden-runner audit, rulesets evaluate). Violations surface as
`::warning` annotations without failing the build. Once a repo is clean,
flip enforcement on by passing `repo-standards-strict: true` to
`required.yml`:

```yaml
jobs:
  ci:
    uses: resq-software/.github/.github/workflows/required.yml@20ae467d59f14dc9157704ad4e9e473092dd589a  # v1.0.0
    with:
      lang: rust
      repo-standards-strict: true   # turn conformance violations into a hard failure
```

### Inputs (when called directly)

| Input | Type | Default | Notes |
| :-- | :-- | :-- | :-- |
| `strict` | bool | `false` | Fail the job on any violation. Default warns only. |
| `require-license` | bool | `true` | Require a `LICENSE`/`COPYING` file at the repo root. |
| `readme-min-bytes` | string | `"500"` | README smaller than this is treated as a stub. |

## `codeowners-guard.yml`

Asserts that a repository's CODEOWNERS actually gates something.

Org ruleset `default-branch-baseline` combines `require_code_owner_review:
true` with `required_approving_review_count: 0`. In that combination a rule
that resolves to nobody does **not** block — it passes with no review at all.
The gate fails open, silently, and no status check reports it.

Two independent failure modes, so two checks:

| Check | Catches | How |
| :-- | :-- | :-- |
| Content | File deleted, a rule naming no owner, a comment-only file, or a later path rule overriding the global owner (GitHub applies the **last** matching pattern, not the most specific) | Reads the tree; no API |
| Resolution | An owning team that no longer holds write access, so GitHub silently drops the rule | `GET /repos/{owner}/{repo}/codeowners/errors` |

Resolution is the reason this exists. Revoking a team's repo access is an
org-settings action — no commit, no pull request — so the tree still looks
correct and only the API reports it. Call this on a `schedule` as well as on
pull requests; a push-triggered run cannot notice an out-of-band change until
somebody happens to push.

If the API call cannot be made, the job **fails**. An unassessed repository is
not a clean one, matching `private-name-guard.yml`: a guard that degrades to a
pass is worse than no guard, because it also reports success.

### Inputs

| Input | Type | Default | Notes |
| :-- | :-- | :-- | :-- |
| `ref` | string | `""` | Ref for the resolution check. Empty resolves against the default branch, which is the ref the ruleset enforces on. |
| `expect-owner` | string | `""` | Owner token every rule must name, e.g. `@resq-software/code-owners`. Empty requires only that *some* owner is named. |
| `runner` | string | `"ubuntu-latest"` | Mirrors `repo-standards.yml`. |

## `security-scan.yml`

Defense-in-depth security scan. All third-party `uses:` refs are SHA-pinned
with a trailing `# <tag>` comment so Dependabot can still propose updates.

### Layers

| Job | Purpose | Default |
| :-- | :-- | :-- |
| `harden-runner` (first step in every job) | Audit/block runner egress — defense vs hijacked actions (tj-actions-class) | `audit` |
| `codeql` | SAST per language | opt-in via `languages` |
| `gitleaks` | Full git-history secret scan via the MIT gitleaks CLI (pinned + checksum-verified); no licence key | off |
| `osv-scanner` | Dependency vuln scan (Google OSV) | on |
| `dependency-review` | PR-only; blocks high-severity CVEs | on |
| `zizmor` | Static audit of `.github/workflows/**` for security anti-patterns | on |
| `actionlint` | Workflow YAML correctness lint | on |
| `semgrep` | SAST; requires `SEMGREP_APP_TOKEN` secret | off |
| `snyk` | Dependency scan; requires `SNYK_TOKEN` secret | off |

### Caller example

```yaml
name: security
on:
  push: { branches: [main] }
  pull_request:
  schedule: [{ cron: "0 6 * * 1" }]

jobs:
  scan:
    # Dependabot PRs can't inherit secrets into a cross-repo reusable workflow (startup_failure),
    # which would block Dependabot's own PRs. Skip it there; push/schedule still scan the branch.
    if: ${{ github.actor != 'dependabot[bot]' }}
    uses: resq-software/.github/.github/workflows/security-scan.yml@20ae467d59f14dc9157704ad4e9e473092dd589a  # v1.0.0
    with:
      languages: '["rust","javascript-typescript"]'
      enable-semgrep: true
    secrets: inherit
```

### Inputs

| Input | Type | Default | Notes |
| :-- | :-- | :-- | :-- |
| `languages` | string (JSON array) | `"[]"` | CodeQL languages. Omit/empty to skip CodeQL. Valid: `actions`, `c-cpp`, `csharp`, `go`, `java-kotlin`, `javascript-typescript`, `python`, `ruby`, `swift`. |
| `enable-gitleaks` | bool | `false` | MIT gitleaks CLI, pinned by version + SHA256. No licence key. Needs `fetch-depth: 0` (the job sets it). Linux x86-64 runners only. |
| `enable-osv` | bool | `true` | |
| `enable-dependency-review` | bool | `true` | PR runs only. |
| `enable-zizmor` | bool | `true` | |
| `enable-actionlint` | bool | `true` | |
| `enable-semgrep` | bool | `false` | Requires `SEMGREP_APP_TOKEN` repo/org secret. |
| `enable-snyk` | bool | `false` | Requires `SNYK_TOKEN` repo/org secret. |

### Required secrets (opt-in jobs)

- `SEMGREP_APP_TOKEN` — from [semgrep.dev](https://semgrep.dev) → Settings → Tokens. Scope: CI.
- `SNYK_TOKEN` — from Snyk account settings.
- `GITLEAKS_LICENSE` — **deprecated and unused**. The gitleaks job runs the MIT CLI, which needs no key. Still declared so existing callers don't error; it will be removed in a future breaking change.

`secrets: inherit` in the caller forwards all org/repo secrets. Note: GitHub does **not** grant secrets to Dependabot-triggered runs, so a caller using `secrets: inherit` will `startup_failure` on Dependabot PRs — guard the job with `if: ${{ github.actor != 'dependabot[bot]' }}` (as in the template above) so those PRs aren't blocked.

### Harden-Runner: audit → block migration

Every job starts with `step-security/harden-runner` in `egress-policy: audit`.
Audit mode **logs** outbound network calls without blocking them and publishes
an insights link in each run's summary.

After 2–4 weeks of observation:

1. Review the egress reports at `app.stepsecurity.io` for each repo.
2. Build a per-tool allowlist of destinations (e.g. `api.github.com`,
   `registry.npmjs.org`, `crates.io`).
3. Flip `egress-policy: block` with `allowed-endpoints:` populated. Do this
   per-job, not globally, since each tool has different outbound needs.

Do **not** skip audit mode — blocking without observation will break runs.

### zizmor findings

`zizmor` uploads SARIF to the **Security → Code scanning** tab. Common
findings and fixes:

- **template-injection** — Never interpolate `${{ github.event.* }}` into
  `run:` blocks. Pass via `env:` instead.
- **dangerous-triggers** — `pull_request_target` + checkout of PR head is
  dangerous for one specific reason: the secret is live while untrusted files
  are on disk, so any step that *executes* one of them hands the token to
  whoever opened the pull request. Prefer `pull_request` and let the job fail
  closed on forks.

  Where a privileged event genuinely must read a fork's tree, three
  measurements settle the design, and the obvious answer is the wrong one:

  - **zizmor treats every such trigger alike.** `workflow_run` trips this same
    rule at the same severity — v1.32.0 calls it `almost always used
    insecurely` in the same words as `pull_request_target`. No trigger that can
    read a secret is quiet, so zizmor cannot be the deciding signal.
  - **CodeQL keys on the untrusted checkout, not the trigger.**
    `actions/untrusted-checkout/high` fires on the *combination* — an untrusted
    checkout inside a privileged job — and on nothing the job does afterwards.
    So "nothing here executes the tree" is grounds to *dismiss* that alert, not
    to resolve it.
  - **The usual two-stage artifact hand-off does not work for a security
    check.** On a fork `pull_request` event the workflow definition comes from
    the pull request's own merge ref, so the fork controls what an unprivileged
    stage uploads. It can hand a sanitised tree to the privileged stage, which
    then reports green on content the contributor chose. For a workflow that
    posts lint results that is harmless. For a gate, the hand-off is the hole.

  What satisfies all three is to keep the untrusted bytes out of a checkout
  *and* out of the contributor's hands: have the privileged job **fetch the
  commit from the API** as a tarball, keyed by a SHA taken from the event
  payload, and read the extract as data. Nothing is cloned, no credential is
  persisted, there is no checked-out script or git hook to invoke, and the bytes
  come from GitHub rather than from a stage the fork can rewrite. CodeQL raises
  nothing; zizmor's trigger finding remains and is suppressed in the file next
  to this reasoning. `private-name-guard.yml`'s `fetch-commit` input and
  `private-name-guard-fork.yml` are the worked example.

- **unpinned-uses** — `@main`/`@master`/`@v4` tags can be moved. Pin to a
  commit SHA with a trailing `# <tag>` comment.
- **excessive-permissions** — Tighten the top-level `permissions:` block;
  grant write scopes only on the specific job that needs them.

### actionlint

Catches typos in `needs:`, invalid `uses:` refs, shell issues in `run:`
blocks (via shellcheck), and matrix misconfigurations. No SARIF; fails the
job on errors.

### Updating pinned SHAs

Dependabot opens PRs against tag-with-sha pins when the `# <tag>` comment is
present. To refresh manually:

```sh
gh api repos/<owner>/<repo>/commits/<tag> --jq .sha
```

Then update the `uses:` line and bump the `# <tag>` comment.
