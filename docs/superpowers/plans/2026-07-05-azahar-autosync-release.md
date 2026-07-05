# Azahar Auto-Sync + APK Release Pipeline — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Automatically pull each new stable Azahar release into this fork, re-apply my own features, build a signed Android APK, and publish it to this fork's GitHub Releases.

**Architecture:** Base directly on `azahar-emu/azahar` (the dead f4mrfaux "Plus" layer is dropped). A release branch `main` (new default) holds Azahar + my commits. One GitHub Actions workflow polls Azahar daily, merges any new stable tag into `main` (opening a PR on conflict instead of building), then builds and publishes a signed APK as release `mc-<tag>`.

**Tech Stack:** Git, GitHub Actions, `gh` CLI, Gradle/Android NDK build (existing `.ci/android.sh`), `apksigner`.

**Repo context:** working copy at `/home/moritz/AzaharPlus`; remote `origin` = `mchristoffers/AzaharPlus`. Azahar's latest stable tag at planning time is `2125.1.3`. The design spec is at `docs/superpowers/specs/2026-07-05-azahar-autosync-release-design.md`.

---

## File Structure

- **Create** `.github/workflows/sync-and-release.yml` — the whole pipeline (detect → sync → build → release).
- **Create** `docs/RELEASE_AUTOMATION.md` — runbook: how it works, one-time keystore setup, manual/dry-run usage, conflict resolution.
- **Git structure** (no file): remote `azahar`; branch `main` seeded from Azahar's latest stable tag and set as default; planning docs carried onto `main`.

---

## Task 1: Restructure git — pure-Azahar `main` as default branch

**Files:** none (git operations in `/home/moritz/AzaharPlus`).

- [ ] **Step 1: Add the azahar remote and fetch the latest stable tag**

```bash
cd /home/moritz/AzaharPlus
git remote add azahar https://github.com/azahar-emu/azahar.git 2>/dev/null || \
  git remote set-url azahar https://github.com/azahar-emu/azahar.git
git fetch azahar --tags
# Confirm the latest stable tag (exclude *-alpha*/*-beta*):
gh release list -R azahar-emu/azahar -L 20 --json tagName,isPrerelease \
  --jq 'map(select(.isPrerelease|not)) | .[0].tagName'
```

Expected: prints a stable tag, e.g. `2125.1.3`. Use that value as `<STABLE>` below.

- [ ] **Step 2: Create `main` from the stable Azahar tag**

```bash
cd /home/moritz/AzaharPlus
git branch main <STABLE>        # e.g. git branch main 2125.1.3
git checkout main
git log -1 --oneline            # should be Azahar's release commit
```

Expected: `main` points at the Azahar release commit (pure Azahar, none of the dead Plus commits).

- [ ] **Step 3: Carry the planning docs onto `main`**

The spec/plan currently live only on the old `AzaharPlus` branch. Bring the `docs/superpowers/` tree onto `main` so the repo documents itself:

```bash
cd /home/moritz/AzaharPlus
git checkout AzaharPlus -- docs/superpowers
git add docs/superpowers
git -c user.name="Moritz Christoffers" -c user.email="moritz.christoffers2911@gmail.com" \
  commit -m "docs: carry Azahar auto-sync spec + plan onto main"
```

Expected: one commit on `main` adding `docs/superpowers/specs/...` and `docs/superpowers/plans/...`.

- [ ] **Step 4: Push `main` and set it as the fork's default branch**

```bash
cd /home/moritz/AzaharPlus
git push -u origin main
gh repo edit mchristoffers/AzaharPlus --default-branch main
gh repo view mchristoffers/AzaharPlus --json defaultBranchRef --jq .defaultBranchRef.name
```

Expected: last command prints `main`.

- [ ] **Step 5: Commit checkpoint (already committed in Step 3; nothing further)**

No extra commit — Step 3 is this task's commit. Proceed.

---

## Task 2: One-time Android signing keystore + repo secrets

**Files:** none (produces a local `mc-azahar.jks` you keep OUT of git).

- [ ] **Step 1: Generate a release keystore (non-interactive)**

Choose a strong password and reuse it for both store and key. Run in a scratch dir, NOT the repo:

```bash
cd /tmp
keytool -genkeypair -v \
  -keystore mc-azahar.jks \
  -alias mc \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -storepass 'CHANGE_ME_STRONG_PASS' \
  -keypass 'CHANGE_ME_STRONG_PASS' \
  -dname "CN=Moritz Christoffers, O=mchristoffers.dev, C=DE"
```

Expected: `mc-azahar.jks` created. Verify:

