# Contributing

## Branches and pull requests

- `main` is the default and release branch. It is protected: changes land
  only through a pull request with one approval and passing checks.
- Branch from `main`. Maintainers use `feature/<TICKET>`, e.g.
  `feature/RED5DEV-1234`.
- Merge with a merge commit. Do not force-push `main`.
- Label emergency fixes `hotfix`. They still need a review and passing checks.

## Commit messages

- Subject: `<TICKET>: <Summary>` for maintainers, e.g.
  `RED5DEV-1234: Fix main feed switch`. External contributors write the
  summary only.
- Imperative mood, capitalized, no trailing period, about 72 characters.
- Add a body after a blank line when the change is not obvious: what changed
  and why, not how.
- The pull request title follows the same format.

## Checks

Every pull request to `main` runs these GitHub Actions jobs. All must pass.

| Job | What it runs |
| --- | --- |
| `ci-build` | `npm ci` and `vite build` on Node 22 |
| `ci-yaml` | `yamllint` with `.yamllint.yml` |
| `ci-actionlint` | `actionlint` on the workflows |
| `sast-trivy` | `trivy fs` dependency (devDependencies included), misconfiguration and secret scan, severity HIGH and CRITICAL, baseline in `.trivyignore.yaml` |
| `sast-gitleaks` | `gitleaks` on the commits of the pull request |

Run them locally before you push:

```bash
npm ci --ignore-scripts && npm run build
docker run --rm -v "$PWD:/repo" -w /repo aquasec/trivy:0.77.0 fs --scanners vuln,misconfig,secret --severity HIGH,CRITICAL --include-dev-deps --ignorefile .trivyignore.yaml --skip-dirs node_modules --skip-dirs dist .
docker run --rm -v "$PWD:/repo" -w /repo zricethezav/gitleaks:v8.30.1 git --log-opts="origin/main..HEAD" /repo
```

## Content rules

- Never commit secrets: stream tokens, server credentials, `.env` or
  `*.local` files.
- No internal links, customer names or environment details in code, docs,
  commit messages or pull request text.
- Update `README.md` when query parameters or behaviour change.
