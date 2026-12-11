---
name: "tryhuset-vercel-env-setup"
description: "Set up the Vercel Env flow (Vercel env vars from 1Password via tryhuset/org-policies) in a tryhuset repository: check status, do the GitHub steps with gh, list the Vercel and 1Password steps."
---

# Set up Vercel Env in a tryhuset repository

Use this skill when a repository deployed by the Vercel GitHub App should get its env vars from 1Password through the shared workflow `tryhuset/org-policies/.github/workflows/vercel-env.yml`. Reply in the language the user writes in. The general standard is in the skill `tryhuset-github-standard`.

## Working rules

- **Read-only by default.** `gh api` GET calls, `gh secret list`, `gh variable list` and reading files are fine.
- **Ask before anything that writes**, and show the command first: creating environments, branch policies, variables, branches, commits, pushes, PRs and workflow runs. One explicit yes per action.
- **Never handle secret values.** Do not ask the user to paste the Vercel token into the chat. Give them the command to run themselves (in Claude Code: prefix it with `!`), so `gh` prompts for the value.
- Values that are not secret (project ID, `OP_ENVIRONMENT_ID`, `OP_WORKLOAD_ID`) may be pasted and set by you.
- Say which steps you could not verify (Vercel and 1Password are not reachable from `gh`).

## Already in place (org level, do not redo)

- Org secrets `OP_INTEGRATION_KEY` and `AUDIT_APP_PRIVATE_KEY`, and the org variable `VERCEL_TEAM_ID`, with access for the org's repositories.
- The workflow template "Vercel Env" in `tryhuset/.github/workflow-templates/`.
- Only set `VERCEL_TEAM_ID` on the repository if the project belongs to another Vercel team.

## 1. Status check (always first)

```bash
REPO=tryhuset/<repo>
DEF=$(gh api repos/$REPO --jq .default_branch); echo "default branch: $DEF"
for env in vercel-env-preview vercel-env-production; do
  echo "== $env"
  gh api repos/$REPO/environments/$env --jq '{branch_policy: .deployment_branch_policy}' 2>/dev/null || { echo "missing"; continue; }
  gh api repos/$REPO/environments/$env/deployment-branch-policies --jq '[.branch_policies[].name]'
  gh secret list --repo $REPO --env $env
  gh variable list --repo $REPO --env $env
done
echo "== repository"; gh variable list --repo $REPO; gh secret list --repo $REPO
for ref in "$DEF" main; do
  gh api "repos/$REPO/contents/.github/workflows/vercel-env.yml?ref=$ref" --jq .path >/dev/null 2>&1 \
    && echo "workflow on $ref: yes" || echo "workflow on $ref: no"
done
```

Show the result as a checklist with the steps below, ticked or not. Flag a repository secret `VERCEL_TOKEN`: it should be an environment secret, and the repository one deleted once the environments have theirs.

## 2. Steps

| #   | Step                                                                                                                                                                                                                          | Who                                |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| 1   | In Vercel, create a token scoped to this project, with an expiry date                                                                                                                                                         | User (Vercel)                      |
| 2   | Save the Project ID (Project Settings → General) as the repository variable `VERCEL_PROJECT_ID`. If the repository is linked, it is also in `.vercel/project.json` (`projectId`)                                              | Claude, after a yes                |
| 3   | Create the environments `vercel-env-preview` and `vercel-env-production`, with deployment branches: production → `main`, preview → the default branch                                                                         | Claude, after a yes                |
| 4   | Save the Vercel token as the environment secret `VERCEL_TOKEN` in both environments                                                                                                                                           | User runs the command              |
| 5   | In 1Password App, create one Environment per target (preview, production) and add the secrets. Only secrets: short plain values like `true` would be masked everywhere in the logs; those go in `config` in the workflow file | User (1Password)                   |
| 6   | In each 1Password Environment, connect GitHub with the repository and the matching GitHub environment. The trust rule must be exactly `repo:tryhuset/<repo>:environment:<env>`. Open "Setup details"                          | User (1Password)                   |
| 7   | Save `OP_ENVIRONMENT_ID` and `OP_WORKLOAD_ID` from the setup details as environment variables (not secrets) in each GitHub environment                                                                                        | Claude, after the user pastes them |
| 8   | Add `.github/workflows/vercel-env.yml` from the template, set the plain values in `config`, open a PR to the default branch. Develop model: it must also reach `main` via the release PR before production can run            | Claude, after a yes                |
| 9   | Run preview, check the result, then production                                                                                                                                                                                | Claude, after a yes                |

### Commands

Step 2:

```bash
gh variable set VERCEL_PROJECT_ID --repo $REPO --body "prj_..."
```

Step 3 (`PUT` overwrites the environment's protection settings: check the status first):

```bash
for pair in "vercel-env-production main" "vercel-env-preview $DEF"; do
  set -- $pair
  gh api -X PUT repos/$REPO/environments/$1 --input - <<'EOF'
{ "deployment_branch_policy": { "protected_branches": false, "custom_branch_policies": true } }
EOF
  gh api -X POST repos/$REPO/environments/$1/deployment-branch-policies -f name=$2 -f type=branch
done
```

Step 4 (the user runs these; `gh` prompts for the value):

```bash
gh secret set VERCEL_TOKEN --repo tryhuset/<repo> --env vercel-env-preview
gh secret set VERCEL_TOKEN --repo tryhuset/<repo> --env vercel-env-production
```

Step 7:

```bash
gh variable set OP_ENVIRONMENT_ID --repo $REPO --env vercel-env-preview --body "..."
gh variable set OP_WORKLOAD_ID --repo $REPO --env vercel-env-preview --body "..."
# the same for vercel-env-production, with its own values
```

Step 8: find the template, replace the placeholder, and work on a branch in a local clone:

```bash
gh api repos/tryhuset/.github/contents/workflow-templates --jq '.[].name'
gh api "repos/tryhuset/.github/contents/workflow-templates/vercel-env.yml" -H "Accept: application/vnd.github.raw" \
  | sed "s/\$default-branch/$DEF/g" > .github/workflows/vercel-env.yml
```

Ask the user which plain values belong in `config` for each target (or remove `config`), and remove the example `APP_ENV` if it is not used. Validate with `actionlint` before committing. Then branch, commit, push and `gh pr create --base $DEF`, each after a yes.

Step 9 (after the PR is merged):

```bash
gh workflow run vercel-env.yml --repo $REPO --ref $DEF -f target=preview
gh run watch --repo $REPO
gh run view --repo $REPO --log | grep -i -E 'set [0-9]+|error'
```

Check that only the expected variable names were set. Then production with `--ref main -f target=production` (it runs the audit check first).

## After setup, tell the user

- Values take effect on the next deployment for the target. Redeploy in Vercel if it cannot wait.
- Removing a variable from 1Password does not remove it from Vercel. Delete it there by hand.
- Variables already set by hand in Vercel are overwritten when 1Password has the same name, and left alone otherwise.
- Run the workflow manually after changing 1Password, never on push.

## Pitfalls

- Do not name the GitHub environments `Production` or `Preview`: the Vercel app owns those, and names are not case-sensitive.
- A repository with several Vercel projects needs one set of environments and 1Password Environments per project. The workflow reads one `VERCEL_PROJECT_ID`.
- An empty `VERCEL_TOKEN` or `OP_*` value fails the first step with a message naming it. A missing `id-token: write` on the caller job makes the run fail at startup.
- `workflow_dispatch` only lists the workflow once the file is on the default branch.
