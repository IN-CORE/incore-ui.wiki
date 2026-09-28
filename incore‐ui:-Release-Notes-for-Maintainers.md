Repo-specific companion to **[Release Process](https://github.com/IN-CORE/IN-CORE/wiki/IN%E2%80%90CORE-Release-Process)**, which has the
branch model, squash rules, CHANGELOG format, semver guide and tagging convention. Read
that first; this page only records what is different here.

| | |
| --- | --- |
| Branches | `develop` (default), `main` |
| Release branch form | `release-<version>` — e.g. `release-1.16.0` |
| Tag form | `v1.16.0` |
| Latest release | v1.16.0 |
| Version source of truth | `package.json` → `version` |
| Published as | Docker image `incore/frontend` |
| CI publish trigger | push to `main` / `develop` / `release/*` ⚠️ |

## ⚠️ The release branch does not trigger CI

`.github/workflows/docker.yaml` triggers on:

```yaml
on:
  push:
    branches: [main, develop, 'release/*']
```

But the actual release branches here are **`release-1.16.0`** (hyphen). Releases since
1.5.0 have all used the hyphen form, so **pushes to the release branch build nothing at
all** — no release-candidate image is produced.

Until this is fixed, either name the branch `release/1.16.0` to match the workflow, or
fix the workflow to also match `release-*`. Do not assume an RC image exists.

## Docker tags by branch

| Branch | Image tags |
| --- | --- |
| `main` | `latest`, `1.16.0`, `1.16`, `1` |
| anything else | the branch name |

## Before releasing

- **The test and lint scripts cannot fail.** `test`, `test:headless`, `test:watch` and
  `lint` all end in `|| exit 0`, so they always exit 0 — and CI does not invoke them
  anyway (`ci.yaml` only runs `npm install` and `npm run build`). **Read the Karma output
  by hand**:
  ```bash
  npm run test:headless
  npm run lint
  ```
- Verify against a real backend before tagging:
  ```bash
  export INCORE_REMOTE_HOSTNAME=https://dev.in-core.org && npm start
  ```
- Commit both `package.json` and `package-lock.json`. Use `npm ci` to confirm the lock
  file is self-consistent — `npm install` will silently rewrite it.

## Semantic versioning here

There is no programmatic API, so MAJOR is reserved for a redesign or a change that breaks
saved user state. Most releases are MINOR.