```bash
keytool -list -keystore /tmp/mc-azahar.jks -storepass 'CHANGE_ME_STRONG_PASS'
```

Expected: lists one entry with alias `mc`.

- [ ] **Step 2: Upload the three secrets to the fork**

```bash
gh secret set ANDROID_KEYSTORE_B64  -R mchristoffers/AzaharPlus --body "$(base64 -w0 /tmp/mc-azahar.jks)"
gh secret set ANDROID_KEY_ALIAS     -R mchristoffers/AzaharPlus --body "mc"
gh secret set ANDROID_KEYSTORE_PASS -R mchristoffers/AzaharPlus --body "CHANGE_ME_STRONG_PASS"
gh secret list -R mchristoffers/AzaharPlus
```

Expected: all three secrets listed.

- [ ] **Step 3: Back up the keystore and delete the scratch copy**

Losing this keystore means future APKs can no longer upgrade-install over past ones. Store it durably (per global instructions, this belongs in the OKF knowledge base and/or Bitwarden):

```bash
mkdir -p /home/moritz/okf/infra/secrets
cp /tmp/mc-azahar.jks /home/moritz/okf/infra/secrets/mc-azahar.jks
# record the password alongside per OKF plaintext-credentials convention, then:
shred -u /tmp/mc-azahar.jks
```

Expected: keystore backed up; scratch copy gone. (No git commit — keystore must never enter the repo.)

---

## Task 3: Add the `sync-and-release.yml` workflow

**Files:**
- Create: `.github/workflows/sync-and-release.yml`

- [ ] **Step 1: Write the full workflow file**

Create `.github/workflows/sync-and-release.yml` with exactly this content:

