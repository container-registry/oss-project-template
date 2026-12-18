# Repository Automation

What each piece of automation does, what it needs, and when it is safe to remove. Every workflow repeats the
short version of this in a header comment; this is the map.

## Workflows

| Workflow | What it does | Needs |
|----------|--------------|-------|
| `hygiene.yml` | Workflow lint, YAML lint, repository consistency, workflow security audit, action pin check, dependency review. Ends in a `required-checks` aggregate job. | nothing |
| `ci.yml` | Build, test, lint, tidy, licence check, vulnerability report, and a container image smoke test. Skips itself without `go.mod`. Vulnerabilities are reported in the job summary and as a sticky pull request comment listing the fixable ones; only a scan that produced no usable report fails. | nothing |
| `codeql.yml` | Static analysis of the workflows and the Go code. | public repo, or Advanced Security |
| `dco.yml` | Fails a pull request whose commits lack a sign-off. | nothing |
| `scorecard.yml` | OpenSSF Scorecard. Skips on private repositories. | `SCORECARD_TOKEN` to also score branch protection |
| `pr-title.yml` | Requires a conventional-commit pull request title and checks the `## Release Notes` section of the description. | nothing |
| `labeler.yml`, `pr-size-labeler.yml` | Label pull requests by path and by size. | nothing |
| `welcome.yml` | Greets first-time contributors. | nothing |
| `apply-settings.yml` | Applies `.github/settings.yml`, and checks for drift weekly. | `SETTINGS_TOKEN` |
| `release-please.yml` | Opens the app and chart release pull requests and triggers publishing. | nothing |
| `release-notes.yml` | Puts each pull request's release notes under its entry in a published release. | nothing |
| `release-assets.yml` | Builds, attests and uploads binaries and their SBOM, from the commit the release tag resolves to. | nothing |
| `chart-ci.yml` | Lints, renders, unit-tests, scans and dry-run packages the Helm chart. Path-filtered, so never a required check. | nothing |
| `publish-chart.yml` | Packages, pushes, signs and documents the chart for a `chart-v*` release. | nothing for ttl.sh; `CHART_REPOSITORY` and the registry secrets for a real registry |
| `publish-image.yml` | Builds, pushes, verifies the platform set (`task image:verify`), signs and attests the container image, from the commit the release tag resolves to. | nothing for GHCR |
| `pr-image.yml` | Builds, pushes, signs and SBOM-attests a preview image per pull request, `pr-<N>`, and comments the reference. Runs when the diff against `main` touches an image input; in a stack only for the top pull request. | nothing for GHCR |
| `pr-chart.yml` | Packages, pushes and signs a preview chart per pull request, `X.Y.Z-pr.<N>`, and comments the install command. Same rules, chart inputs. | nothing for ttl.sh; `CHART_REPOSITORY` and the registry secrets for a real registry |

## Configuration

| File | Purpose |
|------|---------|
| `.github/settings.yml` | Repository settings, labels, security toggles and the branch ruleset, as code |
| `.github/labeler.yml` | Path to label mapping |
| `.github/dependabot.yml` | Dependency updates, including the action SHA pins |
| `.github/CODEOWNERS` | Automatic reviewer assignment |
| `.github/dco.yml` | dco2 app behaviour, if the app is installed |
| `versions.env` | Every tool version pin, read by both the Taskfile and CI |
| `.yamllint`, `.golangci.yaml` | Linter configuration |
| `.release-please/config-app.json`, `.release-please/manifest-app.json`, `version.txt` | Release state. The directory is excluded from releases, so a second release line (a chart, say) can exclude the app line's state the same way |
| `taskfile/helm.yml`, `taskfile/ct-lintconf.yaml` | The chart's tasks under `task helm:*`, and the chart-testing lint config that tolerates release-please's `# x-release-please-version` stamp |
| `deploy/chart/` | The Helm chart, its tests, schema, changelog and Artifact Hub metadata |
| `.release-please/config-chart.json`, `.release-please/manifest-chart.json` | The chart release line's state |
| `optional/renovate.json` | Renovate config: a replacement for Dependabot, or a complement limited to `versions.env` and the base image digest |

