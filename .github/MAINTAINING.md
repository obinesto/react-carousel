# Maintainer guide

Run the checks below before preparing a release. The release workflow stages the package on npm. A maintainer approves it with 2FA, updates the source version, and tags the published commit.

[Stage a release](#stage-a-release-from-publish) · [Review the package](#review-and-approve-a-release) · [Update the version](#after-publication) · [Create the GitHub release](#create-a-github-release-and-notes)

## Verification

Use Node.js 26 or later.

```bash
npm ci
npm run typecheck
npm test -- --runInBand
npm run test:release
npm run build:package
npm run test:package
```

The package check validates packed file names, TypeScript declarations, CommonJS loading, and ESM loading.

## Stage a release from publish

The `publish.yml` workflow validates pull requests that target `publish`.
Merge a release PR into `publish` to run CI and stage the release.
The `publish` branch requires pull requests for updates.
Updates to `main` do not trigger this release workflow.
The version becomes public only after you approve it on npm with 2FA.
Tag pushes do not stage packages.
The workflow uses npm trusted publishing. It does not use an npm token.

### First publication

For a package with no published versions, the release planner uses the version in `package.json` without incrementing it.
For example, `1.0.0` is staged as `1.0.0`.
The npm staging placeholder `0.0.0-stage` also counts as an initial publication, not an approved release.

CI requires a configured trusted publisher and permission to publish the package.
If the new package has no npm settings page for that configuration, stage it from an authenticated local session:

```bash
npm login
npm ci
npm run build:package
npm stage publish --access public --tag latest
```

Staging a new name creates a public `0.0.0-stage` placeholder. Staged code requires approval before publication.
See [npm staged publishing](https://docs.npmjs.com/staged-publishing/) for new-package behavior.
Configure the trusted publisher in the package settings, then review the pending stage using the approval steps below.
Resolve that stage before another CI run attempts the same version.

### Trusted publisher setup

Configure the trusted publisher in the npm package settings:

1. Select GitHub Actions as the publisher.
2. Set the owner to `obinesto`.
3. Set the repository to `react-carousel`.
4. Set the workflow filename to `publish.yml`.
5. Leave the environment name empty.
6. Leave **Allow npm publish** unchecked.
7. Leave **Allow npm dist-tag** unchecked.
8. Enable 2FA on your npm account.

`npm stage publish` is allowed without either checkbox.
The workflow cannot approve releases or change tags on existing versions.

See [npm trusted publishing](https://docs.npmjs.com/trusted-publishers/) for the setup procedure.

### Version selection

The workflow checks npm's `latest` tag and the published version list before selecting an update to an existing package.
It also checks fetched Git tags for a target version collision.
Git tags do not override npm's version history.
An existing package with missing or inconsistent `latest` metadata stops the workflow.
Registry access errors and network failures are not treated as first publications.

For an existing package with `latest` set to `1.0.0`, these rules apply:

| package.json version | Result                                            |
| ---------------------- | --------------------------------------------------- |
| `1.0.0`              | Stage `1.0.1` for approval with the `latest` tag. |
| `1.0.1`              | Stage the next patch.                             |
| `1.1.0`              | Stage the next minor release.                     |
| `2.0.0`              | Stage the next major release.                     |
| `1.0.2` or `1.1.7`   | Stop. The version skips a release step.           |
| Older version        | Stop. Update from the current `latest` version.   |

npm cannot replace a published version, including the current `latest` version.
Unpublishing does not permit version reuse.
See [npm publish](https://docs.npmjs.com/cli/commands/npm-publish/) for this restriction.
The unchanged-version rule stages a new patch as the replacement release.

## Review and approve a release

1. Open the successful Actions run and read the release summary.
2. Sign in to npm and open **Staged Packages** in your account.
3. Check the package name, version, source commit, contents, and `latest` tag.
4. Approve the stage and complete 2FA to publish it.
5. Reject the stage if you do not want to publish it.

You can also review and approve through an authenticated local npm CLI:

```bash
npm stage list @obinesto/react-carousel
npm stage view <stage-id>
npm stage approve <stage-id>
```

Approval requires 2FA. CI does not perform this step.
See [npm staged publishing](https://docs.npmjs.com/staged-publishing/) for details.

Resolve pending stages before submitting another release for this package.
Pending stages reserve their version numbers but do not update the public `latest` tag.
The workflow uses public registry metadata and cannot list pending stages with its OIDC credentials.
A retry or another push can therefore encounter a staged version conflict.
Review the existing stage on npm. Approve it, or reject it before retrying.
Do not approve an older stage after a newer version becomes public.
Reject it and prepare a release from the current `latest` version instead.

## After publication

The workflow changes `package.json` and `package-lock.json` only in its build workspace.
It does not push commits or Git tags.
After publication, update both files to the published version before the next release:

```bash
npm version 1.0.0 --no-git-tag-version --ignore-scripts
```

Use the actual published version in this command.
An older source version cannot trigger another automatic patch.
The Actions summary reports the selected version and any release-policy error.
Registry, authentication, validation, and staging failures stop the release and show recovery guidance.
The workflow rechecks the public registry immediately before staging the tested tarball.
For an initial publication, this check stops the release if a published version has appeared since planning.
Successful staging does not mean that the version is public.
If staging succeeds but reporting fails, check npm's Staged Packages before retrying.
Rerunning a commit already published as `latest` skips publication when npm's `gitHead` matches.
External publishers can still race with CI or your approval step.
npm rejects a duplicate version instead of replacing it.

## Create a GitHub release and notes

Write the release body in `.github/releases/vMAJOR.MINOR.PATCH.md`, such as `.github/releases/v1.0.0.md`.
Use Markdown to describe the features, fixes, breaking changes, and required consumer actions for that version.
Only include sections relevant to the release.
Commit the file before staging the npm release so the published source commit contains its notes.

Create the tag after you approve the release and its version is public on npm.
Use stable version tags in the form `vMAJOR.MINOR.PATCH`, such as `v1.0.0`.

1. Read the published version and its source commit:

   ```bash
   npm view @obinesto/react-carousel@1.0.0 version gitHead --json
   ```

2. Fetch the repository history and existing tags:

   ```bash
   git fetch origin --tags
   ```

3. Check the published source commit:

   ```bash
   git show --no-patch PUBLISHED_COMMIT
   ```

4. Create an annotated tag at that commit and push only that tag:

   ```bash
   git tag -a v1.0.0 PUBLISHED_COMMIT -m "Release v1.0.0"
   git push origin v1.0.0
   ```

Replace `1.0.0` with the published version in each command.
Replace `PUBLISHED_COMMIT` with the exact `gitHead` returned by npm.
Use that commit even if your local branch has newer commits.
If npm has no `gitHead`, confirm the source commit from the release workflow before tagging.
If the tag already exists, verify its commit. Do not overwrite it.
Pushing the tag starts the `GitHub Release Notes` workflow in `github-release.yml`.
The tagged commit must contain this workflow file and the matching release-notes file.
It creates a GitHub Release associated with that exact tag and uses the Markdown file as its body.
A missing, empty, or unreadable notes file stops release creation.

Open the release page to review or edit the notes.
If a release already exists for the tag, the workflow leaves its notes and publication state unchanged.
Other tag formats and tag deletion events do not create releases.
If the workflow fails, fix the reported issue and rerun the failed job from Actions.
Tag creation and remote pushes remain maintainer actions.
