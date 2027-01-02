# Changelog

All notable changes to ZenithDB are documented here.

## [Unreleased] – 0.1.5 candidate

- Pinned `forge@d3094dc2`, `nosql_orm@151eba67` and `forge-ci@28e9b4c` (synced `ci/pinned-refs.env`) for dynamic selected table/connection headings in Explorer & Workbench, shared `output-block` Explorer views and empty-list Delete visibility guard.
- Fixed Windows launcher exit-code propagation (`67eac29`).
- Distinguish invalid SQLite statements from lost connections.
- Select the requested ClickHouse database when opening a server connection.
- Preserve Explorer results when cancelling a web confirmation and support reopening it.
- Keep the package preview separate from promotion of the hub content.

## Earlier Forge packaging changes

### Changed
- Release builds follow forge-ci v1.10 → v1.16.
- Android launcher icons moved into the app.
- Re-pinned forge to `537308f1` and nosql_orm to `35e162f` (their pushed master heads) and bumped the crate version to 0.1.1 for the next tag.

### Fixed
- Hub content: the Schema and Indexes pages show the selected connection's name instead of an empty `Connection: ` line.

## [0.1.0] - 2026-12-20
### Added
- First Forge-era release: `forge-era` promoted to `master`.
- Release workflow, launchers and desktop entry.
- KomiStore-ready README and MIT license.
- Shared app icon, plus env docs for `FORGE_BUNDLE_ID` and the managed keys.
### Changed
- Thin shell delegates boot to the forge library; the Dioxus shell boots after the GPUI removal.
- Hub secrets wired and forge-ci bumped to v1.9; forge/nosql_orm re-pinned.
### Fixed
- Missing `new_connection` action.

## Release checklist

Prepared 2026-12-22 for the next release (crate version 0.1.1). The CI
metadata is already in place: `.github/workflows/release.yml` calls
`TechCraft-Solutions/forge-ci/.github/workflows/app-release.yml@v1.16` with
`content_mode: hub`, and `ci/pinned-refs.env` pins the pushed engine commits
`forge 537308f1` / `nosql_orm 35e162f`.

### Preconditions (verify each before tagging)

```bash
# ZenithDB has nothing unpushed
git status --short
git log origin/master..HEAD --oneline

# the pinned engine commits are on their remotes (both ranges print nothing)
git -C ../forge log origin/master..HEAD --oneline
git -C ../nosql_orm log origin/master..HEAD --oneline
```

- Repository secrets on `rusnakdima/ZenithDB` (Settings → Secrets and
  variables → Actions): `FORGE_CHECKOUT_TOKEN`, `FORGE_HUB_URI`,
  `FORGE_HUB_DATABASE`, `ANDROID_KEY_BASE64`, `ANDROID_KEY_ALIAS`,
  `ANDROID_KEY_PASSWORD`; optional `DISCORD_BOT_TOKEN`,
  `DISCORD_WEBHOOK_URL`.
- `FORGE_CHECKOUT_TOKEN` can read `rusnakdima/forge`,
  `rusnakdima/nosql_orm` and `TechCraft-Solutions/forge-ci` (or override
  `FORGE_REPO_URL` / `NOSQL_REPO_URL` in `ci/pinned-refs.env`).
- `v1.16` exists on `TechCraft-Solutions/forge-ci`.
- The hub `Schemas` database (production MongoDB) has the `release` channel
  current for `com.tcs.zenithdb` (screens/workflows) and for the `zenithdb` +
  `appearance` content modules under `com.tcs.forge`; promotion is an explicit
  Designer action (dev → test → release).

### Commands

```bash
cd ZenithDB

# 1. commit the prepared metadata, if not already committed, and push
git add Cargo.toml Cargo.lock CHANGELOG.md ci/pinned-refs.env .github/workflows/release.yml
git commit -m "chore(release): prepare v0.1.1"
git push origin master

# 2. tag the pushed commit and push the tag (triggers Release)
git tag -a v0.1.1 -m "ZenithDB v0.1.1"
git push origin v0.1.1

# 3. (optional) re-run an existing tag
gh workflow run release.yml -R rusnakdima/ZenithDB -f tag=v0.1.1

# 4. verify the published release and its assets
gh release view v0.1.1 -R rusnakdima/ZenithDB
```

Workflow inputs on a tag push come from `release.yml`:
`platforms=linux,windows,macos,android`, `content_mode=hub`,
`channel=stable` (forge-ci default), `app_description="One console for every
database you own"`.
