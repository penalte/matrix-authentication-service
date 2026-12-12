# PENALTE Matrix Authentication Service

The default `penalte` branch tracks stable MAS releases with a small patch for
[interactive sign-in](docs/setup/sso.md#require-a-new-upstream-sign-in-for-each-client-login).
The upstream proposal is [PR 6265](https://github.com/element-hq/matrix-authentication-service/pull/6265).
Keep fork workflows off the upstream contribution branch. Keep `main` clean
and fast-forward it from the official repository before starting new work.

## Updates

The daily check proposes a stable upstream tag as a draft pull request.
Review migrations, resolve conflicts and run the upstream checks on the
combined tree. GitHub may suppress checks triggered by an automation token.
Push a review commit to the update branch to run PR checks in that case.
Never merge an update on the strength of the version number alone.

## Images

The fork builds Linux amd64 candidates tagged by commit. After reviewing
test results, dispatch **PENALTE MAS image** on `penalte` with an unused
version such as `1.31.0-penalte.1`. Record the digest from the push and pin
the reviewed image in Matrix Stack. Keep the prior digest for rollback.
Check unauthenticated GHCR reads before using an image in a public build.

With the policy enabled, test a real provider with an active and an expired
IdP session. Cancel one challenge and verify no client is authorized. Test
Element Web and compatibility SSO, then confirm an existing mobile client can
still refresh. Disable the policy before reverting to an unpatched image.
