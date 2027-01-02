# AGENTS.md

## CodeRabbit

Settings are in `.coderabbit.yaml`. Pushes after the first review are not reviewed automatically, and Renovate PRs are skipped.

- After opening a PR or marking it ready, check whether CodeRabbit started a review. If it has not within 5 minutes, comment `@coderabbitai review` once.
- On a rate limit, don't retry right away. Tell the user.
- Verify each finding before changing code. If you reject one, reply with the reason.
- After fixes, push the whole batch first, then request another review.
- Don't call a PR reviewed unless CodeRabbit posted a review. A green check, or a "skipped" or "rate limited" notice, is not a review.
