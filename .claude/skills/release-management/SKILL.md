---
name: release-management
description: Creates a release branch for this Umbraco.Automate satellite - bumps the Directory.Packages.props Automate package ranges and version.json to a stable release version for the chosen Umbraco CMS major line, or to an -rcN pre-release for the next major's v<N>/dev line. Use when preparing a new release.
allowed-tools: Bash, Read, Edit, AskUserQuestion
---

# Release Manager (satellite)

Prepares a release branch for this repo. This is a **light** version of the core Umbraco.Automate
`release-management` skill — this repo has a single product, no changelog, and no release manifest,
so there is no version-bump analysis, cascade, or manifest generation to do.

## Branch model

- `main` = the **v19** line. Pushes to it build but don't publish. Each release is cut from it as a
  `release/*` branch.
- `support/18.x` = the **v18** line
- `support/17.x` = the **v17** line
- `v<N>/dev` = the next major's pre-release line (for example `v20/dev`), only while that major is in
  beta or RC. It exists only then: see "Pre-release path".

Releases are cut as `release/YYYY.MM.N` branches. `N` is a single counter shared across **all** lines
in a given month (e.g. `release/2026.07.1` for v18, `release/2026.07.2` for v17 in the same month) —
not a separate counter per line.

## Workflow

1. **Ask which line to release** using AskUserQuestion:
   - v19 (from `main`)
   - v18 (from `support/18.x`)
   - v17 (from `support/17.x`)
   - v<N> (from `v<N>/dev`), only when that branch exists: an `-rcN` pre-release. Follow "Pre-release path" below instead of the steps here where it says so.

2. **Fetch latest state:**
   ```bash
   git fetch origin --tags
   ```

3. **Determine the next release number for the current month.** Release branches are deleted after
   merge-back (see `/post-release-cleanup`), so there is no live `release/*` branch or date-based tag
   to list. Instead scan merge commit messages on all lines for this month's releases:
   ```bash
   git log origin/main origin/support/18.x origin/support/17.x --merges --oneline \
     --grep="Merge release/$(date +%Y.%m)\." -E
   ```
   When `origin/v<N>/dev` exists, add it to the list of refs: pre-release merges live only there until GA.
   Find the highest `N` used this month across all lines and use `N+1`. If none this month, `N=1`.

4. **Confirm the branch name** with the user (default: computed name, e.g. `release/2026.07.3`).

5. **Create and check out the release branch** from the correct base:
   ```bash
   git checkout -b release/<name> origin/main            # v19
   git checkout -b release/<name> origin/support/18.x    # v18
   git checkout -b release/<name> origin/support/17.x    # v17
   git checkout -b release/<name> origin/v<N>/dev        # v<N> pre-release line, see "Pre-release path"
   ```

6. **Bump `Directory.Packages.props`:** every `PackageVersion` for `Umbraco.Automate`, `.Core`, or
   `.Testing` → range `[X.0.0, X.999.999)` where `X` is the target line's major version (19, 18 or 17).
   An `-rcN` on `v<N>/dev` uses the pre-release floors in "Pre-release path" instead.
   NuGet resolves a range to its floor, so this is what pulls the stable `X.0.0` package rather than a
   prerelease. Floating `X.0.0-*` does NOT work here — it resolves to the highest *prerelease*, never
   the stable release. Leave product-dependency ranges (`Umbraco.Workflow.Core`) untouched
   — those are managed separately (on v19 the floor moved by hand at GA, see "Pre-release path").

7. **Set `version.json` `"version"`** to the version this release ships. For a line's first stable release that's `X.0.0`, with any pre-release suffix such as `-rc1` dropped. For a patch, keep the version already there: `/post-release-cleanup` patch-bumped it after the last release (e.g. `18.0.1` on `support/18.x`). Check it isn't already on MyGet or NuGet.org.

8. **Show the diff and commit:**
   ```bash
   git add Directory.Packages.props version.json
   git commit -m "build(deps): Release v<X> against Umbraco.Automate <X>.0.0"
   ```
   If steps 6 and 7 changed nothing (usual for a patch, for the first stable `<N>.0.0` cut from `main` after GA, and for a pre-release that `v<N>/dev` already holds values for), add `--allow-empty`. Without a commit of its own the release branch has no merge commit for `/post-release-cleanup` to tag or for step 3 to count.

9. **Report next steps:**
   ```
   ✓ Created release branch: release/2026.07.3
   ✓ Bumped Directory.Packages.props + version.json to 18.0.0

   Next steps:
   - Push: git push -u origin release/2026.07.3
   - CI (azure-pipelines.yml, the shared Umbraco.Build template) runs on push: Build, SBOM and Test,
     then Prerelease pushes the package to MyGet, then Release waits for manual approval and pushes
     it to NuGet.org
   - Approve "Wait for manual approval" in the run's Release stage to push to NuGet.org
   - Once both publish stages are green, run /post-release-cleanup to merge back, tag, and create the GitHub Release
   ```

## Pre-release path (next major, while it's in beta or RC)

Use this for the next CMS major `<N>` (v20 is the next) while it's in beta or RC. v19 ran this way
until 10-12-2026. Steps 1-9 apply, with the changes below.

