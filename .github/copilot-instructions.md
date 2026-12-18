## Publishing patched release branches

When the user requests a patched release of this fork and gives a target branch and exact npm version:

- Apply the patch to the requested release branch and set `package.json` to the requested version.
- Run the repository tests and resolve failures before releasing.
- Once the user-requested patch is complete and tests pass, create and push the annotated tag `npm-v<version>` on the final release commit. The tag starts the npm publish workflow for `@runderworld/picomatch`.
- Do not create or push the release tag if tests fail, the requested version is missing or inconsistent, or the user did not ask for a release.
- Report the exact branch, version, commit, and whether the tag push succeeded. The workflow must complete successfully before claiming publication.
