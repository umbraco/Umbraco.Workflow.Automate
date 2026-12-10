---
name: release-management
description: Creates a release branch for this Umbraco.Automate satellite - bumps the Directory.Packages.props Automate package ranges and version.json to a release version (stable, or a pre-release while a CMS major is in pre-release) for the chosen Umbraco CMS major line. Use when preparing a new release.
allowed-tools: Bash, Read, Edit, AskUserQuestion
---

# Release Manager (satellite)

Prepares a release branch for this repo. This is a **light** version of the core Umbraco.Automate
`release-management` skill — this repo has a single product, no changelog, and no release manifest,
so there is no version-bump analysis, cascade, or manifest generation to do.

## Branch model

- `main` = the **v18** line (at v19 GA, `main` is expected to become the v19 line; not decided yet)
- `v19/dev` = the **v19** line. Long-lived. Pushes to it build but don't publish. Each v19 release
  (`19.0.0-rc1` shipped; the stable `19.0.0` next; an `-rcN` if one is still needed) is cut from it as a
  `release/*` branch.
- `support/17.x` = the **v17** line

Releases are cut as `release/YYYY.MM.N` branches. `N` is a single counter shared across **all** lines
in a given month (e.g. `release/2026.07.1` for v18, `release/2026.07.2` for v17 in the same month) —
not a separate counter per line.

## Workflow

1. **Ask which line to release** using AskUserQuestion:
   - v18 (from `main`)
   - v17 (from `support/17.x`)
   - v19 (from `v19/dev`): the stable `19.0.0` or an `-rcN` — see "v19 path" below

2. **Fetch latest state:**
   ```bash
   git fetch origin --tags
   ```

3. **Determine the next release number for the current month.** Release branches are deleted after
   merge-back (see `/post-release-cleanup`), so there is no live `release/*` branch or date-based tag
   to list. Instead scan merge commit messages on all lines for this month's releases:
   ```bash
   git log origin/main origin/support/17.x origin/v19/dev --merges --oneline \
     --grep="Merge release/$(date +%Y.%m)\." -E
   ```
   Find the highest `N` used this month across all lines and use `N+1`. If none this month, `N=1`.

4. **Confirm the branch name** with the user (default: computed name, e.g. `release/2026.07.3`).

5. **Create and check out the release branch** from the correct base:
   ```bash
   git checkout -b release/<name> origin/main            # v18
   git checkout -b release/<name> origin/support/17.x    # v17
   git checkout -b release/<name> origin/v19/dev         # v19
   ```

6. **Bump `Directory.Packages.props`:** every `PackageVersion` for `Umbraco.Automate`, `.Core`, or
   `.Testing` → range `[X.0.0, X.999.999)` where `X` is the target line's major version (18 or 17;
   for v19 see "v19 path").
   NuGet resolves a range to its floor, so this is what pulls the stable `X.0.0` package rather than a
   prerelease. Floating `X.0.0-*` does NOT work here — it resolves to the highest *prerelease*, never
   the stable release. Leave product-dependency ranges (`Umbraco.Workflow.Core`) untouched
   — those are managed separately (on a v19 release the floor moved at GA, see "v19 path").

7. **Bump `version.json` `"version"`** → stable `X.0.0` (drop any pre-release suffix such as `-rc1`).

8. **Show the diff and commit:**
   ```bash
   git add Directory.Packages.props version.json
   git commit -m "build(deps): Release v<X> against Umbraco.Automate <X>.0.0"
   ```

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

## v19 path (releases cut from `v19/dev`)

This covers every v19 release: an `-rcN`, and the stable `19.0.0`. `v19/dev` already moved its
dependencies and `version.json` to the stable `19.0.0`, so the stable cut changes no files (see
"Empty diff"). The rest of this section describes an `-rcN`; the stable case differs where the bullets say.

