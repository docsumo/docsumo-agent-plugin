# Releasing

- `staging`: changes are merged here first. Testers can install it.
- `main`: the default branch, which every user installs. A merge into `main` with a higher version is released
  automatically.

Nothing is built or deployed: clients read the plugin straight from the branch. Claude Code delivers a change only when
the `version` in `plugin.json` changes; Codex picks up every commit. A release adds a `v<version>` tag that people can
pin to and roll back to, and a page of notes.

## Version

Set `version` in both `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`. They must match, and
`marketplace.json` never carries one. Use patch for fixes and wording, minor for new skills or tools, and major for
breaking changes such as a new sign-in method. Pre-releases use a suffix such as `0.2.0-rc1`; stay within `rc1` to
`rc9`, because version sorting puts `rc10` before `rc2`.

**The one fixed rule:** a pull request into `main` carries a stable version higher than the one on `main` and every
release. The Validate check fails otherwise. Everything before that is up to you, for example:

- **Two pull requests:** merge a change into `staging` with its stable version (say `0.2.0`), then open a pull request
  from `staging` into `main`.
- **Testers first, on `staging`:** give `staging` a pre-release version (`0.2.0-rc1`, then `0.2.0-rc2`) so testers who
  follow it get each round, then set `0.2.0` before the pull request into `main`.
- **Testers first, from a feature branch:** publish a pre-release from the feature branch (below), then merge it into
  `staging` with the stable version.

## Stable release (automatic)

Open the pull request into `main`, titled for example `[Merge Main] v0.2.0: …` (a suggested convention, see
[CONTRIBUTING.md](../CONTRIBUTING.md#pull-requests)). Label it `release`, so the notes list the changes rather than the
release pull request itself, and merge it. The Release workflow creates the `v<version>` tag on the merge commit and a
GitHub Release marked **Latest**, with notes listing the pull requests merged since the last stable release, grouped by
label. Edit the notes on the release page if they need more context.

If the publish job fails:

- **A passing problem** (a GitHub outage, a setting): fix it and re-run the job from the **Actions** tab.
- **A problem in the merged commit** (for example a version that was already released): fix it in a pull request into
  `main` that raises the version. A re-run uses the same commit, so it fails the same way.
- **To publish by hand instead:** open **Releases > Draft a new release**, set **Target** to `main`, create the tag
  `v<version>`, set **Previous tag** to the last stable release, click **Generate release notes** and publish.

## Pre-release (by hand)

A pre-release gives testers a fixed copy of any branch:

1. Set a pre-release version, such as `0.2.0-rc1`, in both `plugin.json` files on the branch.
2. Open **Releases > Draft a new release**. Set **Target** to the branch and create the tag `v` plus the version, for
   example `v0.2.0-rc1`.
3. Leave the title empty or set it to the tag, click **Generate release notes**, select **Pre-release** and publish.
4. Testers install it with `#v0.2.0-rc1` (Claude Code) or `@v0.2.0-rc1` (Codex) in place of the plain repository name
   in the install commands. A pinned install gets no updates, so they reinstall for the next one.

The Release workflow checks every release published by hand and fails when:

- the tag is not `v` plus the version in both `plugin.json` files, or the title is something other than the tag;
- the notes are empty;
- a pre-release has a version without a pre-release part;
- a stable release is not on `main` or has a pre-release version;
- the version is not higher than every stable release.

Releases are immutable once published: their tag can't be moved or reused. If one is wrong, fix the cause and publish
the next one, for example `v0.2.0-rc2`.

## Hotfix

Branch from `main` as `hotfix/…`, raise the patch version (for example `0.2.1`) and open a pull request into `main`.
Its release follows automatically. Then open a pull request from `main` into `staging` and merge it with a merge commit,
so `staging` keeps the fix.

## Rolling back

Revert the change, raise the version (for example `0.2.1`), and merge it into `main`. Its release follows
automatically. Never set `main` back to an older version number: always move forward. Someone who needs an older
release right away can pin it, as [GUIDE.md](../GUIDE.md#use-an-earlier-version) describes.

## Check locally

Before opening a pull request into `main`:

```bash
git fetch --prune --tags origin
python3 .github/scripts/plugin_version.py check --stable --newer-than origin/main
```
