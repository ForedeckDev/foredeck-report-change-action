# Security

To report a vulnerability in the Foredeck report-change Action, email security@foredeck.ai, or use **Report a vulnerability** on this repository's Security tab. Please don't open a public issue or post it anywhere else first.

Include the release or commit you use, what you found and how to reproduce it. We'll confirm we've received it.

## Using it safely

- **Pin the Action to a full commit SHA,** not a tag, so an upgrade is always a change you chose. `v1` moves with each 1.x release.
- **Give it read-only permissions:** `contents`, `pull-requests`, `checks`, `actions` and `deployments`, all `read`. `actions` is only for a merge's CI results, and `deployments` only for deploys. It needs no write permission.
- **Keep the API key in a secret.** A key with `factory:control`, for rollback reports, belongs in its own secret, used by that job only. So does a key with `config:write`, for `config-sync`: it can change your production Flags and monitors, so keep it in a GitHub environment limited to your default branch.
- **Review changes to `foredeck.yaml`** if you use `config-sync`: a merge applies them.
- **Never pair `pull_request_target` with a checkout of the pull request's head,** or any step that runs its code.

## What it can reach

The Action reads the GitHub API with the workflow's token and writes to Foredeck with your API key. It contacts no other host. Every request to Foredeck is checked against an allowlist before it leaves the runner; the README lists what each command sends. Only `config-sync`, which you add yourself, can change your Flags and monitors. `dist/index.js` is committed and not minified, so the code at a commit is the code that runs.

## Releases

A person at Foredeck approves and publishes each release. Release tags (`v1.0.0`) are immutable. The major tag (`v1`) moves to each new release.