## Scripts

| File | Purpose |
|------|---------|
| `.github/scripts/apply-settings.js` | Applies, verifies or drift-checks `settings.yml`. Reads JSON the workflow converts, so it needs no YAML parser |
| `.github/scripts/repo-lint.py` | Repository consistency checks, also run by `task lint:repo` |
| `.github/scripts/release-notes.mjs` | The `## Release Notes` check and the release step that puts notes under their entries; tested by `task test:scripts` |

## Secrets

| Secret | Used by | Without it |
|--------|---------|------------|
| `SETTINGS_TOKEN` | `apply-settings.yml` | The job reports what it skipped and succeeds. `GITHUB_TOKEN` can only manage labels. |
| `SCORECARD_TOKEN` | `scorecard.yml` | Branch protection is not scored. Everything else works. |
| `CHART_REGISTRY_USERNAME`, `CHART_REGISTRY_PASSWORD` | `publish-chart.yml` | The chart is pushed anonymously to ttl.sh, where it expires within 24 hours. Set `CHART_REPOSITORY` and these to publish somewhere durable. |

Use a fine-grained personal access token scoped to this repository, with **Administration: read and write** and
**Metadata: read**.

## Variables

| Variable | Used by | Without it |
|----------|---------|------------|
| `SELF_HOSTED_RUNNER` | every job except `scorecard.yml` | Jobs run on `ubuntu-latest`. A private repository sets it to its self-hosted runner label, because GitHub bills hosted minutes there and public repositories run free. Set it on the repository, not the organization: a public repository that inherits it queues forever on a runner group that refuses public repositories. |

## Things That Will Bite You

- **The release pull request's runs wait for approval.** GitHub holds every run on a branch pushed by
  `github-actions[bot]` at "action required" until a person approves it. See [RELEASES.md](RELEASES.md) before
  making any check required.
- **Never require a path-filtered workflow as a status check.** It does not report at all on a pull request that
  misses its filter, and the check waits forever. Require `required-checks` instead.
- **A `paths` filter sees one pull request's slice, not its stack.** In a native GitHub stack (`gh stack`) a
  path-filtered workflow runs for the top pull request only if its own diff matches. `pr-image.yml` and
  `pr-chart.yml` keep their allowlist in a job and diff against the stack base; only the top of a stack
  publishes, on the `stacked` event (GitHub links the stack after opening its pull requests) and on every
  push. `.github/actionlint.yaml` ignores actionlint's unknown-type error for `stacked`. Pull requests chained
  by hand without `gh stack` are not a stack: the bottom one is an ordinary pull request, the ones above it
  match no `branches: [main]` trigger.
- **`pull_request_target` workflows must never check out the pull request.** Three workflows use that trigger and
  say so; `repo-lint` fails the build if one ever gains a checkout step.
<!-- pack:chart:start -->
- **A `(chart)`-scoped pull request that touches a file outside the app line's excluded paths bumps the app
  version.** Not anything outside `deploy/chart`: `docs`, `.github`, `.release-please`, `deploy` and `taskfile`
  are excluded, so it takes a root file such as `Taskfile.yml` or `versions.env`. release-please filters by
  path, not by scope, and `Chart Scope Paths` fails the pull request; split it.
<!-- pack:chart:end -->
- **A `feat:` confined to an excluded path releases nothing.** `exclude-paths` is set to `docs`, `.github`, `.release-please`, `deploy` and `taskfile`,
  and it is evaluated per file: one file outside pulls the whole commit back in.
- **An open release pull request only refreshes when its body would change.** `always-update: true` in
  `.release-please/config-app.json` forces a rewrite on every push to `main`. Do not remove it.