```yaml
name: sync-and-release

on:
  schedule:
    - cron: "0 6 * * *"   # daily at 06:00 UTC
  workflow_dispatch:
    inputs:
      dry_run:
        description: "Merge on a scratch branch and report only; no push/tag/release"
        type: boolean
        default: false
      include_prereleases:
        description: "Also consider Azahar alpha/pre-releases"
        type: boolean
        default: false

concurrency:
  group: sync-and-release
  cancel-in-progress: false

permissions:
  contents: write
  pull-requests: write

env:
  AZAHAR_REPO: azahar-emu/azahar

jobs:
  detect:
    runs-on: ubuntu-latest
    outputs:
      should_run: ${{ steps.decide.outputs.should_run }}
      azahar_tag: ${{ steps.decide.outputs.azahar_tag }}
      release_name: ${{ steps.decide.outputs.release_name }}
    steps:
      - name: Determine latest Azahar release
        id: decide
        env:
          GH_TOKEN: ${{ github.token }}
          INCLUDE_PRE: ${{ inputs.include_prereleases }}
        run: |
          set -euo pipefail
          if [ "${INCLUDE_PRE:-false}" = "true" ]; then
            TAG=$(gh release list -R "$AZAHAR_REPO" -L 30 --json tagName,isPrerelease,isDraft \
              --jq 'map(select(.isDraft|not)) | .[0].tagName // ""')
          else
            TAG=$(gh release list -R "$AZAHAR_REPO" -L 30 --json tagName,isPrerelease,isDraft \
              --jq 'map(select(.isDraft|not) | select(.isPrerelease|not)) | .[0].tagName // ""')
          fi
          if [ -z "$TAG" ]; then
            echo "No qualifying Azahar release found"
            echo "should_run=false" >> "$GITHUB_OUTPUT"
            exit 0
          fi
          REL="mc-$TAG"
          echo "azahar_tag=$TAG" >> "$GITHUB_OUTPUT"
          echo "release_name=$REL" >> "$GITHUB_OUTPUT"
          if gh release view "$REL" -R "$GITHUB_REPOSITORY" >/dev/null 2>&1; then
            echo "$REL already released; nothing to do"
            echo "should_run=false" >> "$GITHUB_OUTPUT"
          else
            echo "New Azahar release $TAG -> will build $REL"
            echo "should_run=true" >> "$GITHUB_OUTPUT"
          fi

  sync:
    needs: detect
    if: ${{ needs.detect.outputs.should_run == 'true' }}
    runs-on: ubuntu-latest
    outputs:
      status: ${{ steps.merge.outputs.status }}
    steps:
      - uses: actions/checkout@v4
        with:
          ref: main
          fetch-depth: 0
      - name: Configure git identity
        run: |
          git config user.name "azahar-sync-bot"
          git config user.email "actions@users.noreply.github.com"
      - name: Fetch Azahar release tag
        env:
          TAG: ${{ needs.detect.outputs.azahar_tag }}
        run: |
          set -euo pipefail
          git remote add azahar "https://github.com/${AZAHAR_REPO}.git" 2>/dev/null || \
            git remote set-url azahar "https://github.com/${AZAHAR_REPO}.git"
          git fetch azahar tag "$TAG" --no-tags
      - name: Merge Azahar release into main
        id: merge
        env:
          TAG: ${{ needs.detect.outputs.azahar_tag }}
          REL: ${{ needs.detect.outputs.release_name }}
          DRY: ${{ inputs.dry_run }}
          GH_TOKEN: ${{ github.token }}
        run: |
          set -uo pipefail
          if git merge --no-edit "$TAG"; then
            echo "Merge clean."
            echo "status=clean" >> "$GITHUB_OUTPUT"
            if [ "${DRY:-false}" = "true" ]; then
              echo "dry-run: not pushing main/tag."
              exit 0
            fi
            git push origin main
            git tag -a "$REL" -m "Azahar $TAG + custom features"
            git push origin "$REL"
          else
            echo "Merge conflict."
            CONFLICTS=$(git diff --name-only --diff-filter=U | sed 's/^/- /')
            BRANCH="sync/$TAG"
            git checkout -b "$BRANCH"
            git add -A
            git commit --no-edit -m "WIP: merge Azahar $TAG (unresolved conflicts)"
            echo "status=conflict" >> "$GITHUB_OUTPUT"
            if [ "${DRY:-false}" = "true" ]; then
              echo "dry-run: conflict detected, not pushing PR."
              exit 1
            fi
            git push origin "$BRANCH" --force
            gh pr create -R "$GITHUB_REPOSITORY" --base main --head "$BRANCH" \
              --title "Sync Azahar $TAG — merge conflicts" \
              --body "$(printf 'Automated merge of Azahar \`%s\` into \`main\` hit conflicts.\n\n**Conflicted files:**\n%s\n\nResolve locally and merge this PR. The release pipeline builds on the next trigger once \`mc-%s\` does not yet exist.' "$TAG" "$CONFLICTS" "$TAG")"
            exit 1
          fi

  build:
    needs: [detect, sync]
    if: ${{ needs.sync.outputs.status == 'clean' && inputs.dry_run != true }}
    runs-on: ubuntu-latest
    env:
      CCACHE_DIR: ${{ github.workspace }}/.ccache
      CCACHE_COMPILERCHECK: content
      CCACHE_SLOPPINESS: time_macros
      OS: android
      TARGET: universal
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ needs.detect.outputs.release_name }}
          submodules: recursive
      - name: Set up cache
        uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
            ${{ env.CCACHE_DIR }}
          key: ${{ runner.os }}-android-${{ github.sha }}
          restore-keys: |
            ${{ runner.os }}-android-
      - name: Deps
        run: |
          sudo apt-get update -y
          sudo apt-get install ccache apksigner -y
      - name: Build
        run: JAVA_HOME=$JAVA_HOME_17_X64 ./.ci/android.sh
        env:
          ANDROID_KEYSTORE_B64: ${{ secrets.ANDROID_KEYSTORE_B64 }}
          ANDROID_KEY_ALIAS: ${{ secrets.ANDROID_KEY_ALIAS }}
          ANDROID_KEYSTORE_PASS: ${{ secrets.ANDROID_KEYSTORE_PASS }}
      - name: Pack
        run: ../../../.ci/pack.sh
        working-directory: src/android/app
        env:
          UNPACKED: 1
      - name: Upload build artifacts
        uses: actions/upload-artifact@v4
        with:
          name: android-artifacts
          path: src/android/app/artifacts/

  release:
    needs: [detect, build]
    runs-on: ubuntu-latest
    steps:
      - name: Download build artifacts
        uses: actions/download-artifact@v4
        with:
          name: android-artifacts
          path: artifacts
      - name: Create GitHub Release and upload assets
        env:
          GH_TOKEN: ${{ github.token }}
          REL: ${{ needs.detect.outputs.release_name }}
          TAG: ${{ needs.detect.outputs.azahar_tag }}
        run: |
          set -euo pipefail
          ls -la artifacts
          NOTES=$(printf 'Automated build of Azahar [%s](https://github.com/%s/releases/tag/%s) with custom features.' "$TAG" "$AZAHAR_REPO" "$TAG")
          gh release create "$REL" -R "$GITHUB_REPOSITORY" \
            --title "$REL" --notes "$NOTES" \
            artifacts/*.apk artifacts/*.aab
```

- [ ] **Step 2: Commit and push the workflow**

```bash
cd /home/moritz/AzaharPlus
git checkout main
git add .github/workflows/sync-and-release.yml
git commit -m "ci: add Azahar auto-sync + signed APK release pipeline"
git push origin main
```