**The line.** Pre-release work lives on a long-lived `v<N>/dev` branch cut from `main`. Pushes to it
build but never publish: it isn't in `publicReleaseRefSpec`, so its builds pack as
`<N>.0.0--rcM.preview.<height>.g<sha>`. `main` stays the stable line meanwhile. At GA, `main` is
fast-forwarded to `v<N>/dev`, the old `main` tip becomes `support/<N-1>.x`, and `v<N>/dev` is deleted.

When you create `v<N>/dev`, add it to the `trigger` and `pr` include lists in `azure-pipelines.yml`.

**An `-rcN` pre-release** (the first is `<N>.0.0-rc1`):

- **Base and merge-back.** Cut `release/*` from `origin/v<N>/dev` (step 5), and `/post-release-cleanup`
  merges it back into `v<N>/dev`, never `main`.
- **Pipeline.** Same `release/*` path as a stable release: the package goes to MyGet, then NuGet.org
  after the manual approval. A `release/*` build packs exactly the `version.json` version, so check
  neither feed has it.
- **Floors (step 6).** Every `Umbraco.Automate`, `.Core` and `.Testing` entry →
  `[<floor>, <N>.999.999)`, where `<floor>` is the Automate pre-release the build targets (it must exist
  on nuget.org) and never lower than what `v<N>/dev` already holds. A floating
  `<N>.0.0-*` still doesn't work: it resolves to the highest pre-release. `Umbraco.Workflow.Core` stays
  untouched in this skill: move it by hand when Workflow's RC moves.
- **`version.json` (step 7).** `<N>.0.0-rc1` for the first, then keep what's there:
  `/post-release-cleanup` bumps it to the next `-rcN`.
- **Commit (step 8).** `build(deps): Release v<N> pre-release <version> against Umbraco.Automate <floor>`,
  for example `build(deps): Release v20 pre-release 20.0.0-rc1 against Umbraco.Automate 20.0.0-rc1`. If `v<N>/dev` already holds those values, add `--allow-empty` (step 8 says why).
- **Stop condition.** If a needed pre-release (CMS, Licenses, Automate, Workflow) isn't on nuget.org,
  stop and ask. Don't add a feed to the shipped repo without a decision.

**First stable `<N>.0.0` at GA.** Start only when CMS, Licenses, Automate and Workflow `<N>` are all
stable on nuget.org. If one isn't, stop and ask. v19 did it in this order:

1. **Move the values on `v<N>/dev`, by PR.** `Umbraco.Automate`, `.Core` and `.Testing` →
   `[<N>.0.0, <N>.999.999)`, `version.json` → `<N>.0.0`. Move `Umbraco.Workflow.Core` by hand to the first
   stable Workflow floor: a stable package can't depend on a pre-release (NU5104).
2. **Bring `main` into `v<N>/dev`, by PR.** `main` may have moved since `v<N>/dev` was cut (stable
   patches). Merge `origin/main` into `v<N>/dev`, and on conflicts in `version.json`,
   `Directory.Packages.props`, `global.json`, `Directory.Build.props` and `nuget.config` keep the `<N>`
   values. If `main` still can't fast-forward to `v<N>/dev` afterwards, stop and ask.
3. **Switch `main`.** Create `support/<N-1>.x` at the old `main` tip, fast-forward `main` to `v<N>/dev`,
   delete `v<N>/dev`, and drop `v<N>/dev` from the `azure-pipelines.yml` trigger and PR lists. Update this
   skill's Branch model and the copies in `CLAUDE.md`. Also update `support/<N-1>.x` and any older support
   lines, so their `CLAUDE.md` and skills name `main` as v`<N>`.
4. **Cut `<N>.0.0` from `main`** with the normal stable flow (steps 1-9, X = `<N>`). `main` already holds
   every value, so steps 6 and 7 change nothing and step 8 needs `--allow-empty`:
   `git commit --allow-empty -m "build(deps): Release v<N> against Umbraco.Automate <N>.0.0"`.
   `/post-release-cleanup` merges it back into `main`, tags `release-<N>.0.0`, creates a Latest GitHub
   Release (no `--prerelease`, no `--latest=false`), and patch-bumps `main` to `<N>.0.1`.

After GA, `<N>` releases are patches from `main`: steps 1-9 as usual.

## Stable-release checks

- **The version must not already be published.** A `release/*` branch is a public build, so it packs
  exactly the `version.json` version. Check both feeds first. After a stable release,
  `/post-release-cleanup` patch-bumps `version.json` on the line (`19.0.0` → `19.0.1` on `main`).
- **Product entries** (here `Umbraco.Workflow.Core`, `[19.0.0, 19.999.999)` on `main`) are left alone.
  The others are `[18.0.0, 18.999.999)` on `support/18.x` and `[17.3.2, 17.999.999)` on `support/17.x`.
  The floor is managed by hand. It is a stable floor because a stable package can't depend on a
  pre-release (NU5104).
- **Feeds differ per line.** `main` lists nuget.org only, `support/18.x` adds the Umbraco Nightly and
  Prereleases MyGet feeds, and `support/17.x` adds Umbraco Nightly. If a needed package (CMS, Licenses, Automate,
  Workflow) isn't on a feed the branch's `nuget.config` lists, stop and ask: don't add a feed to the shipped repo without a decision.

## Notes

- Always run from repository root.
- Do not add changelog generation, release manifests, or dependency cascade logic — none of that
  exists in this repo, and adding it is out of scope for this skill.
- If `Directory.Packages.props` has no matching `Umbraco.Automate*` entries for some reason, stop and
  ask the user rather than guessing.
