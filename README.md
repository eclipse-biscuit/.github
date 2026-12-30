# .github

## License check

`.github/workflows/license-check.yml` checks with the [Eclipse Dash license tool](https://github.com/eclipse-dash/dash-licenses)
that the licenses of all dependencies are vetted.

On a pull request, committers can comment `/request-license-review` to open IP review requests for the
dependencies that are not vetted yet. This requires a gitlab.eclipse.org token (scope: `api`) stored
as the `BISCUIT_GITLAB_API_TOKEN` secret.

```yaml
name: Licenses

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  issue_comment:
    types: [created]

jobs:
  licenses:
    uses: eclipse-biscuit/.github/.github/workflows/license-check.yml@<sha>
    permissions:
      contents: read
      pull-requests: write
    with:
      dependencies-command: |
        cargo tree --locked -e normal --prefix none --no-dedupe \
          | sort -u \
          | grep -v '^[[:space:]]*$' \
          | grep -v biscuit \
          | sed -E 's|([^ ]+) v([^ ]+).*|crate/cratesio/-/\1/\2|'
    secrets:
      gitlab-api-token: ${{ secrets.BISCUIT_GITLAB_API_TOKEN }}
```

Inputs:

- `dependencies-command`: bash script printing one [ClearlyDefined](https://clearlydefined.io) id per line
- `dependencies-files`: whitespace-separated files parsed directly by the Dash license tool (e.g. `package-lock.json`)
- `setup-script`: bash script run before listing dependencies (e.g. `npm install --package-lock-only --ignore-scripts`)
- `working-directory`: where the scripts run and the files are looked up (default `.`)
- `continue-on-error`: do not fail the calling workflow when some licenses are not vetted (default `false`)
- `project-id`: the Eclipse project id (default `technology.biscuit`)
- `java-version`, `dash-version`, `dash-sha256`: the Java and Dash license tool versions

Maven projects should use the [Eclipse-provided workflow](https://github.com/eclipse-dash/dash-licenses#reusable-github-workflow-for-automatic-license-check-and-ip-team-review-requests) instead.