Expected: workflow appears under the repo's Actions tab.

---

## Task 4: Validate the workflow with a dry run

**Files:** none.

- [ ] **Step 1: Trigger a dry run**

```bash
gh workflow run sync-and-release.yml -R mchristoffers/AzaharPlus -f dry_run=true
sleep 5
gh run list -R mchristoffers/AzaharPlus --workflow sync-and-release.yml -L 1
```

Expected: a run appears (status queued/in_progress).

- [ ] **Step 2: Watch the run to completion**

```bash
RID=$(gh run list -R mchristoffers/AzaharPlus --workflow sync-and-release.yml -L 1 --json databaseId --jq '.[0].databaseId')
gh run watch "$RID" -R mchristoffers/AzaharPlus --exit-status
```

Expected: `detect` runs; `sync` reports "Merge clean." and "dry-run: not pushing"; `build`/`release` are **skipped** (dry-run guard). No new tag/release created.

- [ ] **Step 3: Confirm no side effects**

```bash
gh release list -R mchristoffers/AzaharPlus | grep '^mc-' || echo "no mc- releases yet (correct for dry run)"
git ls-remote --tags origin | grep 'mc-' || echo "no mc- tags yet (correct)"
```

Expected: no `mc-*` release or tag exists after the dry run.

---

## Task 5: Write the release-automation runbook

**Files:**
- Create: `docs/RELEASE_AUTOMATION.md`

- [ ] **Step 1: Create the runbook**

Create `docs/RELEASE_AUTOMATION.md`:

```markdown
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
```

- [ ] **Step 2: Commit and push**

```bash
cd /home/moritz/AzaharPlus
git add docs/RELEASE_AUTOMATION.md
git commit -m "docs: add release automation runbook"
git push origin main
```

Expected: file on `main`.

---

## Task 6: First real release + verify signature

**Files:** none.

- [ ] **Step 1: Trigger a real run**

```bash
gh workflow run sync-and-release.yml -R mchristoffers/AzaharPlus
RID=$(gh run list -R mchristoffers/AzaharPlus --workflow sync-and-release.yml -L 1 --json databaseId --jq '.[0].databaseId')
gh run watch "$RID" -R mchristoffers/AzaharPlus --exit-status
```

Expected: all four jobs succeed (build takes a while — NDK compile).

- [ ] **Step 2: Confirm the release exists with an APK**

```bash
gh release view mc-<STABLE> -R mchristoffers/AzaharPlus
gh release download mc-<STABLE> -R mchristoffers/AzaharPlus -D /tmp/mc-apk -p '*.apk'
ls -la /tmp/mc-apk
```

Expected: release `mc-<STABLE>` exists; at least one `.apk` downloads.

- [ ] **Step 3: Verify the APK is signed with the release key**

```bash
apksigner verify --print-certs /tmp/mc-apk/*.apk 2>/dev/null || \
  ~/Android/Sdk/build-tools/*/apksigner verify --print-certs /tmp/mc-apk/*.apk
```

Expected: prints signer certificate info (CN=Moritz Christoffers …), confirming it's signed
with the release keystore rather than a debug key.

---

## Self-Review

**Spec coverage:**
- Track Azahar stable releases by tag → Task 3 `detect` job. ✓
- Layer my features → Task 1 `main` branch + Task 5 runbook. ✓
- Merge on release, PR-and-stop on conflict → Task 3 `sync` job. ✓
- Daily cron + manual + dry_run + include_prereleases → Task 3 `on:` block. ✓
- Signed APK build reusing `.ci/android.sh` → Task 3 `build` job + Task 2 secrets. ✓
- Publish `mc-<tag>` Release with APK → Task 3 `release` job. ✓
- Default branch = `main`, not `AzaharPlus`, no rename → Task 1. ✓
- Dedup via existing `mc-*` release → Task 3 `detect`. ✓
- Submodules recursive → Task 3 `build` checkout. ✓
- Concurrency guard → Task 3 `concurrency:`. ✓
- Same-workflow jobs (no PAT) → Task 3 structure. ✓
- Keystore backup → Task 2 Step 3. ✓
- Dry-run validation before first real run → Task 4. ✓

**Placeholder scan:** `<STABLE>`, `CHANGE_ME_STRONG_PASS`, and `<tag>` are intentional
user-supplied values with explicit instructions, not unfilled plan gaps. No TODO/TBD left.

**Consistency:** Output names (`should_run`, `azahar_tag`, `release_name`, `status`), the
`mc-<tag>` naming, and the `dry_run`/`include_prereleases` inputs are used identically across
all jobs and tasks.
