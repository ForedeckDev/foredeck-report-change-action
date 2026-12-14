# Foredeck report-change

Reports every pull request to [Foredeck](https://foredeck.ai) as a **Change**: who wrote it (a person, an agent or
both), its CI results, the deploys that shipped it and what it reverts. Foredeck then follows each Change into
production and records its outcome (`survived`, `regressed`, `rolled_back`, `reverted`, `turned_off` or
`unobserved`).

The Action reads from GitHub and writes only to Foredeck. It needs read-only permissions. It never comments on a
pull request, sets a commit status, or checks out or runs a pull request's code.

It can also show what your `foredeck.yaml` would change in Foredeck, and apply it after a merge
([Config as code](#config-as-code)). That's off unless you add it.

You need a Foredeck account and an API key. Foredeck is invite-only for now: ask for access at
[foredeck.ai](https://foredeck.ai). Without a key the Action prints a notice and sends nothing (`config-sync` fails).

## Set up a repo

1. In Foredeck, open the project this repo reports to, then **Settings**, then **API keys**, and create a **project**
   server key (`fd_server_...`) there, not an organization key. Tick nothing:
   reporting needs no scope. Tick **Work write** (the `tasks:write` scope) only if pull requests should link to
   Foredeck tasks and close them. The key is shown once.
2. Add it to the repo as an Actions secret named `FOREDECK_API_KEY` (**Settings → Secrets and variables → Actions**,
   or `gh secret set FOREDECK_API_KEY`).
3. Add this workflow on your default branch.

```yaml
# .github/workflows/foredeck.yml
name: foredeck
on:
  pull_request:
    types: [opened, reopened, synchronize, edited, ready_for_review, closed]
  push:
    branches: [main]            # your default branch
  deployment_status:

permissions:
  contents: read
  pull-requests: read
  checks: read
  actions: read
  deployments: read

jobs:
  report:
    # Only a successful deployment is reported, so skip the others.
    if: github.event_name != 'deployment_status' || github.event.deployment_status.state == 'success'
    runs-on: ubuntu-latest
    steps:
      - uses: ForedeckDev/foredeck-report-change-action@v1   # better: a full commit SHA, see "Pin it"
        with:
          api-key: ${{ secrets.FOREDECK_API_KEY }}
```

What each trigger does:

- **`pull_request`** reports the Change when a pull request opens, changes or closes. When one merges, the run
  also records the CI results on its last commit.
- **`push`** to the default branch reports the pull requests that contain the pushed commit. It catches a merge the
  `pull_request` run couldn't report, such as a fork's pull request, which runs without your secret.
- **`deployment_status`** reports a deploy marker when a GitHub Deployment succeeds, with the commits it shipped.
  The marker's service is the repository's name in lowercase; set `service` to name another, or several.

Whether that's all you need depends on how the repo deploys:

| How the repo deploys | What to add |
|---|---|
| An outside app (Vercel, Render and others) creates GitHub Deployments | Nothing, when Foredeck counts its production environment's name (below) |
| A deploy job in GitHub Actions | A `command: deploy` step in that job ([Deploys](#deploys)). GitHub doesn't start other workflows for a Deployment a job creates |
| No GitHub Deployments | The same step, and a recorded Deployment per release, or each marker carries one commit ([Deploys](#deploys)) |

A deploy counts as a production deploy when the service's production environments in Foredeck name its
environment. For a service that names none, it counts when the environment is `production`, `prod` or
`default`. Environment names aren't case-sensitive: `Production` and `production` are one environment, and
Foredeck shows names in lowercase. Different names, such as `prod` and `production`, stay different. For any
other name except `staging`, the run's summary says so.

Open a pull request. The run's summary shows the Change it reported, and the Change appears in Foredeck. To try it
without sending anything, set `dry-run: true`: the Action prints what it would send.

To link a pull request to a Foredeck task, put `Completes F-12` on its own line in the pull request's description.

### Pin it

**Pin the Action to a full commit SHA.** A tag can be moved; a commit can't. `v1` moves to each new 1.x release, so
`@v1` runs whatever we release next.

```yaml
      - uses: ForedeckDev/foredeck-report-change-action@<full commit SHA>   # v1.1.0
```

Each release on the [releases page](https://github.com/ForedeckDev/foredeck-report-change-action/releases) names its
commit. Or look it up:

```sh
git ls-remote https://github.com/ForedeckDev/foredeck-report-change-action refs/tags/v1.1.0
```

`dist/index.js` is committed and not minified, so the code at the commit you pin is the code that runs, and you can
read it. Dependabot and Renovate both update SHA-pinned actions.

### Permissions

```yaml
permissions:
  contents: read
  pull-requests: read
  checks: read
  actions: read         # only for a merge's CI results
  deployments: read     # only for deploys
```

All read-only. The Action needs no write permission on the repo, and `github-token` defaults to the workflow's own
token with these permissions.

### Requirements

- GitHub-hosted runners work as they are. The Action runs on Node 24 (`node24`), so a self-hosted runner needs
  Actions Runner 2.327.1 or later.
- The runner must reach `https://foredeck.ai` and the GitHub API.
- The config commands need `git` on the runner.

## What it reports

| Event | `command` (auto) | Sends |
|---|---|---|
| `pull_request`, `pull_request_target` (opened, reopened, synchronize, edited, ready_for_review, closed) | `change` | The Change: the live status (`proposed`, `closed` or `merged`), who wrote it, commit SHAs, timestamps |
| The same event, when the pull request closes merged | `change` | Also the CI results on its head commit: one verdict per completed GitHub Actions workflow run, never this workflow's own, and one per completed check run from another CI app. Only with `command: auto`. Needs `actions: read` and `checks: read`; without one, the merge and the other results are still reported, with a warning (with `fail-on-error: true`, the step fails after reporting them) |
| `push` | `change` | The pull requests that contain the pushed commit |
| `workflow_run` (completed) | `verdicts` | The pull request's Change, then one verdict per run attempt: `success` is `pass`; `failure`, `timed_out` and `startup_failure` are `fail`. Cancelled, skipped, neutral and similar send nothing |
| `check_suite` (completed, third-party CI) | `verdicts` | One verdict per completed check run in the suite. GitHub Actions suites are left to `workflow_run` |
| `deployment_status` (`success` only) | `deploy` | One deploy marker per `service`, with every commit since the previous successful Deployment to the same environment (at most 1000) |
| A pull request that merges and reverts something | `change` | `reverts`: from `This reverts commit <sha>` lines and `Reverts owner/repo#n` in the description |
| A pull request whose description has a `Completes F-12` line | `change` | The task keys named (at most 20), so Foredeck links the Change to the task and closes it on merge. Needs **Work write** on the key |
| The same pull request, when that task has a Flag | `change` | The Flag's key, read from Foredeck, so the Flag lists the Changes it guarded |
| A pull request merged into the default branch, with `scan-code-refs: true` | `change` | Where code reads each of your Flag keys ([below](#where-code-reads-a-flag)) |

Status comes from the live pull request, never from the event payload, so a late or re-delivered event can't reopen
a closed pull request. Verdict ids are built from the run's id and attempt, so a re-delivery records once.

On `workflow_dispatch` or `schedule`, set `command` yourself:

- `change` reports the pull requests that contain `GITHUB_SHA`.
- `verdicts` records the completed check runs on that commit, skipping this run's own jobs.
- `deploy` sends a marker for `GITHUB_SHA`, or the `sha` input, to the `env` input.

### CI results

With `command: auto`, a pull request that merges gets the CI results on its last commit with no extra trigger:
every GitHub Actions workflow that ran on it, and other CI apps' check runs. Not recorded: a run that hasn't
finished when the pull request merges, a merge queue's runs, which are on the queue's commit, and anything for a
pull request whose run has no secret, such as a fork's or Dependabot's. The `push` run reports that Change, without
CI results.

To record every CI run as it finishes, including runs on pull requests that never merge, also add a `workflow_run`
trigger naming your CI workflows. Both send the same id and time for a run, so Foredeck keeps one.

```yaml
on:
  workflow_run:
    workflows: [test]            # your CI workflow names
    types: [completed]
```

`workflow_run` and `check_suite` only fire from the workflow file on the default branch. `check_suite` doesn't fire
for suites GitHub Actions creates, which is why Actions CI is covered by `workflow_run`.

To spend one job per pull request instead of one per event, report only when it closes:

```yaml
on:
  pull_request:
    types: [closed]
# ...
        with:
          api-key: ${{ secrets.FOREDECK_API_KEY }}
          command: verdicts      # reports the Change, then the check runs on its head commit
```

The cost is that an open pull request isn't in Foredeck until it closes.

### Fork pull requests

On `pull_request`, GitHub withholds secrets from a fork's pull request. The Action sees no `api-key`, prints a notice
and sends nothing. The `push` trigger reports it once it merges. To report a fork's pull request while it's open,
use `pull_request_target`, which runs in your repo's context with secrets:

> **Never pair `pull_request_target` with a checkout of the pull request's head**
> (`ref: ${{ github.event.pull_request.head.sha }}`) **or any step that runs its code.** That hands untrusted code
> your secrets. The Action only reads GitHub's API, so the job needs no checkout at all.

## Deploys

A deploy reaches Foredeck from a GitHub Deployment's `deployment_status`, as in the workflow above, or from your
deploy job with `command: deploy`:

```yaml
      # ... your deploy steps ...
      - uses: ForedeckDev/foredeck-report-change-action@v1
        with:
          command: deploy
          env: production
          service: web,api                  # one marker per service
          api-key: ${{ secrets.FOREDECK_API_KEY }}
```

A Deployment created with a workflow's `GITHUB_TOKEN` doesn't start other workflows. If your deploy job creates the
Deployment that way, report from that job with `command: deploy`.

The marker's commits run from the previous successful Deployment to the same environment. Without GitHub
Deployments, every marker carries its own commit only. To get the range, record a Deployment per release:

```yaml
jobs:
  release:
    environment:
      name: production
      deployment: false                  # no Deployment at the commit the workflow ran from
    permissions: { contents: read, deployments: write }
    steps:
      # ... deploy inputs.sha ...
      - name: Record the Deployment         # the next marker's commit range starts here
        env: { GH_TOKEN: '${{ github.token }}', SHA: '${{ inputs.sha }}' }
        run: |
          id=$(gh api "repos/$GITHUB_REPOSITORY/deployments" -X POST -f ref="$SHA" -f environment=production \
            -F auto_merge=false -F 'required_contexts[]' -q .id)
          gh api "repos/$GITHUB_REPOSITORY/deployments/$id/statuses" -X POST -f state=success
      - uses: ForedeckDev/foredeck-report-change-action@v1
        with:
          command: deploy
          env: production
          sha: ${{ inputs.sha }}           # the commit you deployed, full 40-character SHA
          service: web,api
          api-key: ${{ secrets.FOREDECK_API_KEY }}
```

That job writes Deployments with its own `gh` step; the Action still only reads.

**Pass `sha` when the workflow deploys a different commit than it runs from.** A workflow you start by hand runs
from the branch you pick, so `GITHUB_SHA` is that branch's tip. If you deploy an older commit, as in a rollback,
`GITHUB_SHA` names the wrong one and the rollback looks like a forward deploy. A deploy whose `sha` is behind the
previous Deployment sends that commit only.

### Report a rollback

`command: rollback` tells Foredeck you rolled back, so the failure is fed back to the Change that caused it. `auto`
never picks it. Put the step after the one that rolls back.

```yaml
on:
  workflow_dispatch:
    inputs:
      version: { description: "Version to roll back to", required: true }
      reason: { description: "Why", required: true }
jobs:
  rollback:
    environment: production              # required reviewers guard the control key
    runs-on: ubuntu-latest
    steps:
      # ... roll back to inputs.version ...
      - uses: ForedeckDev/foredeck-report-change-action@v1
        with:
          command: rollback
          service: web,api               # one report per service
          env: production
          to-version: ${{ inputs.version }}
          reason: ${{ inputs.reason }}
          api-key: ${{ secrets.FOREDECK_CONTROL_KEY }}   # factory:control, this job only
```

- **The key** needs the `factory:control` scope (a 403 otherwise). Keep it in its own secret, used only by the
  rollback job. With no `api-key`, this command warns instead of printing a notice, so an unset secret doesn't stay
  quiet.
- **`to-version`:** send it. Without it Foredeck takes the latest deploy as the one undone, and may wait up to an
  hour for its marker. The step warns.
- **`reason`** (required) is sent as typed, cut to 500 characters. Pass a `workflow_dispatch` input, and never paste
  a secret into it.
- **The id:** the report's id is `<external-id, or gha-<run id>>-<16 hex of env and service>`, so each service and
  environment has its own, and a re-run updates the same failure. A 409 means the id was used for another service or
  environment: set a different `external-id`.
- **Output:** `failure-id`, the first report's id.

## Config as code

If you keep Flags, experiments, monitors, log-based metrics or SLOs in a `foredeck.yaml`, two commands run it from CI:

- **`config-plan`** shows on a pull request what merging would change. It changes nothing.
- **`config-sync`** applies the file after the merge, as `foredeck sync` does.

`auto` never picks either one.

```yaml
# .github/workflows/foredeck-config.yml
name: foredeck-config
on:
  pull_request:
  push:
    branches: [main]            # your default branch
  workflow_dispatch:

permissions:
  contents: read

jobs:
  plan:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ForedeckDev/foredeck-report-change-action@v1   # better: a full commit SHA
        with:
          command: config-plan
          api-key: ${{ secrets.FOREDECK_API_KEY }}           # a server key with nothing ticked

  sync:
    if: github.event_name != 'pull_request'
    runs-on: ubuntu-latest
    environment: foredeck-config                             # holds the config:write key
    concurrency:
      group: foredeck-config-sync
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v4
      - uses: ForedeckDev/foredeck-report-change-action@v1
        with:
          command: config-sync
          api-key: ${{ secrets.FOREDECK_CONFIG_KEY }}
```

**The sync key can change production:** it can turn Flags on and off and edit monitors. Create a server key with
**Config write** ticked (the `config:write` scope), and keep it in a [GitHub environment](https://docs.github.com/actions/deployment/targeting-different-environments/using-environments-for-deployment)
limited to your default branch, as above. On a private repository, environments need a paid GitHub plan. Never give it to the plan job. What a merge can change is decided by who
reviews the file.

| | `config-plan` | `config-sync` |
|---|---|---|
| Runs on | `pull_request`, or where `config-sync` runs | A push to the default branch, or `workflow_dispatch` from it. It fails on any other event |
| Key | A server key with no scope | `config:write` |
| No key, as on a fork's pull request | A notice, and it passes | Fails |
| A bad file, a channel or Flag that doesn't exist, an API error | Fails | Fails. With any of these in the plan, nothing is applied |
| Changes to make | Passes | Applies them, and fails if any didn't apply |
| A conflict: edited in the app since the last sync, another file's monitor or log-based metric, or one made in the app that `managed: true` would change | Passes, with a warning | Applies the rest, then fails |
| In the file, but made in the app | A warning. Sync skips it until you set `managed: true` on it | The same |
| `dry-run: true` | No difference | Only the plan |

- **Only the newest commit is applied.** `config-sync` fails when the default branch has moved past the run's commit,
  so re-running an old job can't put an old file back. Don't filter the `push` trigger by `paths`: a later commit that
  doesn't touch the file would skip the sync that should have applied it. A push made with a workflow's own
  `GITHUB_TOKEN`, or marked `[skip ci]`, starts no sync: run this workflow by hand from the default branch after one.
- **The summary and the log name what's in the file,** with old and new values, including for things made in the app. **On a
  public repository, anyone can read it.** It leaves out a variation's `config`, your account's id, and who edited what.
- **SLOs and production environments** are listed as declared, not compared. `config-sync` applies them.
- **Nothing is deleted** unless you set `config-prune: true`, which deletes monitors the file created and no longer
  declares.
- **A new Flag that a new monitor rolls back** has to merge first: the plan fails until the Flag exists.
- **Keep each Flag in one file.** Two files that name the same Flag for one service overwrite each other.
- **Some Flag changes need a person,** whatever the key's scope: for a Flag that guards a task or runs an experiment,
  turning it on in production beyond its cohort, changing its variations, or restoring it. The plan can't tell, so the
  sync fails on it. Make that change in the app.
- **Don't change `env`,** in the file or the workflow, once it's synced: it can point the file's monitors at another
  environment.
- **The file** must be a regular file under 1 MB inside the checkout. For one that isn't at the top, set `config-file`.

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `api-key` | none | Foredeck **server** key, from a secret. Masked in logs. Empty means a notice, no calls, and the step passes, except for `config-sync`, which fails |
| `api-url` | `https://foredeck.ai/api/events` | Foredeck's events API. Leave it unset unless Foredeck gave you another URL |
| `github-token` | `${{ github.token }}` | Read-only token for GitHub's API |
| `command` | `auto` | `auto`, `change`, `verdicts`, `deploy`, `rollback`, `config-plan` or `config-sync`. `auto` never picks the last three; it picks from the event ([What it reports](#what-it-reports)) |
| `pipeline` | none | A name for the pipeline that produced the Change, stamped on it |
| `services` | none | Comma list of the services the Change touches, sent on the Change |
| `service` | the repository's name in lowercase, for a deploy marker | Deploy marker service. A comma list sends one marker per service with the same commits. For `rollback`, the services rolled back (required) |
| `env` | the Deployment's environment | Deploy marker environment. Required for `command: deploy` outside `deployment_status`, and for `rollback`. For the config commands, the file's environment to use (default: the file's `env`) |
| `version` | 12-character short SHA | Deploy marker version |
| `sha` | the Deployment's SHA, else `GITHUB_SHA` | The commit you deployed, as a full 40-character SHA |
| `to-version` | none | `rollback`: the version rolled back to |
| `reason` | none | `rollback` (required): why, cut to 500 characters |
| `external-id` | `gha-<run id>` | `rollback`: the base of the report's id |
| `branch-prefixes` | none | JSON `{"prefix/": {"agent_vendor": "...", "agent_name": "..."}}`, added to the built-in branch prefixes |
| `prompt-version` | none | Your own prompt version for agent Changes, sent as it is (trimmed, at most 256 characters). Overrides the fingerprint. Never sent on a human Change |
| `prompt-fingerprint` | `true` | With no `prompt-version`, send a hash of the agent's instruction files ([below](#prompt-version)). `false` reads and sends nothing |
| `scan-code-refs` | `false` | On a pull request merged into the default branch, report where code reads each Flag key ([below](#where-code-reads-a-flag)) |
| `config-file` | `foredeck.yaml`, `foredeck.yml` or `foredeck.json` | Config commands: the file, from the top of the checkout |
| `config-prune` | `false` | Config commands: also delete monitors this file created and no longer declares |
| `project` | the key's own | The project's id (not its slug), sent with every request. Only an organization key needs it: a project key already names its project |
| `experiments-url` | `https://foredeck.ai/api/experiments` | Config commands: Foredeck's experiment API. Set it when you set `api-url`, and leave it unset otherwise |
| `fail-on-error` | `false` | Fail the step when reporting fails. By default a failed report is a warning and the workflow continues. A refused key (400 `project_required`, 401, 403, 409 `no_projects`) and the config commands always fail the step |
| `dry-run` | `false` | Build and print everything; send nothing to Foredeck. Works without `api-key`, except for the config commands |

## Outputs

`change-id`, `author-kind` (`human`, `agent` or `mixed`), `agent-name`, `status`, `verdicts` (how many were
recorded), `deploy-commits` (commits sent per marker), `prompt-version` (the value sent on the first Change, empty
when none) and `failure-id` (`rollback`: the first report's id).

## Who wrote it

The Action works out on the runner whether a person, an agent or both wrote a pull request, from each commit's
trailers (`Co-Authored-By:`, `Assisted-by:`, `Generated-by:`), the commit author, and the branch name. Known agents
(Claude Code, Codex, Copilot, Cursor, Devin, aider, Jules, Amazon Q and others) map to a fixed vendor and name.
`branch-prefixes` adds your own: `{"devin/": {"agent_vendor": "cognition", "agent_name": "devin"}}`.

It reads the pull request's first 250 commits, GitHub's limit for that list. Past that, the Change says its
attribution was cut short.

## Prompt version

On an agent's pull request, the Action sends `prompt_version`, so you can compare Changes by the instructions the
agent had.

- **What's hashed:** your repo's agent instruction files as committed at the pull request's merge base, the same
  set whichever agent wrote it: every `CLAUDE.md`, `AGENTS.md` and `GEMINI.md` in any folder; everything under the
  root `.claude/`, `.cursor/` and `.github/instructions/`; and the root `.mcp.json` and
  `.github/copilot-instructions.md`. So an edit to any of them changes the value for every agent. Line endings,
  trailing spaces and a BOM don't change the hash. The files are read through GitHub's API at the merge base, never
  from the pull request's code, so it's safe on `pull_request_target` and needs only `contents: read`.
- **The value:** `r-` and 12 hex characters. It equals the repo hash `foredeck work run` reports, including the
  include and exclude globs in your team's Work settings. The Action reads those two lists from Foredeck once per
  run. If that read fails, it sends no value and warns.
- **Only the hash is sent.** No file path, size or content leaves the runner. Someone who can read your Changes
  could confirm a guess at a file (a public template's `CLAUDE.md`, say) by hashing it.
- **Precedence:** Foredeck keeps a value from `foredeck work run`, the Foredeck plugin or your own `prompt-version`
  over the fingerprint. The fingerprint only fills an empty value, or replaces an older fingerprint.
- **When:** on a pull request's `opened`, `synchronize`, `reopened` and `closed`, and in push mode. Every pull
  request attributed to an agent gets one, whichever agent it is. Human pull requests get none.
- **Limits:** no value when GitHub can't list the whole tree, past 100 instruction files or 12 MB, or when a read
  fails. The 100 counts every agent's files together, so a repo that was under it for one agent can be over it
  now: leave some out with your team's globs. That's a warning, never a failed step.

## Where code reads a Flag

With `scan-code-refs: true`, a merged pull request also scans the checked-out tree for every Flag key in your
account and reports each place one appears in quotes or backticks (`'checkout.v2'`, `"checkout.v2"` or
`` `checkout.v2` ``). Foredeck's Flags page shows them. It's off by default. Run it on merges into your default
branch, after a checkout of that branch:

```yaml
- uses: actions/checkout@v4
- uses: ForedeckDev/foredeck-report-change-action@v1
  with:
    api-key: ${{ secrets.FOREDECK_API_KEY }}
    scan-code-refs: ${{ github.event.pull_request.merged && github.event.pull_request.base.ref == github.event.repository.default_branch }}
```

It skips `.git`, `node_modules`, `dist`, `build`, `.next`, `vendor`, binaries and files over 1 MB. It stops at 20,000
files or 5,000 references and marks the scan cut short, as it does when your account has more than 2,000 Flag keys.
The key needs **Work write**. Only the default branch is scanned. Each scan replaces that repo's last one.

## What is sent, and what never is

Every request to Foredeck is checked against an allowlist before it leaves the runner. A field or URL that isn't on
it fails the request. The Action contacts two hosts: the GitHub API and Foredeck. This table is the reporting
commands; [the config commands](#what-the-config-commands-send) follow it.

| Sent to Foredeck | Where it comes from |
|---|---|
| Repo, pull request number, title, URL, branch, status and its timestamps, commit SHAs, the SHAs and pull requests it reverts | The pull request |
| An id for the Change, `repo#branch` (none for a fork's pull request) | The pull request |
| Whether a person, an agent or both wrote it; the agent's vendor and name | Worked out on the runner. A known agent maps to a fixed name. **An unknown name in an `Assisted-by:` or `Generated-by:` trailer is sent,** lower-cased with dashes: `Assisted-by: Jane Doe <j@example.com>` sends `jane-doe`. The email is dropped |
| Model | For Claude, an id built from the trailer or author name. For aider and `Assisted-by: AGENT:MODEL`, the model text as typed |
| Agent version | Only from your own `branch-prefixes` input |
| Which attribution rules matched, the rule set's version, and commit counts | Worked out on the runner |
| Size: additions, deletions, changed files | The pull request |
| Overlaps, once it merges: the numbers of pull requests merged in the 90 days before it that share a file with it (at most 50), how many were checked, whether a limit was hit | File lists compared on the runner. No path, or hash of one, is sent |
| Task keys: up to 20 from `Completes F-12` lines | The description. Only the keys |
| The Flag key of the first task named | Read from Foredeck |
| `pipeline` and `services` | Your workflow file |
| CI results: each check's name and result, the CI app's name, the run's id, attempt, conclusion, URL, head commit and time | Workflow runs and check runs |
| Deploy marker: service, environment, version, commit, the commits shipped, time | GitHub Deployments, or your workflow's inputs |
| `prompt_version`, and whether it's a fingerprint or your own label | A hash of instruction files, or your `prompt-version` |
| Rollback report: service, environment, the version rolled back to, your reason, an id, and the workflow run's URL | Your workflow's inputs |
| With `scan-code-refs: true` only: the commit scanned and its commit time, how many files were read, and for each place a Flag key appears, the key, **the file's path** and the line number | The checked-out tree. Never a line's text, and never a path without a hit |
| The Action's version, and `source: github-action` on each Change and deploy marker | Built in |

**Read from Foredeck:** your team's two fingerprint glob lists; the Flag key of a task named in a `Completes` line;
and, with `scan-code-refs: true`, your account's Flag keys. Nothing else, except for the config commands.

**Never sent by the reporting commands:** file contents, diffs, commit messages, email addresses, the author's GitHub login, the description
beyond the task keys, a Deployment's description or creator, trailer text other than the name and model above, and
file paths outside a `scan-code-refs` scan. Commit messages, trailers and author details are read on the runner to
work out who wrote the change and what it reverts, and they stay there. `config-sync` sends what your config file
declares ([below](#what-the-config-commands-send)).

**Text you write is sent as you wrote it:** the pull request's title, the branch name, check names, `pipeline`,
`services`, `service`, `env`, `version`, a `prompt-version` label and a rollback's `reason`. Don't put a secret in
any of them.

### What the config commands send

Their own list of requests is allowed, and everything else, redirects included, is refused before it leaves the
runner. The reporting commands can't make these requests.

| Command | Requests |
|---|---|
| Both | Reads the key's project, your Flags, experiments, monitors, log-based metrics and notification channels. The file isn't sent |
| `config-sync` only | Reads the service's SLOs. Creates and updates the Flags, experiments, monitors, log-based metrics and SLOs the file declares, restores a declared Flag that's archived, and sets the service's production environments. With `config-prune: true`, deletes monitors |

For each thing the file declares, `config-sync` sends its full state, **with defaults for what the file leaves out**,
and a variation's `config` as you wrote it. With it go the project's id, the service, the file's path in the repository,
and a hash of what was declared, which marks the file as the owner. Don't put a secret in the file.

## When reporting fails

- A failed report doesn't fail your workflow. A failed call, after retrying network errors, 429 and 5xx three times,
  is a warning and a line in the job summary, and the step passes. Set `fail-on-error: true` to fail instead.
- The step fails, whatever `fail-on-error` says, when Foredeck refuses a report because of the key itself, since no
  report gets through until you fix it:
  - `400 project_required`: the key is an organization key. Make a project key in the project this repo reports to,
    or set `project` to that project's id.
  - `401`: the key is unknown, revoked or expired. Make a new one and update the secret.
  - `403`: the step quotes Foredeck's reason. Usually the key is a client key (`fd_client_`, use a server key), lacks
    a scope the report needs (`rollback` needs `factory:control`), belongs to an archived project, or `project` names
    a project outside the key's organization.
  - `409 no_projects`: an organization key whose organization has no live project. Create one, then a key in it.
- The step always fails on an invalid input.
- The config commands aren't reporting: any error fails the step, whatever `fail-on-error` says.

## Security

Report a vulnerability to security@foredeck.ai, not in a public issue. See [SECURITY.md](SECURITY.md).

## Source and license

This repository holds the built Action. Each release is copied here from Foredeck's main repository, where the
source and tests live, so pull requests here can't be merged. Open an
[issue](https://github.com/ForedeckDev/foredeck-report-change-action/issues) for a bug or a request.

Apache-2.0: see [LICENSE](LICENSE). The licenses of bundled third-party packages are in
[`dist/licenses.txt`](dist/licenses.txt).
