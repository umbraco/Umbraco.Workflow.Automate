---
name: release-management
description: Creates a release branch for this Umbraco.Automate satellite - bumps the Directory.Packages.props Automate package ranges and version.json to a stable release version for the chosen Umbraco CMS major line. Use when preparing a new release.
allowed-tools: Bash, Read, Edit, AskUserQuestion
---

# Release Manager (satellite)

Prepares a release branch for this repo. This is a **light** version of the core Umbraco.Automate
`release-management` skill — this repo has a single product, no changelog, and no release manifest,
so there is no version-bump analysis, cascade, or manifest generation to do.

## Branch model

- `main` = the **v19** line, and the default branch. Pushes to it build but don't publish; each release is
  cut from it as a `release/*` branch.
- `support/18.x` = the **v18** line
- `support/17.x` = the **v17** line

Releases are cut as `release/YYYY.MM.N` branches. `N` is a single counter shared across **all** lines
in a given month (e.g. `release/2026.07.1` for v18, `release/2026.07.2` for v17 in the same month) —
not a separate counter per line.

## Workflow

1. **Ask which line to release** using AskUserQuestion:
   - v19 (from `main`)
   - v18 (from `support/18.x`)
   - v17 (from `support/17.x`)

   A next-major pre-release line (`v<N>/dev`) is handled only by `main`'s copy of this skill, so run it from a
   `main` checkout.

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
   Find the highest `N` used this month across all lines and use `N+1`. If none this month, `N=1`.

4. **Confirm the branch name** with the user (default: computed name, e.g. `release/2026.07.3`).

5. **Create and check out the release branch** from the correct base:
   ```bash
   git checkout -b release/<name> origin/main            # v19
   git checkout -b release/<name> origin/support/18.x    # v18
   git checkout -b release/<name> origin/support/17.x    # v17
   ```

6. **Bump `Directory.Packages.props`:** every `PackageVersion` for `Umbraco.Automate`, `.Core`, or
   `.Testing` → range `[X.0.0, X.999.999)` where `X` is the target line's major version (19, 18 or 17).
   NuGet resolves a range to its floor, so this is what pulls the stable `X.0.0` package rather than a
   prerelease. Floating `X.0.0-*` does NOT work here — it resolves to the highest *prerelease*, never
   the stable release. Leave product-dependency ranges (`Umbraco.Workflow.Core`) untouched
   — those are managed separately (see "Notes on versions and feeds").

7. **Set `version.json` `"version"`** to the version this release ships. For a line's first stable release that's `X.0.0`, with any pre-release suffix such as `-rc1` dropped. For a patch, keep the version already there: `/post-release-cleanup` patch-bumped it after the last release (e.g. `18.0.1` on `support/18.x`). Check it isn't already on MyGet or NuGet.org.

8. **Show the diff and commit:**
   ```bash
   git add Directory.Packages.props version.json
   git commit -m "build(deps): Release v<X> against Umbraco.Automate <X>.0.0"
   ```
   If steps 6 and 7 changed nothing (usual for a patch), add `--allow-empty`. Without a commit of its own the release branch has no merge commit for `/post-release-cleanup` to tag or for step 3 to count.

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

## Notes on versions and feeds

- **The version must not already be published.** A `release/*` branch is a public build, so it packs
  exactly the `version.json` version. Check both feeds first. After the release,
  `/post-release-cleanup` patch-bumps `version.json` on the line it was cut from (e.g. `19.0.0` to `19.0.1`
  on `main`, `18.0.1` to `18.0.2` on `support/18.x`, `17.0.1` to `17.0.2` on `support/17.x`).
- **Product entries** (here `Umbraco.Workflow.Core`, `[19.0.0, 19.999.999)` on `main`) are left alone.
  The others are `[18.0.0, 18.999.999)` on `support/18.x` and `[17.3.2, 17.999.999)` on `support/17.x`.
  The floor is managed by hand. It is a stable floor because a stable package can't depend on a
  pre-release (NU5104).
- **Feeds differ per line.** The `nuget.config` on `main` lists nuget.org only; `support/18.x` also lists the
  Umbraco Nightly and Prereleases MyGet feeds; `support/17.x` lists nuget.org plus Umbraco Nightly (MyGet),
  with no Prereleases feed. If a needed package (CMS, Licenses, Automate, Workflow)
  isn't on a feed the branch's `nuget.config` lists, stop and ask: don't add a feed to the shipped repo
  without a decision.

## Notes

- Always run from repository root.
- Do not add changelog generation, release manifests, or dependency cascade logic — none of that
  exists in this repo, and adding it is out of scope for this skill.
- If `Directory.Packages.props` has no matching `Umbraco.Automate*` entries for some reason, stop and
  ask the user rather than guessing.
