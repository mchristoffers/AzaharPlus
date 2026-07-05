# Azahar Auto-Sync + APK Release Pipeline — Design

**Date:** 2026-07-05
**Repo:** `mchristoffers/AzaharPlus` (fork; not renamed)
**Status:** Approved design, pending implementation plan

## Goal

Keep a personal build of the Azahar Nintendo 3DS emulator that:

1. Automatically pulls in every new **stable** Azahar release (by tag).
2. Re-applies **my own custom features** on top of each release.
3. Automatically builds a **signed Android APK** and publishes it to this fork's
   GitHub Releases — the way an upstream project ships releases.

## Background / decisions made during brainstorming

- The fork was originally of `f4mrfaux/AzaharPlus`. Investigation showed that repo is
  **dead**: last commit `2025-08-19` (~11 months before this design), 614 commits behind
  Azahar mainline, with a frozen delta of 234 "Plus" commits.
- Decision: **do not** carry the dead "Plus" layer. Base directly on the original,
  `azahar-emu/azahar`, and add only my own features. ("Pure Azahar + yours.")
- `azahar-emu/azahar` releases regularly by tag (e.g. `2125.1.3` stable, `2126.0-alphaN`
  pre-releases) and shares full git history with this fork (merge-base confirmed), so
  `git merge <azahar-tag>` is a clean, git-native way to pull releases.
- The fork is **not** renamed; content becomes plain Azahar + my features while the repo
  keeps the name `AzaharPlus`.

## Architecture

### Git layout

Remotes on the fork:

| Remote   | Points at             | Role                                  |
|----------|-----------------------|---------------------------------------|
| `origin` | `mchristoffers/AzaharPlus` | My fork — built and released          |
| `azahar` | `azahar-emu/azahar`   | Base + release trigger source (by tag) |

The dead `f4mrfaux` / `upstream` remote is removed.

Branches:

- **`main`** — the release branch. Seeded from Azahar's latest stable tag (`2125.1.3` at
  design time). My custom feature commits live here. **Set as the fork's default branch.**
- **`AzaharPlus`** — the original fork content, kept as an archive (may be deleted later).
- **`sync/<tag>`** — transient branches created only when an automated merge hits conflicts.

### Trigger

Azahar cannot notify this fork of its releases, so the pipeline **polls**:

- **Scheduled:** daily cron.
- **Manual:** `workflow_dispatch`, with inputs:
  - `dry_run` (bool, default false) — perform the merge on a scratch branch and report
    clean/conflict **without** pushing branches, tags, or releases.
  - `include_prereleases` (bool, default false) — also consider Azahar alpha/pre-releases.

Deduplication: a release is considered "already handled" if a GitHub Release named
`mc-<tag>` already exists on the fork. If the newest qualifying Azahar tag already has a
matching `mc-` release, the run exits early.

### Workflow: `.github/workflows/sync-and-release.yml`

Implemented as a **single workflow with sequential jobs**, because a tag/release pushed by
the built-in `GITHUB_TOKEN` does **not** trigger a separate workflow (GitHub loop
prevention). Keeping build + release in the same run avoids needing a personal access token.

Jobs:

1. **detect**
   - Query `azahar-emu/azahar` releases via the GitHub API.
   - Pick the latest release honoring `include_prereleases`.
   - Compare against existing `mc-*` releases on the fork.
   - Outputs: `should_run` (bool), `azahar_tag` (string), `release_name` = `mc-<tag>`.

2. **sync** (needs `detect`, runs if `should_run`)
   - Checkout `main` with full history; add `azahar` remote; fetch the target tag + submodules.
   - `git merge <azahar_tag>` into `main`.
   - **Clean merge:**
     - If `dry_run`: report success on a scratch branch, do not push. End.
     - Else: push `main`, create and push tag `mc-<tag>`. Output `status=clean`.
   - **Conflict:**
     - Push the half-merged state to `sync/<tag>`.
     - Open a PR from `sync/<tag>` into `main` describing the conflict (list of conflicted
       files) so it can be resolved manually.
     - Fail the job (GitHub emails on failure + PR). No build. Output `status=conflict`.

