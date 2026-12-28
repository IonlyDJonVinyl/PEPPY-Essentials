# AGENTS.md: the public PEPPY-Essentials build and download repo

Read all of this before you touch this repo. It is short on purpose. Follow it exactly.

## What this repo is, and what it is not
- `IonlyDJonVinyl/PEPPY-Essentials` (this repo, **public**) holds only: this guide, the build workflow(s), README, LICENSE, notices, pictures, and the **releases** (the downloads) of the ten PEPPY Essentials (Crest, Cycle, Dispersion, Equalizer, Fold Clipper, Glance, Impact, Prism, RingDuck, Saturator).
- The source code lives in the **private** repo `IonlyDJonVinyl/peppy-plugins-source` (folders Crest, Cycle, Dispersion, Equalizer, FoldClipper, Glance, Impact, Prism, RingDuck, Saturator, Shared, updater). All code work happens there, never here. Locally: the working folders in `D:\PEPPY_PLUGINS`, synced into the git repo `D:\PEPPY_PLUGINS\release-source` (= peppy-plugins-source) with `sync.py`. Other sessions work in `D:\PEPPY_PLUGINS` too: never touch Monolith (not an Essential) or folders you were not asked about.
- This repo is public only because GitHub runs Mac builds for free in public repos. The owner does not pay for Mac builds. Never suggest paying, never move builds to a private repo.

## Things that must never break
1. **The repo name and visibility.** The plug-in's built-in updater, the PEPPY website (peppymakesmusic.com) and older download links read `github.com/IonlyDJonVinyl/PEPPY-Essentials/releases`. Never rename this repo, never make it private, never delete or edit existing releases, tags or their assets.
2. **Asset names.** Releases use tag `v<version>` and exactly these files: per plugin `PEPPY-<Name>-v<version>-Windows-x64.zip` and `...-macOS-Universal.zip`, plus the bundles `PEPPY-Essentials-v<version>-Windows-x64.zip` and `...-macOS-Universal.zip`, each with a `.sha256` next to it (names as in release v1.3.0: Crest, Cycle, Dispersion, Equalizer, Fold-Clipper, Glance, Impact, Prism, RingDuck, Saturator). The updater and the site depend on these names. Do not rename them.
3. **No source here, ever.** Do not copy, commit or upload any file of the private repo into this repo: not as a file, artifact, log line or release asset. Only finished zips (and their checksums) leave a build.
4. **The secret.** `SOURCE_KEY` is a read-only deploy key for `peppy-plugins-source`. Never print it, never `echo` secrets, and never add triggers that run with secrets on other people's code (no `pull_request`, no `pull_request_target`, no `push`). Workflows here stay `workflow_dispatch` only.
5. Never force-push here and never rewrite this repo's history.
6. `export-public.py` no longer exists as a step: never copy source into this repo again. There is no `source/` folder here any more; the workflows check the private repo out into `source/` during the run only.

## How to build and release
Everything before the Mac build stays as before (build, test, `package.py` in `D:\PEPPY_PLUGINS`). Then:
1. `sync.py`, then in `D:\PEPPY_PLUGINS\release-source`: `git add -A`, commit with `[skip ci]`, push. Note the branch: `git -C D:\PEPPY_PLUGINS\release-source branch --show-current`.
2. Mac tests first (about 6 minutes): `gh workflow run mac-tests.yml -R IonlyDJonVinyl/PEPPY-Essentials -f ref=<branch> [-f only=<Folder>]`.
3. Mac build (about 20-30 minutes): `gh workflow run mac.yml -R IonlyDJonVinyl/PEPPY-Essentials -f ref=<branch>`. A push no longer starts it.
4. `gh run download <run id> -R IonlyDJonVinyl/PEPPY-Essentials -D <empty folder>`, then `package-mac.py <version> <folder>` makes the Mac bundle.
5. Only after the owner says yes: publish as pre-release with both systems, test the updaters (`updater/test-windows-update.ps1`, and `gh workflow run check-release.yml -R IonlyDJonVinyl/PEPPY-Essentials -f ref=<branch> -f version=<x.y.z>`), then mark it latest. `updater/make-readmes.py <version> mac` writes the READMEs and notes.

## If a build fails
- Read the log: `gh run view <run id> -R IonlyDJonVinyl/PEPPY-Essentials --log-failed`.
- Fix the cause in the private repo, push it there, and build again. Do not weaken tests and do not edit the workflow to skip steps.
- "Permission denied (publickey)" or "repository not found" at "Get private source" means the deploy key is missing or was removed. Tell the owner; do not create tokens or keys without their yes.

## Changing this repo itself
Only the workflows, this guide and the README should ever change. Keep each commit small, explain it, and end the commit message with the attribution line your instructions give.

## The other PEPPY plug-ins
All follow this pattern: a public repo under the name the updater uses (only builds and releases) plus private source.
OTTer -> OTTer-source; Onyx -> Onyx-source; TapeStop9000 -> TapeStop9000-source;
PEPPY-Essentials, PEPPYPHAT, PEPPY-Parametric-EQ-2, PEPPY-Red-Overdrive -> peppy-plugins-source (one private repo, one folder each).
Each public repo has its own AGENTS.md; read that one, do not assume.
