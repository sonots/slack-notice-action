# Changelog

## v4.1.5

### Security

- **Bump bundled vulnerable runtime dependencies.** Updated `axios`
  1.16.0 → 1.20.0, `undici` 6.27.0 → 6.29.1 and `follow-redirects`
  1.16.0 → 1.16.3. All three are bundled into `dist/index.js` and
  shipped to consumers, so the bundle changes in this release
  (1899kB → 1988kB) and `@v4` users pick it up. Clears 34 Dependabot
  alerts on the runtime dependency tree. No API changes. (#88)
- **Bump vulnerable dev-only transitive dependencies.** Updated
  `brace-expansion` 1.1.14 → 1.1.21, `handlebars` 4.7.9 → 4.7.10,
  `cross-spawn` 7.0.6 → 7.1.2, `js-yaml` 3.15.0 → 3.15.2 and
  `browserslist` 4.28.2 → 4.28.9. None are bundled into
  `dist/index.js`, so there is no consumer impact. Clears 27 further
  Dependabot alerts. (#78, #79, #81, #83, #87)

  Three dev-only medium alerts remain open (`minimatch` ×2, `glob`).
  Patched versions exist (`minimatch` 11.0.8, `glob` 14.0.6), but the
  installed copies (`minimatch` 3.1.5 / 9.0.9 / 10.2.5, `glob` 7.2.3)
  sit inside the `eslint`, `typescript-eslint` and `jest` trees, so
  clearing them needs major bumps of that dev tooling. Left for a
  follow-up; neither package is bundled into `dist/index.js`.

## v4.1.4

### Documentation

- **Refine README parameter tables.** The Environment Variables, Input
  Parameters, and Bot Token mode tables now use consistent `Type` /
  `Values` columns with inline code chips instead of in-cell bullet
  lists, and fold the required-ness into the descriptions. Documentation
  only — `dist/index.js` is unchanged from v4.1.3, so there is no
  consumer-facing behavior change. (#71)

### Security

- **Clear the js-yaml DoS audit finding.** `npm audit fix` bumped the
  dev-only transitive `js-yaml` (via jest/istanbul) to clear
  GHSA-h67p-54hq-rp68. Not bundled into `dist/index.js`, so no consumer
  impact. (#74)

## v4.1.3

### Security

- **Bump bundled vulnerable transitive dependencies.** Updated `undici`
  6.25.0 → 6.27.0 and `form-data` 4.0.5 → 4.0.6 (both bundled into
  `dist/index.js` and shipped to consumers), plus the dev-only
  `@babel/core` 7.29.0 → 7.29.7. Clears six Dependabot alerts. No API
  changes.

## v4.1.2

### Bug Fixes

- **Declare `text_on_success` / `text_on_fail` / `text_on_cancel` in `action.yml`.**
  These inputs were already implemented and documented, but were missing from
  the `action.yml` `inputs:` declaration, so passing them produced an
  `Unexpected input(s)` warning on every run. The inputs are now declared and
  the warning is gone.

## v4.1.1

### Security

- **Bump `@actions/core` v1 → v3** to drop the transitive vulnerable
  `undici` 5.29.0. Clears five Dependabot alerts. No API changes.

## v4.1.0

### Added

- **Bot Token transport mode.** Set the `SLACK_BOT_TOKEN` (`xoxb-…`)
  environment variable to post via the Slack Web API (`chat.postMessage`)
  instead of an Incoming Webhook. In this mode the `channel`, `username`,
  `icon_emoji`, and `icon_url` inputs are honored again (Slack App
  webhooks ignore those per-message overrides). `channel` is **required**
  when using `SLACK_BOT_TOKEN`. Webhook mode via `SLACK_WEBHOOK_URL`
  continues to work unchanged.

## v4.0.0

### Breaking Changes

- **Drop legacy Incoming Webhook support.** The `username`, `icon_emoji`,
  `icon_url`, and `channel` inputs are removed. Slack has phased out legacy
  custom-integration Incoming Webhooks and Slack App webhooks ignore those
  per-message overrides at the API level. See the migration guide below.
- **Project is ESM and requires Node.js 20+.** `@actions/github` v9 became
  ESM-only, so the action runtime is now ESM. The published action targets
  the `node24` runner runtime.
- **Octokit v22 API surface.** Internal commit/PR lookups go through
  `octokit.rest.*` instead of the v2-era `octokit.repos.*` / `octokit.pulls.*`.
  This is invisible to users but worth noting for forks.

### Migration Guide (v3 → v4)

`v3` and earlier supported legacy custom-integration Incoming Webhooks
and exposed `username` / `icon_emoji` / `icon_url` / `channel` inputs to
override the sender and target channel per message.

`v4` only supports **Slack App** Incoming Webhooks. With Slack App
webhooks, channel and sender appearance are configured **once on the
Slack side** instead of per message, and those four inputs have therefore
been removed.

#### `channel`: choose the channel when creating the webhook

A Slack App Incoming Webhook URL is permanently bound to the channel
you pick when authorizing the app. There is no way to override it at
post time, so you choose the destination once on the Slack side:

1. Open <https://api.slack.com/apps> → your app → **Incoming Webhooks**
2. Click **Add New Webhook to Workspace** and select the target channel
3. Save the URL as the `SLACK_WEBHOOK_URL` secret (see Quick Start in README)

If you need to post to multiple channels, repeat steps 1–3 for each
channel and store each URL as a separate secret, then pass whichever
one a given step needs to `SLACK_WEBHOOK_URL`.

#### `username` / `icon_emoji` / `icon_url`: configure on the Slack App

Slack App webhooks ignore per-message sender overrides. Set the name
and icon on the app itself, and they apply to every webhook the app
posts:

1. Open <https://api.slack.com/apps> → your app → **Basic Information**
2. Under **Display Information**, set the app name and icon
3. Save — changes take effect immediately for all of the app's webhooks

If you need different sender appearances for different notifications,
create separate Slack Apps (each with its own name/icon) and use each
app's webhook URL where appropriate.
