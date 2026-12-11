---
name: "github-standard"
description: "Review, set up or fix GitHub Actions, rulesets, environments and Dependabot in tryhuset repositories per TRY's agreed standard, with recipes for Dokku, Forge, Vercel and Azure."
---

# GitHub Actions standard for tryhuset

Use this skill when a repository in the `tryhuset` GitHub organization should be reviewed against the standard, set up from scratch, or given new workflows. The standard was compiled from the pilots in November 2026. The main reference is the document "GitHub Actions i tryhuset – anbefalt praksis" (https://claude.ai/artifact/XNG49spUdNogH3NGX5Jndd). Reply in the language the user writes in.

## Working rules

- **Read-only by default.** `gh api` (GET), `gh secret list`, `gh run list`, `git ls-remote` and reading files are fine.
- **Ask before anything that writes**, and show the command first. This covers `gh api -X POST/PUT/PATCH/DELETE`, `gh secret set/delete`, `gh variable set`, changes to rulesets and environments, `git push`, creating or merging PRs, and changes in Vercel, Forge or Azure. Nothing is written without an explicit yes for that exact action.
- `PUT` on an environment overwrites all of its protection settings. Check what is there first.
- Validate new workflows with `actionlint` (with `shellcheck`) before proposing them.
- Say clearly what has not been tested on GitHub.
- Look up anything that may have changed (versions, SHAs, GitHub features, prices, plans) and cite the source.

## How to review a repository

1. Fetch the setup (read-only):

```bash
ORG=tryhuset; R=<repo>; d=gh-export/$R; mkdir -p $d
ref=$(gh api repos/$ORG/$R --jq .default_branch)
gh api repos/$ORG/$R/environments > $d/environments.json
for env in $(jq -r '.environments[].name' $d/environments.json); do
  gh api repos/$ORG/$R/environments/$env/deployment-branch-policies > "$d/env-$env-branch-policies.json" 2>/dev/null
done
for id in $(gh api repos/$ORG/$R/rulesets --jq '.[].id'); do gh api repos/$ORG/$R/rulesets/$id > $d/ruleset-$id.json; done
gh api repos/$ORG/$R/actions/permissions > $d/actions-permissions.json
gh api repos/$ORG/$R/actions/workflows > $d/workflows-status.json
gh secret list --repo $ORG/$R; for env in $(jq -r '.environments[].name' $d/environments.json); do gh secret list --repo $ORG/$R --env $env; done
gh api "repos/$ORG/$R/git/trees/$ref?recursive=1" --jq '.tree[] | select(.type=="blob") | .path | select(startswith(".github/") or . == "CODEOWNERS")' |
while read -r p; do mkdir -p "$d/files/$(dirname "$p")"; gh api "repos/$ORG/$R/contents/$p?ref=$ref" -H "Accept: application/vnd.github.raw" > "$d/files/$p"; done
# Org level (requires admin): orgs/$ORG/rulesets, orgs/$ORG/rulesets/<id>, orgs/$ORG/actions/permissions, orgs/$ORG/actions/permissions/workflow
```

2. Go through the checklist below.
3. Reply with a table of deviations (deviation, why it matters, fix), finished files validated with actionlint, and a list of what must be done outside the files (GitHub, Vercel, Forge, Azure).

## Principles

1. Deploys always go through a workflow. Everyone with write access can deploy (TRY is on the Team plan, where required reviewers on environments are not available for private repositories). What is controlled is _how_, not _who_.
2. Production only gets what is on `main`. This is enforced with a branch policy on the environment, not only with `if:`.
3. No production deploy without `audit-check` from org-policies, or an equivalent check on the platform (Vercel Deployment Checks).
4. Shared logic lives in `tryhuset/org-policies` and is called with `@main`. It is not copied.
5. Least privilege: `permissions: contents: read` at the top, environment secrets, OIDC where possible.
6. Start soft and tighten: first a warning or a pilot, then enforcement.

## Checklist

| Requirement                                              | How to check                                                                                                                                     |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| CI on every PR (including Dependabot) and push to `main` | `on: pull_request` + `push: branches: [main]`                                                                                                    |
| Standard job names                                       | "Build and test" and "Security audit". Monorepo with a path filter: a single "CI guard"                                                          |
| Required checks                                          | Repository ruleset "Required checks" on `main` (and `develop` in the develop model), `integration_id: 15368` (GitHub Actions)                    |
| PRs and merge method                                     | Trunk repo: org ruleset "Trunk-modell" (squash only). Develop repo: `develop` squash only, `main` merge commit only                              |
| Audit before production                                  | `needs: audit` with `audit-check.yml`, or built into `dokku-deploy.yml`/`forge-deploy.yml`, or the Vercel Deployment Check "Audit / audit-check" |
| Environment on deploy jobs                               | Configured in the repository, with a branch policy (`production` → `main`, `staging` → `develop` or `main`)                                      |
| Production secrets                                       | Environment secrets, not repository secrets. No JSON blobs if OIDC is possible                                                                   |
| `permissions`                                            | `contents: read` at the top. Jobs request more themselves                                                                                        |
| Pinning                                                  | All third-party actions pinned to a full SHA with a version comment. org-policies is called with `@main`                                         |
| Secrets in scripts                                       | Through `env:`, never `${{ secrets.X }}` directly in `run:`                                                                                      |
| Concurrency                                              | `cancel-in-progress` only for PRs. Never cancel a run on `main` or a deploy                                                                      |
| Build once                                               | Artifact (`retention-days: 1`, `if-no-files-found: error`) that the deploy job downloads                                                         |
| Dependabot                                               | Per the standard below, including the exception for `tryhuset/org-policies*`                                                                     |
| Checkout                                                 | `persist-credentials: false`                                                                                                                     |

## Shared building blocks in tryhuset/org-policies

| Workflow                                       | Use                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `audit-check.yml`                              | Blocks on open Dependabot alerts at or above the input `severity-threshold` (`low`/`medium`/`high`/`critical`, default `critical`). Needs the secret `AUDIT_APP_PRIVATE_KEY` and the org variable `AUDIT_APP_CLIENT_ID`. Check name in the caller: `<job name> / audit-check`, e.g. "Audit / audit-check". Tightening to `high` org-wide = change the default in org-policies                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `dokku-deploy.yml`                             | Dokku. Inputs: `environment`, `app-name`, `required-ref` (default `refs/heads/main`), `dokku-branch`, `jump-host` (default the jump host; `''` = direct), `runs-on` (JSON, default `"ubuntu-latest"`), `non-production-environments` (default `["staging","stage","test","dev"]`), `severity-threshold`. Audits every environment except the non-production list; unknown names count as production (audit + `DOKKU_SERVER_PROD`). The server is chosen in a script, so an empty `DOKKU_SERVER_STAGE` fails instead of falling through to prod                                                                                                                                                                                                                                                                                        |
| `forge-deploy.yml`                             | Laravel Forge. Inputs: `environment`, `version-url`, `required-ref`, `wait-seconds` (720), `severity-threshold`. Always audits. Waits for `version.txt`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `dokku-config.yml`                             | Reusable: audit (same rule as dokku-deploy) → loads every variable in the 1Password Environment over OIDC (`toJSON(steps.op.outputs)`) and sets them with `actions/dokku-config`, plus plain values from the input `config`. Inputs: `environment`, `app-name`, `required-ref`, `from-1password` (default true), `config`, `runs-on`, `jump-host` (same defaults as dokku-deploy), `non-production-environments`, `severity-threshold`. Secrets by name: `AUDIT_APP_PRIVATE_KEY`, `DOKKU_SSH_PRIVATE_KEY`, `OP_INTEGRATION_KEY`. The caller job must grant `id-token: write`. A separate workflow so dokku-deploy callers need not grant id-token                                                                                                                                                                                     |
| `vercel-env.yml`                               | Reusable, the Vercel counterpart of dokku-config.yml: audit before `target: production` (not preview) → loads every variable in the 1Password Environment over OIDC and upserts them with `actions/vercel-env` (type `sensitive`), plus plain values from `config` (always `encrypted`). Inputs: `environment` (`vercel-env-production`/`vercel-env-preview`), `target`, `git-branch`, `required-ref`, `from-1password`, `config`, `type`, `severity-threshold`. Needs vars `VERCEL_PROJECT_ID`, `VERCEL_TEAM_ID`, `OP_WORKLOAD_ID`, `OP_ENVIRONMENT_ID`; secrets by name `VERCEL_TOKEN`, `OP_INTEGRATION_KEY` (org secret), `AUDIT_APP_PRIVATE_KEY`. Caller: the workflow template in `tryhuset/.github` (Actions → New workflow; same content as `examples/vercel-env.yml`), `workflow_dispatch` only, `id-token: write` on the job |
| `actions/vercel-env`                           | Composite action: sets Vercel env vars from a JSON `config` (values via `toJSON(...)`). Inputs: `token` (project-scoped Vercel token as the environment secret `VERCEL_TOKEN`), `project`, `target`, `git-branch` (not with `production`), `required-ref`, `validate-only`. Prints only error codes, never values                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `actions/dokku-config`                         | Composite action: `config:set --encoded` on a Dokku app from a JSON `config`. Inputs: `app-name`, `config`, `ssh-key`, `server`, `known-hosts`, `jump-host` (default the jump host; empty = direct), `required-ref`, `restart` (default `false`; the deploy push restarts), `validate-only` (stop after validation, for tests). Empty or missing values fail before SSH. Prefer `dokku-config.yml`; on the self-hosted runner with workflow restriction, the action cannot be used from the caller's own job                                                                                                                                                                                                                                                                                                                          |
| `dependabot-slack-notify.yml`                  | Template in `tryhuset/.github`. Both secrets must be Dependabot secrets                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `dependency-review.yml`                        | Org ruleset "Block Vulnerable Dependencies" (on hold). Skips green with a notice on private repos without GitHub Code Security (dependency graph API returns 403), so it only protects public repos and repos with Code Security                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `policy-lint.yml`                              | Org ruleset (on hold). Fails if a job with `environment:` does not need `audit-check`. Allows `!cancelled()` only together with `needs.<audit job>.result == 'success'`. Rejects `always()`/`failure()`. Warns (does not fail) when a job without environment uses secrets on push/dispatch/schedule                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `check-backstage-yaml.yml`                     | Org ruleset                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `test-vercel-env.yml`, `test-dokku-config.yml` | Run on PRs that change the actions. One valid case with `validate-only` must succeed (proves `action.yml` loads), the invalid cases must fail                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

**Critical:** A reusable workflow only gets an environment secret if the caller passes it by name (or with `secrets: inherit`), even though the calling job cannot read it itself. Otherwise the value is an empty string, with no error. Always pass it by name, e.g. `DEPLOYMENT_TRIGGER: ${{ secrets.DEPLOYMENT_TRIGGER }}`.

## Platform recipes

### Dokku (nmh-nettsted-2020, statskog-nettsted-2019)

```yaml
jobs:
  deploy:
    uses: tryhuset/org-policies/.github/workflows/dokku-deploy.yml@main
    with:
      environment: production # staging + required-ref: refs/heads/develop for stage
      app-name: <dokku-app>
    secrets:
      AUDIT_APP_PRIVATE_KEY: ${{ secrets.AUDIT_APP_PRIVATE_KEY }}
      DOKKU_SSH_PRIVATE_KEY: ${{ secrets.DOKKU_SSH_PRIVATE_KEY }}
```

- The server comes from the org variables `DOKKU_SERVER_PROD` and `DOKKU_SERVER_STAGE`. A repository or environment can override with `DOKKU_SERVER`.
- `DOKKU_KNOWN_HOSTS` is an optional org variable. With `ProxyJump` the runner verifies both hosts itself; `known_hosts` on the jump host is not used. Build the lines from `/etc/ssh/ssh_host_{ecdsa,ed25519,rsa}_key.pub` as `hostname type base64`. List the short name and the full name separated by a comma, e.g. `no10334v-trydig-test10,no10334v-trydig-test10.try.uph.no ssh-ed25519 AAAA…`. The error "No ED25519 host key is known for X" means the name does not match the value in the variable.
- Rollback: _Re-run all jobs_ on the last successful run. It pushes the original commit with `--force`.
- Config vars: a `config` job before `deploy` that calls `dokku-config.yml` (see `examples/dokku-deploy-with-config.yml`), with workflow-level `concurrency` (`cancel-in-progress: false`) so two runs do not mix config and code. Do not set config in the deploy job.

**Self-hosted runner `dokku-upheads`** (runner group `dokku-deploy`, direct network access to Dokku). Opt-in per repository while repositories are migrated; the defaults stay `ubuntu-latest` + jump host until every repository has moved, then the jump host is removed:

```yaml
deploy:
  uses: tryhuset/org-policies/.github/workflows/dokku-deploy.yml@main
  with:
    environment: production
    app-name: <dokku-app>
    runs-on: '["self-hosted","dokku-upheads"]'
    jump-host: ""
# The same two lines on the config job (dokku-config.yml)
```

- Migrate one repository at a time: add it to the runner group (or the job waits in the queue forever), add the two lines, test stage, then prod.
- `DOKKU_KNOWN_HOSTS` must list the Dokku hosts under the names in `DOKKU_SERVER_PROD`/`DOKKU_SERVER_STAGE`. actionlint needs the label in `.github/actionlint.yaml` (see `examples/actionlint.yaml`). The audit job still runs on `ubuntu-latest`.
- "Selected workflows" exists on the runner group. Set it to `dokku-deploy.yml` and `dokku-config.yml` in org-policies (`@refs/heads/main`), but only once no repository runs its own config job on the runner. Then test that an ordinary workflow with `runs-on: dokku-upheads` is refused.
- Also: ephemeral runner (`dokku-config` passes base64 values as `ssh` arguments, visible briefly to other processes), private repositories only, a named owner for patching.

### Laravel Forge (DigitalOcean)

```yaml
backend-deploy:
  needs: [backend]
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  uses: tryhuset/org-policies/.github/workflows/forge-deploy.yml@main
  with:
    environment: backend-production
    version-url: https://<site>/version.txt
  secrets:
    AUDIT_APP_PRIVATE_KEY: ${{ secrets.AUDIT_APP_PRIVATE_KEY }}
    DEPLOYMENT_TRIGGER: ${{ secrets.DEPLOYMENT_TRIGGER }}
```

- In Forge: Quick Deploy is OFF. The last line of the deploy script is `git rev-parse HEAD > public/version.txt` (Craft: `web/version.txt`), not `$FORGE_DEPLOY_COMMIT`.
- `DEPLOYMENT_TRIGGER` is an environment secret, and the environment has the branch policy `main`.
- The webhook is called with `curl --fail-with-body`. The job waits until `version.txt` shows the commit, or a newer one that includes it (compare API, status `ahead`).
- Rollback: revert PR only. Forge always pulls `HEAD`.

### Vercel (ramirent-usertool)

- `ci.yml`: "Build and test" (lint, typecheck, test, build) and "Security audit" (`npm audit --omit=dev --audit-level=high`) on PRs and push to `main`.
- `vercel-deployment-check.yml`: push to `main`, the job `Audit` calls `audit-check`.
- In Vercel, per project: Production Branch `main`, automatic production aliasing on, Deployment Checks "Build and test" and "Audit / audit-check". The build check must run again after the merge, because squash creates a new commit.
- "Security audit" must _not_ be a Deployment Check. The production gate follows `audit-check` (critical).
- Environment variables live in Vercel. Secrets needed to build in CI get a placeholder.
- No preview builds for Dependabot branches, in `vercel.json` at the repository root: `{"git": {"deploymentEnabled": {"dependabot/**": false}}}` (minimatch). Vercel builds on every push, not on the PR, so draft PRs save nothing. CI in GitHub Actions still tests Dependabot PRs. For a monorepo, also consider Ignored Build Step per app folder (a skipped build still counts as a deployment against quota and concurrency).

### Monorepo with a Vercel frontend and a Forge backend (tre-bergen, nsr-stem-leksehjelp)

- `paths` (dorny/paths-filter) selects `backend` and/or `frontend`. `.github/**` triggers both.
- "CI guard": `if: always()`, `needs: [paths, backend, frontend]`, fails on `contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')`. It is the only required check.
- Vercel Deployment Checks: "CI guard" and "Audit / audit-check". Backend deploy through `forge-deploy.yml` with `needs: [backend]`.
- Not covered: Vercel can move the frontend to production before Forge has finished.

### Turborepo with pnpm (stem-pluss-matrix)

As for Vercel, with `pnpm/action-setup` (reads `packageManager`), `cache: pnpm`, `pnpm install --frozen-lockfile`, `pnpm turbo run check-types build` (add `test` only if the task exists in `turbo.json`), and `pnpm audit --prod --audit-level high`. No CI guard needed. One Vercel project per app, with Deployment Checks in each. Agree how migrations are run against the production database.

### Azure Static Web Apps (trydig-playbook, reference)

Build, upload `dist` as an artifact, `audit-check`, deploy with `Azure/static-web-apps-deploy` (`skip_app_build: true`). `AZURE_STATIC_WEB_APPS_API_TOKEN` is an environment secret in `production` with the branch policy `main`. Rollback: _Re-run all jobs_ (the artifact is only kept for 1 day).

### Azure Functions with .NET (bnh-hubspot-2025)

- CI: `dotnet build`, and as "Security audit" `dotnet restore -p:NuGetAudit=true -p:NuGetAuditMode=all -warnaserror:NU1903,NU1904` (high and critical).
- Deploy: `workflow_dispatch` with a dev/prod choice. Build once. Prod has `needs: [build, audit]` and an environment with the branch policy `main`. Dev has no audit. Build on `ubuntu-latest`.
- Login: OIDC is the goal, with the federated credential `repo:tryhuset/<repo>:environment:<env>`. For now: `creds: ${{ secrets.AZURE_RBAC_CREDENTIALS }}` as an environment secret, one service principal per environment, with a role only on its own Function App.
- "Automatic Dependency Submission (NuGet)" from github-advanced-security[bot] is GitHub's own feature. It makes Dependabot alerts cover transitive packages too. Leave it on.
- Workflows generated by the Azure portal are deleted, together with their app registration and federated credential in Entra ID.

### Azure App Service (dipskundeportal, target)

Build once, deploy to a staging slot, swap to production, OIDC, environment with a branch policy, audit. Never a blob container with `--public-access blob` for deploy packages.

## Branch models and rulesets

| Model   | Repositories                                                                              | `main`                                       | `develop`                       |
| ------- | ----------------------------------------------------------------------------------------- | -------------------------------------------- | ------------------------------- |
| Trunk   | trydig-playbook, tre-bergen, nsr-stem, ramirent, apt-voice, try-backstage, oslobyleksikon | PR, squash only. Org ruleset "Trunk-modell"  | –                               |
| Develop | nmh, nsr-matrix, statskog                                                                 | Release PR from `develop`, merge commit only | Default branch, PR, squash only |

- Never rebase from `develop` to `main`. GitHub always creates new SHAs, and the branches drift apart.
- Never add a develop-model repository to "Trunk-modell". Squash and merge commit on `main` together leave no allowed merge method, because rules from several rulesets are combined and the most restrictive applies.
- Use explicit branch names, not `~DEFAULT_BRANCH`, in rulesets that set the merge method.
- A release PR is preferred over a promote workflow on Dokku, because Dokku rebuilds anyway. Fast-forward with `promote.yml` (oslobyleksikon) is a pilot.
- Dependabot alerts apply to the default branch. In the develop model an alert closes when the fix is on `develop`, before it is in production.
- Org rulesets select repositories by name. New repositories must be added manually.
- "Grunnmur" (PR required on the default branch and `main` for all repositories) has not been imported yet.

Repository ruleset for required checks:

```json
{
  "name": "Required checks",
  "target": "branch",
  "enforcement": "active",
  "conditions": {
    "ref_name": { "include": ["refs/heads/main"], "exclude": [] }
  },
  "bypass_actors": [],
  "rules": [
    {
      "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": false,
        "do_not_enforce_on_create": false,
        "required_status_checks": [
          { "context": "Build and test", "integration_id": 15368 },
          { "context": "Security audit", "integration_id": 15368 }
        ]
      }
    }
  ]
}
```

## Environments and secrets

```bash
REPO=tryhuset/<repo>; ENV=production; BRANCH=main
gh api -X PUT repos/$REPO/environments/$ENV --input - <<'EOF'
{ "deployment_branch_policy": { "protected_branches": false, "custom_branch_policies": true } }
EOF
gh api -X POST repos/$REPO/environments/$ENV/deployment-branch-policies -f name=$BRANCH -f type=branch
# Moving a secret: GitHub never shows the value, so get it from the source (Azure, Forge, etc.)
<source> | gh secret set NAME --env $ENV --repo $REPO
gh secret delete NAME --repo $REPO   # after a successful deploy
```

An environment secret takes precedence over a repository secret with the same name. Leave the environments Vercel creates (`Production`, `Preview`) alone. Name GitHub environments for Vercel `vercel-env-*`, not Production/Preview.

## Environment variables from 1Password (Vercel and Dokku)

- Pattern, Vercel: add the caller from the workflow template in `tryhuset/.github` (Actions → New workflow), a `workflow_dispatch` workflow that calls `vercel-env.yml`. Run it manually, not on push: Vercel reads env vars at build time, so a build started by the same push gets the old values. Redeploy if it cannot wait for the next deployment.
- Pattern, Dokku: call `dokku-config.yml`, which loads the whole 1Password Environment and sets every variable. Not yet verified on GitHub: that `steps.op.outputs` holds exactly the Environment's variables and nothing else (check the names in the step summary on the first run).
- Pin: `1password/load-secrets-action@70062d7a876d3eb6334754fa26efd2fbd90c32f2 # v5.0.1`, with `export-env: false` so values only exist as step outputs.
- Preferred auth: 1Password OIDC Credential Broker (public preview since 2026-07-28, EPM Business only, tested by Christopher). Variables `OP_WORKLOAD_ID` and `OP_ENVIRONMENT_ID`, secret `OP_INTEGRATION_KEY`, and `permissions: id-token: write` on that job only. The trust rule must be `repo:tryhuset/<repo>:environment:<env>`, so only that environment can fetch.
- Fallback: a service account token as an environment secret.
- Upsert only, for both Vercel and Dokku: a variable removed from the 1Password Environment stays on the target until someone deletes it there.
- `OP_INTEGRATION_KEY` is an org secret, the same everywhere, so the trust rule on the workload identity is the only per-environment control. Never widen it to make a run work.
- Every value in `config` must be a non-empty string. The actions fail on empty or missing values instead of blanking them on the target.

## Dependabot standard

```yaml
version: 2
updates:
  - package-ecosystem: npm # composer / nuget likewise
    directory: /
    schedule:
      { interval: weekly, day: monday, time: "06:00", timezone: Europe/Oslo }
    cooldown: { default-days: 5, semver-major-days: 14 }
    open-pull-requests-limit: 5
    commit-message: { prefix: "chore(deps)" }
    groups:
      minor-and-patch:
        applies-to: version-updates
        patterns: ["*"]
        update-types: [minor, patch]
  - package-ecosystem: github-actions
    directory: /
    schedule: { interval: monthly, timezone: Europe/Oslo }
    commit-message: { prefix: "chore(ci)" }
    groups: { actions: { patterns: ["*"] } }
    ignore:
      # Dependabot cannot read org-policies, and @main is always current
      - dependency-name: "tryhuset/org-policies*"
```

- Majors arrive one by one. `ignore` is only used for majors, with a comment on which migration must happen first.
- Packages that must be upgraded together get their own group, listed first (Dependabot uses the first group that matches).
- Develop model: `target-branch: develop`.
- Composer with craftcms: `registries` with `composer.craftcms.com`. Optionally `versioning-strategy: increase`.

## Pinned actions (as of 2026-11, verify with `git ls-remote --tags` before use)

| Action                       | SHA                                      | Version |
| ---------------------------- | ---------------------------------------- | ------- |
| actions/checkout             | 3d3c42e5aac5ba805825da76410c181273ba90b1 | v7.0.1  |
| actions/setup-node           | 949feb2413d6458794dcd2491c4babbbce0c15c1 | v7.1.0  |
| actions/upload-artifact      | cf430e030ddbb5b0abf93d22962f4752f3646cd9 | v7.0.2  |
| actions/download-artifact    | 9000827ccba6bdab643e8b6fd33ac0654aef8333 | v8.0.2  |
| actions/setup-dotnet         | a98b56852c35b8e3190ac28c8c2271da59106c68 | v6.0.0  |
| azure/login                  | a641126d1b8aa4d1fa005f4f92df94a3a4c4c906 | v3.1.0  |
| Azure/functions-action       | c5060b3b8bb1ebbcb531abd00c822ecbaa8ea656 | v1.5.7  |
| Azure/static-web-apps-deploy | 1a947af9992250f3bc2e68ad0754c0b0c11566c9 | v1      |
| shivammathur/setup-php       | eb7c497e18156a6bbabfef1d3a82760b9eda3962 | 2.40.0  |
| dorny/paths-filter           | ceb8a2b8f2d89434be7ff52d3de7ec3738c5cc9d | v4.0.3  |
| pnpm/action-setup            | 73e46992e05b19abd31f2f3c20e0e7370d762115 | v6.1.1  |

For annotated tags, use the commit SHA (`^{}`).

## Known pitfalls

- `curl` without `--fail` turns a failing webhook into a green job.
- A "CI guard" that lacks `needs: paths` and does not check `cancelled` can go green even though something failed.
- Renaming a job leaves PRs stuck on "Expected", and Vercel holds production back. Update rulesets and Deployment Checks at the same time.
- policy-lint only checks jobs with `environment:`. A deploy job without an environment (using repository secrets) passes without audit. Jobs calling `dokku-deploy.yml`/`forge-deploy.yml` are covered because those audit internally.
- Environment names in Dokku callers: only names in `non-production-environments` skip audit and go to the stage server. Any other name (e.g. `development`) is treated as production and deploys to the prod server. Check names before changing callers.
- dependency-review is green without Code Security on private repos. Do not count it as protection there; `audit-check` is the real gate.
- Repository secrets are a fallback for jobs with an environment. A job can work "by accident" on a repository secret that should have been an environment secret. Delete the repository secret after moving it.
- org-policies is consumed with `@main` by every deploy. Its ruleset "Handle codeowners" requires code owner review (CODEOWNERS `* @caalholm @eirikeikaas`), but stale reviews are not dismissed on push and last push approval is off, so a PR can change after approval.
- `secrets: inherit` gives the reusable workflow every secret. Pass them by name instead.
- Last known org defaults: `default_workflow_permissions: write` and `can_approve_pull_request_reviews: true`. The goal is `read` and `false`.
- Workflows generated by the Azure portal leave an app registration and a federated credential in Entra ID. Clean them up.
- Path-filter jobs only need `pull-requests: read`, and no larger runner.

## When something goes wrong (draft, not agreed)

- **Rollback** is a revert PR. In an emergency: Vercel rollback, or _Re-run all jobs_ on the last successful run (Dokku and Static Web Apps, not Forge). Database migrations are not rolled back.
- **Audit blocks:** Fix first. If that is not possible, dismiss the alert in Dependabot with a justification and a date for a new review (tech lead or the council). An `audit-ci` allowlist follows the same rule. Never remove `needs: audit`.
- **Actions is down:** Manual deploy only of code already merged to `main`, only by org admins or the council, announced in Slack. Run the normal workflow afterwards.
- **Ruleset bypass:** only in emergencies, or to fix a workflow that blocks itself. Reviewed monthly.

## Status as of 2026-12-08

- org-policies on `main`: actions pinned to SHA, `severity-threshold` in audit-check, `!cancelled()` handled in policy-lint, test workflows.
- In three PRs (not merged as of 2026-12-08; check `main` before relying on them): (1) `validate-only` + positive tests, policy-lint warning, Dependabot standard, `severity-threshold` in forge-deploy; (2) dokku-deploy audits all but the non-production list, script-based server choice, `severity-threshold`; (3) new `dokku-config.yml` and examples with opt-in runner.
- Open: dismiss stale reviews or last push approval on org-policies `main`, required checks on org-policies itself, migrating Dokku repositories to the runner, then "Selected workflows", ephemeral runner and owner, finally removing the jump host.
- Compliant: trydig-playbook, tre-bergen, nsr-stem-leksehjelp.
- Almost: ramirent (missing Required checks, the trunk ruleset and the ignore pattern), nmh and statskog (missing branch policies and Required checks; nmh is missing the Dependabot exception).
- Remaining: apt-voice-archive, nsr-matrix-ent3r, try-backstage and oslobyleksikon-no (dokku-deploy and the standard, or CI), dipskundeportal (two high-priority findings: public blob and production without controls), bnh-hubspot-2025 (proposal made), stem-pluss-matrix (proposal made).

## Sources

- https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments
- https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows
- https://docs.github.com/en/actions/reference/security/secure-use
- https://docs.github.com/en/enterprise-server@3.19/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets
- https://docs.github.com/en/enterprise-server@3.20/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github
- https://github.blog/changelog/2025-06-16-organization-rulesets-now-available-for-github-team-plans/
- https://docs.vercel.com/docs/deployment-checks
- https://vercel.com/docs/project-configuration/git-configuration
- https://vercel.com/docs/projects/project-configuration/ignored-build-step
- https://man.voidlinux.org/ssh_config
- https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect
- https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/secure-your-dependencies/submit-dependencies-automatically
- https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/manage-access
- https://github.blog/changelog/2022-03-21-github-actions-restrict-self-hosted-runner-groups-to-specific-workflows
- https://github.com/1Password/load-secrets-action
