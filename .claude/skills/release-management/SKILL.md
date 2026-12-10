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

- `main` = the **v19** line. Pushes to it build but don't publish. The stable `19.0.0` is the next release
  (only `19.0.0-rc1` has shipped); each release is cut from it as a `release/*` branch.
- `support/18.x` = the **v18** line
- `support/17.x` = the **v17** line

Releases are cut as `release/YYYY.MM.N` branches. `N` is a single counter shared across **all** lines
in a given month (e.g. `release/2026.07.1` for v18, `release/2026.07.2` for v17 in the same month) —
not a separate counter per line.

## Workflow

1. **Ask which line to release** using AskUserQuestion:
   - v19 (from `main`): the stable `19.0.0` first, see "Stable 19.0.0" below
   - v18 (from `support/18.x`)
   - v17 (from `support/17.x`)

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
   `.Testing` → range `[X.0.0, X.999.999)` where `X` is the target line's major version (19, 18 or 17;
   for the first stable `19.0.0` see "Stable 19.0.0").
   NuGet resolves a range to its floor, so this is what pulls the stable `X.0.0` package rather than a
   prerelease. Floating `X.0.0-*` does NOT work here — it resolves to the highest *prerelease*, never
   the stable release. Leave product-dependency ranges (`Umbraco.Workflow.Core`) untouched
   — those are managed separately (on v19 the floor moved by hand at GA, see "Stable 19.0.0").

7. **Set `version.json` `"version"`** to the version this release ships. For a line's first stable release that's `X.0.0`, with any pre-release suffix such as `-rc1` dropped. For a patch, keep the version already there: `/post-release-cleanup` patch-bumped it after the last release (e.g. `18.0.1` on `support/18.x`). Check it isn't already on MyGet or NuGet.org.

8. **Show the diff and commit:**
   ```bash
   git add Directory.Packages.props version.json
   git commit -m "build(deps): Release v<X> against Umbraco.Automate <X>.0.0"
   ```
   If steps 6 and 7 changed nothing (usual for a patch, and for the stable `19.0.0` from `main`), add `--allow-empty`. Without a commit of its own the release branch has no merge commit for `/post-release-cleanup` to tag or for step 3 to count.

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

## Stable 19.0.0 (cut from `main`)

`main` already holds the `19.0.0` values: Automate and Workflow floors `[19.0.0, 19.999.999)` and
`version.json` `19.0.0`. Steps 6 and 7 change nothing, so commit with:

```bash
git commit --allow-empty -m "build(deps): Release v19 against Umbraco.Automate 19.0.0"
```

Without `--allow-empty` a plain commit fails with "nothing to commit". Without a commit of its own the
release branch has no merge commit for `/post-release-cleanup` to tag ("Already up to date"), or for
step 3's monthly counter scan. Steps 1-5 and 9 are the same. The package goes to MyGet and NuGet.org like
any stable release, and its GitHub Release is Latest with no `--prerelease`.

After `19.0.0`, v19 releases follow steps 1-9 with X = 19, cut from `main`. Each is a patch, so step 7 keeps the version and step 8 needs `--allow-empty`. v19 won't cut another `-rcN`.

- **The version must not already be published.** A `release/*` branch is a public build, so it packs
  exactly the `version.json` version. Check both feeds first. After the release,
  `/post-release-cleanup` patch-bumps `version.json` on `main` to `19.0.1`.
- **Product entries** (here `Umbraco.Workflow.Core`, `[19.0.0, 19.999.999)` on `main`) are left alone.
  The others are `[18.0.0, 18.999.999)` on `support/18.x` and `[17.3.2, 17.999.999)` on `support/17.x`.
  The floor is managed by hand. It is a stable floor because a stable package can't depend on a
  pre-release (NU5104).
- The `nuget.config` on `main` lists nuget.org only. If a needed package (CMS, Licenses, Automate,
  Workflow) isn't on nuget.org, stop and ask: don't add a feed to the shipped repo without a decision.

## Notes

- Always run from repository root.
- Do not add changelog generation, release manifests, or dependency cascade logic — none of that
  exists in this repo, and adding it is out of scope for this skill.
- If `Directory.Packages.props` has no matching `Umbraco.Automate*` entries for some reason, stop and
  ask the user rather than guessing.
