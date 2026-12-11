# dependabot-scope-test

Checks how a `.github/dependabot.yml` entry with `ignore: dependency-name: "*"` scopes Dependabot security-update PRs.

| Directory | In `dependabot.yml` | Expected                  |
|-----------|---------------------|---------------------------|
| `a/`      | npm, `ignore: "*"`  | alert, no PR              |
| `b/`      | not listed          | alert and a security PR   |
| `c/`      | uv, no manifest     | no effect on `a/` or `b/` |

`a/` and `b/` both pin `lodash@4.17.20` (CVE-2021-23337, fixed in 4.17.21).

## Setup

```sh
REPO=toyboot4e/dependabot-scope-test
gh api -X PATCH "repos/$REPO" -f 'security_and_analysis[dependency_graph][status]=enabled'
gh api -X PUT "repos/$REPO/vulnerability-alerts"
gh api -X PUT "repos/$REPO/automated-security-fixes"
```

## Test

Run after a few minutes.

```sh
REPO=toyboot4e/dependabot-scope-test

# Alerts: expect open alerts for a/package-lock.json and b/package-lock.json
gh api "repos/$REPO/dependabot/alerts" --jq '.[] | "\(.number) \(.state) \(.dependency.manifest_path) \(.security_advisory.ghsa_id)"'

# PRs: expect exactly one, on a branch under dependabot/npm_and_yarn/b/
gh pr list -R "$REPO" --author app/dependabot --state all --json number,headRefName --jq '.[] | "\(.number) \(.headRefName)"'

# Dependabot jobs: expect a successful run for /b
gh run list -R "$REPO" --event dynamic --json name,conclusion,createdAt --jq '.[] | "\(.createdAt) \(.name) \(.conclusion)"'
```

Passes when `b/` gets a PR and `a/` does not.
