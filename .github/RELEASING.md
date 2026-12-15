# Release Process

Manual GitHub Actions workflow for releasing xeokit-convert to NPM.

## Quick Steps

1. **Prepare Release**
   - Update the version in `package.json` and `package-lock.json` (`npm version <version> --no-git-tag-version`)
   - Add release notes to the top of `CHANGELOG.md`, under a `# [v<version>](<compare link>)` header.
     Without a matching header, the GitHub release notes are just "Release v<version>"
   - Commit and push changes

2. **Trigger Release**
   - Go to **Actions** → **Release** workflow
   - Click **Run workflow**
   - Enter the branch to release from (default: `main`)
   - Click **Run workflow**

## What the Workflow Does

1. Checks out the specified branch (HEAD)
2. Installs dependencies (`npm ci`)
3. Builds the docs and types (`npm run build`)
4. Publishes to NPM
5. Creates GitHub release with changelog notes

## Release Types

- **Main branch**: Normal release, NPM tag `latest`
- **Other branches**: Pre-release, NPM tag `next`.
  Use a pre-release version such as `1.4.0-beta.1`, because a version can be published to NPM only once

## Authentication

- **NPM**: [trusted publishing](https://docs.npmjs.com/trusted-publishers) (OIDC), no token needed.
  The trusted publisher of `@xeokit/xeokit-convert` on npmjs.com must:
  - point to the `xeokit/xeokit-convert` repository and the `release.yaml` workflow
  - allow the `npm publish` action
  - be used for a first successful publish within 2 days of its creation, otherwise it expires
- **GitHub**: `GITHUB_TOKEN`, auto-provided by GitHub

## Troubleshooting

- **Build fails**: Verify code builds locally first
- **NPM publish fails**: Check the trusted publisher settings on npmjs.com, then re-run the workflow
- **GitHub release creation fails**: The version is already on NPM, so don't re-run the workflow.
  Create the GitHub release `v<version>` manually, targeting the released branch.
  Mark it as a pre-release if that branch isn't `main`