3. **build** (needs `sync`, runs if `status=clean` and not `dry_run`)
   - Reuse the existing `android` job steps from `build.yml`:
     - checkout `mc-<tag>` with `submodules: recursive`
     - ccache + gradle caches
     - `apksigner` deps
     - `JAVA_HOME=$JAVA_HOME_17_X64 ./.ci/android.sh` with the keystore secrets
     - `.ci/pack.sh` (UNPACKED=1) collects artifacts into `src/android/app/artifacts/`
   - Upload the APK/AAB as a workflow artifact for the release job.

4. **release** (needs `build`)
   - Create a GitHub Release `mc-<tag>` on `origin` (target = tag `mc-<tag>`).
   - Upload the signed `.apk` (and `.aab`) as release assets.
   - Release notes link to the corresponding Azahar release and list my custom commits since
     the previous `mc-*` tag.

### APK signing

`.ci/android.sh` already signs the release build when `ANDROID_KEYSTORE_B64`,
`ANDROID_KEY_ALIAS`, and `ANDROID_KEYSTORE_PASS` are present, else falls back to a debug
signature (installable for personal sideloading but not upgrade-compatible across differing
signatures).

One-time setup step (documented, run locally):

1. Generate a keystore: `keytool -genkey -v -keystore mc-azahar.jks -alias mc -keyalg RSA -keysize 2048 -validity 10000`.
2. Store secrets on the fork:
   - `ANDROID_KEYSTORE_B64` = `base64 -w0 mc-azahar.jks`
   - `ANDROID_KEY_ALIAS` = `mc`
   - `ANDROID_KEYSTORE_PASS` = the keystore/key password
   - via `gh secret set`.
3. Back up the keystore in the OKF knowledge base / Bitwarden (losing it means future APKs
   can't upgrade-install over past ones).

### Release naming

- Tag/release: `mc-<azahar-tag>` (e.g. `mc-2125.1.3`).
- Re-release of the same base with new custom commits bumps a numeric suffix:
  `mc-2125.1.3.1`, `mc-2125.1.3.2`, …

### Permissions

The workflow uses the built-in `GITHUB_TOKEN` with:

- `contents: write` — push `main`, push tags, create releases.
- `pull-requests: write` — open the conflict PR.

No PAT required because build + release live in the same workflow run.

## Edge cases

- **Submodules:** Azahar release tags can move submodule pointers; all checkouts use
  `submodules: recursive`, and the build fetches submodules for the merged tree.
- **First run:** After setup, `main` sits at `2125.1.3`. The first pipeline run (manual or
  cron) builds and releases `mc-2125.1.3` so there is an initial APK immediately.
- **Empty custom set:** With no custom commits yet, merges are trivially clean; the pipeline
  still works and just mirrors Azahar with signing/release automation.
- **Alpha releases:** Excluded by default; opt in per-run via `include_prereleases`.
- **Concurrent runs:** Guard with a workflow `concurrency` group so overlapping cron/manual
  runs don't race on `main`.

## Testing strategy

- **Dry run:** `workflow_dispatch` with `dry_run=true` merges on a scratch branch and reports
  clean/conflict without side effects — used to validate before the first real run.
- **Conflict path:** deliberately create a conflicting custom commit and dry-run against a
  newer tag to confirm the PR-and-stop behavior.
- **Signing:** confirm the produced APK is signed with the release key
  (`apksigner verify --print-certs`) once secrets are set.

## Out of scope (YAGNI)

- Non-Android artifacts (Linux/Windows/macOS/iOS) — Android APK only for now.
- Tracking the dead `f4mrfaux/AzaharPlus` layer.
- External notification channels beyond GitHub's built-in PR/failure emails.
- Repo rename.
