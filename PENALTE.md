# PENALTE Matrix Authentication Service

The default `penalte` branch tracks stable MAS releases with a small patch for
[interactive sign-in](docs/setup/sso.md#require-a-new-upstream-sign-in-for-each-client-login).
The upstream proposal is [PR 6265](https://github.com/element-hq/matrix-authentication-service/pull/6265).
Keep fork workflows off the upstream contribution branch. Keep `main` clean
and fast-forward it from the official repository before starting new work.

## Matrix Stack

[Matrix Stack](https://github.com/penalte/matrix-stack/blob/main/docs/configuration.md#pocket-id-and-other-openid-connect-providers)
uses this fork starting with stack release `0.2.5`. Its
`MATRIX_OIDC_FORCE_REAUTH=true` setting supplies the generated provider ID
as `account.reauthentication_provider`. Standalone MAS operators set that
key directly in YAML using their own provider ID. Leave it unset to keep
the upstream sign-in behavior. Provider back-channel logout is a separate
policy. Signing out of Element can leave both browser sessions active.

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

The image workflow publishes to GHCR only. Tag the same tested commit in
Git using the exact image version without a leading `v`, for example
`1.31.0-penalte.1`. Verify that the tag resolves to the image revision and
contains `docs/config.schema.json`. Matrix Stack reads that file by tag
when regenerating examples. Publish the source tag before updating the stack.
Check unauthenticated GHCR reads before using an image in a public build.

With the policy enabled, test a real provider with an active and an expired
IdP session. Cancel one challenge and verify no client is authorized. Test
Element Web and compatibility SSO, then confirm an existing mobile client can
still refresh. Disable the policy before reverting to an unpatched image.
