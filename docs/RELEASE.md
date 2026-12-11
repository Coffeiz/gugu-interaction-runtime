# Release guide

[中文](./RELEASE_zh.md) · English

## Prepare the release

1. Choose the version based on public API compatibility. Use a patch for compatible fixes, a minor for compatible features, and a major for breaking changes.
2. Update the version in `package.json` and `package-lock.json`, plus the version badges in both root READMEs. Add the release entry to [CHANGELOG.md](../CHANGELOG.md).
3. Check the diff from the previous release tag against the candidate commit. For packaging changes, inspect `npm pack --dry-run` and verify the library entries and declarations ship without demo, benchmark, or test files.
4. After pushing the release commit, verify that test, E2E, and build jobs in the [CI workflow](../.github/workflows/ci.yml) pass for that exact commit on `main`.

## Changelog and release notes

Keep the latest release first and use `## vX.Y.Z — YYYY-MM-DD`. Group user-visible changes under New Features, Improvements, Fixes, and Breaking Changes as applicable. Explain what changed for consumers. Include migration steps for breaking changes and list contributor or issue credits when verified. Link to a development log or report for detailed investigations and benchmark evidence.

Use the changelog entry as the source for the GitHub Release body. For bilingual notes, put English first and Chinese second, using matching categories and claims. Omit empty sections.

## Tag and publish

1. Create an annotated tag on the verified commit and push it. Use exactly `vX.Y.Z` for the tag and GitHub Release title.
2. Follow the [npm publish workflow](../.github/workflows/publish.yml) triggered by the tag. It verifies the version, runs checks, builds the library, and publishes using npm Trusted Publishing.
3. Verify that npm serves the exact version and that `latest` points to it for a normal stable release. Confirm the GitHub Release points to the same tag.
4. If the workflow fails before publication, diagnose the failed step and retry the existing tag when the commit is still valid. If publication succeeded but the registry is still processing it, recheck the registry before retrying. Once npm has published a version, ship code corrections under a new version.
