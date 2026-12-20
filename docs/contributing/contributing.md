---
description: Repository rules, style, and pull request expectations for interim.
---

# Contributing guide

Thanks for considering a change. Keep pull requests focused and small.

## Requirements

Go 1.27+, Node.js 22+ (browser and Worker tests), and optionally Docker.

```sh
go test ./...
go vet ./...
go build ./...
npm --prefix web test
```

Worker:

```sh
cd worker
npm ci
node --check src/index.js
npm test
```

## Style

Match the existing style: `gofmt`, no new dependencies without a reason, and
tests for behavior changes. Security-sensitive changes should explain the trust
boundary they touch.

## Rules

- Never commit real credentials, `.env` files, bucket names, private hostnames,
  Cloudflare IDs, or captured browser data. Use the `*.example` files.
- Do not open a public issue for a vulnerability. Follow the
  [security policy](security-policy.md).
- By contributing, you agree that your contribution is licensed under the GNU
  Affero General Public License v3.0 in
  [`LICENSE`](https://github.com/driftywinds/interim/blob/main/LICENSE).

## Pull requests

Every change reaches `main` through a pull request. `main` is protected: the
required CI checks must pass before a PR can merge, and the branch must be up to
date.

- **Major changes need unit tests.** Features, bug fixes, security changes,
  configuration/defaults, API or schema changes, browser UI behavior, and
  Worker logic all need unit tests in the same PR. A major change may take
  several commits on the branch; the PR is the unit of review and merge.
- Add Go tests as `*_test.go` beside the code. Worker tests live in
  `worker/test/*.test.js` and run with `npm test`. If a change needs a new test
  command, add it to the manifest and `.github/workflows/ci.yml` in the same PR
  so CI runs it.
- Bug fixes include a regression test that fails before the fix.
- Describe the behavior change and how you tested it. Call out any new
  environment variable, endpoint, or migration, and explain the security impact.
  Keep PRs focused and small; do not mix unrelated refactors or dependency
  bumps into them.
- Keep documentation in sync; user-visible behavior belongs in this site and in
  the interim repository's `docs/` directory. Say so when a change is not
  user-visible.
- CI must be green before merge: the `test` job runs formatting, Go tests, vet,
  and build; the `worker` job checks Worker syntax and tests both the Worker and UI. Do
  not merge with failing, pending, or skipped required checks.

## Related pages

- [Development](development.md) — commands and test coverage.
- [Architecture](architecture.md) — where to change things.
- [Security policy](security-policy.md) — private vulnerability reporting.
