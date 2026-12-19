# AGENTS.md

`truetime-multiview`: Red5 TrueTime MultiView web app. Plays several live
streams at once, one as the main feed with optional live seek, and can
generate an `iframe` embed. Static Vite app; see `README.md` for query
parameters.

## Layout

- `index.html` — the single page
- `script/` — `main.js` (entry), `subscriber.js`, `controls.js`,
  `embed-mode.js`, `demo-mode.js`, `modal-util.js`, `url-util.js`
- `css/`, `assets/`, `icons/` — styles and images
- `lib/red5pro/` — vendored Red5 Pro WebRTC SDK build (do not edit)
- `r5pro_ttmv_iframe.js` — embed helper; `examples/` — embed examples
- `configuration.json` — how the webapp is packaged (build command, output)
- `.github/workflows/` — CI (`ci-build`, `ci-yaml`, `ci-actionlint`) and
  SAST (`sast-trivy`, `sast-gitleaks`)

## Commands

```bash
npm ci --ignore-scripts
npm run dev      # http://127.0.0.1:5173
npm run build    # output in dist/; packaging also copies lib/, README.md
                 # and css/media-queries.css (see configuration.json)
```

## Branches

- `main` is the release branch. Branch from it (`feature/<TICKET>`) and open
  a PR back into it.
- `main` is protected: PR with an approval and green required checks.

## Commit & Pull Request Guidelines

- Commit messages and PR titles start with the ticket key, then a short
  imperative summary: `RED5DEV-123: Fix …`. Do not put the key at the end or
  in brackets, and do not use `fix:`/`feat:` prefixes.
- Keep commits focused on one logical change.
- Do not stage generated output: `node_modules/`, `dist/`, logs.
- PR descriptions use the sections of `.github/pull_request_template.md`
  (Summary, Testing, Checks). The repository is public: no internal links,
  customer names or environment details in code, docs or PR text.

## Security

- Never commit secrets: stream tokens, server credentials, `.env` or
  `*.local` files. Defaults in code, examples and `README.md` use public
  placeholders.
- `sast-gitleaks` scans every PR; a finding blocks the merge. If a secret
  was committed, tell the team so it is rotated — removing it in a later
  commit does not remove it from history.
- `sast-trivy` baselines live in `.trivyignore.yaml`; every entry needs a
  `statement` explaining why it is accepted.
