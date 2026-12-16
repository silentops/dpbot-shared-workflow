# dpbot-shared-workflow

Reusable GitHub Actions workflows for the Dependabot auto-merge PoC (org `silentops`).

| Workflow | Purpose |
|---|---|
| `.github/workflows/ci.yml` | Node.js CI: install without lifecycle scripts, then `npm test` |

## Using it

```yaml
jobs:
  ci:
    uses: silentops/dpbot-shared-workflow/.github/workflows/ci.yml@<full-commit-sha> # v1.0.0
    with:
      node-version: '22'
```

Always pin by full commit SHA and keep the tag in a trailing comment so Dependabot can bump it.
The check that shows up on the caller's PR is named `<caller job id> / checks`.

## Releases

Plain (lightweight) tags `vMAJOR.MINOR.PATCH` on `main`. Lightweight on purpose: an annotated tag has its own
object id, which is easy to paste as the pin by mistake. Get the commit with `git rev-parse <tag>^{commit}`.

| Tag | Change |
|---|---|
| `v1.0.0` | Initial Node.js CI |
| `v1.1.0` | Adds the optional `run-tests` input (default `true`) |
| `v1.2.0` | Prints the Node.js and npm versions before installing (no input or behaviour change) |
| `v1.3.0` | Adds a 15 minute job timeout, so a hung step cannot hold a runner |
| `v1.4.0` | Writes the Node.js and npm versions to the job summary |
| `v1.5.0` | The job summary also shows the Node.js version the caller requested |
