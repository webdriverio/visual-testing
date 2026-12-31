---
name: visual-testing-release
description: >-
  Write changesets, release the packages and backport fixes to the maintenance
  branches of this repository (Changesets v3 on `main`,
  `v10` and `v9` maintenance branches). Use when a change needs a changeset,
  when preparing a release, or when a fix must go to `v10` or `v9`.
metadata:
  internal: true
---

# Release and backports

Read [CONTRIBUTING.md](../../../CONTRIBUTING.md#branches-and-versions) first:
it has the branch table (`main`, `v10`, `v9`) and the npm tags.

## Changesets

- Add one with `pnpm changeset`, or write `.changeset/<short-name>.md` by hand:

  ```md
  ---
  "@wdio/visual-service": patch
  ---

  fix: one line that users can read in the changelog

  Optional details: what users saw before, what changes for them.
  ```

- Name every package whose published behavior changes. A fix in
  `@wdio/image-comparison-core` that users see through the service needs only
  the core package; the dependents get a patch bump from Changesets.
- `patch` for fixes, `minor` for new options or commands, `major` only after a
  maintainer agreed.
- No changeset for changes to tests, CI, docs of this repository, or
  development dependencies only.
- Do not edit `CHANGELOG.md` files.

## Prerelease mode

- `main` releases v11 with the npm tag `latest`. It is not in prerelease
  mode.
- For a next major version, a maintainer can put `main` in prerelease mode
  again (`pnpm changeset pre enter next`): a release then publishes `-next.N`
  versions with the `next` npm tag. After a prerelease, Changesets v3 moves the
  used changesets to `.changeset/pre/`, and they are used again for the final
  changelog. The final release exits this mode (`pnpm changeset pre exit`) —
  only when a maintainer decides it.

## Release

The [release workflow](../../../.github/workflows/release.yml) runs on every
push to `main`. Nobody starts it by hand.

1. A merge with a changeset opens the version PR "chore: release" (branch
   `changeset-release/main`), or updates it. The workflow starts `checks`,
   `android emulator` and `ios simulator` on that branch, because a PR opened
   with `GITHUB_TOKEN` starts no workflow. The cloud jobs of `e2e` do not run
   on it.
2. Another WebdriverIO member reviews and approves the version PR. Merge it
   after its last update: a changeset merged later is not in it, and the
   release waits for the next version PR.
3. The merge starts the workflow again. It packs the new versions, then waits
   for an approval of the `release` environment (`project-publishers`). After
   the approval it publishes to npm with trusted publishing (OIDC), creates
   the tags and the GitHub releases, and checks the provenance on npm.

Other merges (for example Dependabot updates) find no changeset and no new
version, so the workflow does nothing.

The `release` environment (required reviewers `project-publishers`, branch
`main`) and the `npm` environment (branch `main`, no reviewers) are repository
settings. The publish job fails if nobody approved the `release` environment.

`v10` and `v9` still use the manual release workflow of their own branch: run
it by hand on that branch, merge its "Version Packages" PR, then run it again.
Use the `production` release type.

## Backports

- Backports are on request only. A backport is a separate PR against `v10`
  or `v9`, with its own changeset.
- Check that the fix applies: `v10` supports WebdriverIO v9 and v10, `v9`
  supports WebdriverIO v9 only.
- Run the same proof on the maintenance branch (see
  [verify-visual-testing](../verify-visual-testing/SKILL.md)).
