# AGENTS.md

`ngx-analog-clock` is an Angular analog clock component published to npm. This is an Nx workspace.

## Layout

- `libs/ngx-analog-clock/`: the published library. Public API is exported from `src/index.ts`.
- `apps/demo/`: demo site, deployed to GitHub Pages on every push to `main`.
- `README.md`: also shipped as the npm package readme. Keep its input table in sync with the component.

## Commands

Use the Node version in `.node-version` and the pnpm version in `package.json`.

```bash
pnpm install
pnpm demo                          # serve the demo
pnpm build --configuration=production
pnpm lint
pnpm exec prettier . --check
```

`pnpm test` runs in CI, but no project has a test target yet.

## Conventions

- Component inputs and their defaults are public API.
- CI also builds the library against each Angular version in `.github/workflows/lib-compatibility-check.yml`.
- Use Conventional Commits for commits and PR titles.
- Pushing a `v*` tag publishes to npm. Only do that when asked.

## CodeRabbit

Settings are in `.coderabbit.yaml`. Pushes after the first review are not reviewed automatically, and Renovate PRs are skipped.

- After opening a PR or marking it ready, check whether CodeRabbit started a review. If it has not within 5 minutes, comment `@coderabbitai review` once.
- On a rate limit, don't retry right away. Tell the user.
- Verify each finding before changing code. If you reject one, reply with the reason.
- After fixes, push the whole batch first, then request another review.
- Don't call a PR reviewed unless CodeRabbit posted a review. A green check, or a "skipped" or "rate limited" notice, is not a review.
