# Release Automation

This fork tracks upstream **Azahar** (`azahar-emu/azahar`) and republishes it as a signed
Android APK with my own features layered on top.

## How it works

- Branch `main` = Azahar release + my commits. It is the default branch.
- `.github/workflows/sync-and-release.yml` runs daily (06:00 UTC) and on demand.
- Each run:
  1. **detect** — finds Azahar's latest stable release tag; skips if `mc-<tag>` already exists.
  2. **sync** — merges the Azahar tag into `main`.
     - Clean → pushes `main`, creates tag `mc-<tag>`.
     - Conflict → pushes `sync/<tag>`, opens a PR, stops (GitHub emails me). No build.
  3. **build** — builds a signed Android APK/AAB via `.ci/android.sh`.
  4. **release** — publishes GitHub Release `mc-<tag>` with the APK/AAB attached.

## Manual usage

- Normal run now: `gh workflow run sync-and-release.yml`
- Dry run (merge + report only, no push/release):
  `gh workflow run sync-and-release.yml -f dry_run=true`
- Include Azahar alphas: `gh workflow run sync-and-release.yml -f include_prereleases=true`

## Resolving a conflict PR

1. `git fetch origin && git checkout sync/<tag>`
2. Resolve conflicts, `git commit`, `git push`.
3. Merge the PR into `main`.
4. Re-run the workflow — it builds and releases `mc-<tag>`.

## Adding my own features

Commit them to `main` (or a feature branch merged into `main`). They ride on top of every
future Azahar merge.

## Signing key

The APK is signed with a keystore stored in repo secrets `ANDROID_KEYSTORE_B64`,
`ANDROID_KEY_ALIAS`, `ANDROID_KEYSTORE_PASS`. The keystore master copy is backed up in the
OKF knowledge base — **do not lose it**, or future APKs can't upgrade-install over old ones.