A v19 pre-release is published to **both MyGet and NuGet.org**, labelled `-rcN` (first label
`19.0.0-rc1`). It takes the same pipeline path as a stable release: the `release/*` branch makes it a
public build, the Prerelease stage pushes to MyGet, and the Release stage pushes to NuGet.org after
the manual approval. NuGet.org lists it as a pre-release, so `dotnet add package` skips it unless
`--prerelease` is passed. Steps 1-4 and 9 are the same. Steps 5-8 change as below:

- **Stable `19.0.0`.** Cut from `v19/dev` with the values it already holds: Automate and Workflow
  floors `[19.0.0, 19.999.999)`, `version.json` `19.0.0`. Steps 6 and 7 change nothing, so commit with
  `git commit --allow-empty -m "build(deps): Release v19 against Umbraco.Automate 19.0.0"` (see "Empty
  diff"). `/post-release-cleanup` creates its GitHub Release without `--prerelease`.
- **Base branch must exist.** If `origin/v19/dev` is missing, stop and ask: don't create it.
- **Automate range** (an `-rcN` only) -> `[<floor>, 19.999.999)`, where `<floor>` is the Automate
  pre-release this build targets (e.g. `19.0.0-rc1`). It must exist on nuget.org: check that the version
  is listed there, not just on MyGet. `v19/dev` has since moved to `[19.0.0, 19.999.999)`: don't move it
  back to a pre-release floor.
- **`version.json`** for an `-rcN` keeps its pre-release suffix: set it to `<version>`, this package's
  own next unpublished pre-release (usually the one already in the file). For the stable `19.0.0` it is
  `19.0.0`, which `v19/dev` already holds together with the Automate and Workflow floors.
- **The version must not already be published.** A `release/*` branch is a public build, so it
  produces exactly the `version.json` version (`release/*` is in `publicReleaseRefSpec`, so
  `19.0.0-rc1` stays `19.0.0-rc1`). Check both feeds first. After each pre-release,
  `/post-release-cleanup` moves `version.json` on `v19/dev` to the next pre-release (`19.0.0-rc2`).
  After the stable `19.0.0` it patch-bumps to `19.0.1`.
- Commit message for an `-rcN`: `build(deps): Release v19 pre-release <version> against Umbraco.Automate <floor>`.
  The stable `19.0.0` message is in its bullet above.
- **Empty diff.** For any release whose values `v19/dev` already holds, steps 6 and 7 change nothing and
  a plain commit fails with "nothing to commit". That is the first RC (floors `[19.0.0-rc1, …)`,
  `version.json` `19.0.0-rc1`) and the stable `19.0.0` after the dependencies moved on `v19/dev` (floors
  `[19.0.0, 19.999.999)`, `version.json` `19.0.0`). Commit with `git commit --allow-empty -m "<message for that release>"`. Without it the
  release branch has no commit of its own, `/post-release-cleanup`'s merge says "Already up to date", and
  there is no merge commit to tag or for step 3's monthly counter scan.
- **Product entries** (here `Umbraco.Workflow.Core`, `[19.0.0, 19.999.999)` on `v19/dev`) are left alone, as
  for v18/v17 (`[18.0.0, 18.999.999)` on `main`, `[17.3.2, 17.999.999)` on `support/17.x`). Its floor is
  managed by hand. It is a stable floor because a stable package can't depend on a pre-release
  (NU5104). Leave it at `[19.0.0, 19.999.999)` for an `-rcN` cut too.
- The `nuget.config` here lists nuget.org only, so the pre-release restores from nuget.org. If a
  needed pre-release (CMS, Licenses, Automate, Workflow) isn't on nuget.org, stop and ask: don't add
  a feed to the shipped repo without a decision.

## Notes

- Always run from repository root.
- Do not add changelog generation, release manifests, or dependency cascade logic — none of that
  exists in this repo, and adding it is out of scope for this skill.
- If `Directory.Packages.props` has no matching `Umbraco.Automate*` entries for some reason, stop and
  ask the user rather than guessing.
