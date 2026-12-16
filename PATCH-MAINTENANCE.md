# Maintaining the fork and generating consumer patches

This fork of [sveltekit-openapi-remote](https://github.com/Tam2/sveltekit-openapi-remote) maintains the enhancements originally submitted in [PR #10](https://github.com/Tam2/sveltekit-openapi-remote/pull/10). Applications consume the official npm package with a pnpm patch, rather than depending directly on this fork.

## 1. Purpose of the fork

The original enhancements are:

- Cross-platform CLI execution using `cross-spawn`.
- Package manager detection when generating types using `--spec`.
- Lazy and asynchronous OpenAPI client factories, with optional client caching.

The fork is the source of truth for these changes. Consumer patches are generated artefacts tied to an exact upstream npm version. Keep the upstream version number unchanged when building a patch.

## 2. Generate a patch for a consuming application

The examples use upstream version `0.1.11` and pnpm 11. Substitute the actual version and branch as appropriate. Commands use a POSIX shell (Git Bash or WSL on Windows).

### Build the fork

From the fork checkout:

```sh
git switch usability-enhancements-v0.1.11
pnpm install --frozen-lockfile
pnpm build
```

Run the repository's test scripts, if available. Confirm the branch is based on the matching upstream release and that `dist/` contains the compiled changes. If the lockfile is out of sync, run `pnpm install`, review and commit the lockfile changes before building again.

### Prepare the consuming application

From the consuming workspace root, ensure the dependency is installed at the exact version being patched. If upgrading from an older patched version, remove its old `patchedDependencies` entry before updating (and remove the obsolete patch file once no longer needed). Update the relevant workspace package's dependency declaration, for example:

```sh
pnpm add -D -E sveltekit-openapi-remote@0.1.11
```

Use `--filter <workspace-package>` where appropriate, and omit `-D` if the package is a production dependency. Preserve the existing dependency classification; the runtime helpers may be needed in production.

Add the extra runtime dependency to the root `pnpm-workspace.yaml`:

```yaml
packageExtensions:
  sveltekit-openapi-remote@0.1.11:
    dependencies:
      cross-spawn: "^7.0.6"
```

Merge this into any existing `packageExtensions` section. Run `pnpm install` to update the dependency graph. Do not rely on patching the installed package's `package.json` to add dependencies: pnpm resolves dependencies separately. The fork's `@types/cross-spawn` development dependency is not required by consumers of the compiled package.

### Extract the official package

```sh
pnpm patch sveltekit-openapi-remote@0.1.11
```

pnpm prints an editable directory. Copy the changed compiled files from the fork into that directory, preserving their relative paths. For the original PR #10 changes, the files are:

```text
dist/cli.js
dist/cli.js.map
dist/cli.d.ts.map
dist/runtime/index.js
dist/runtime/index.js.map
dist/runtime/index.d.ts
dist/runtime/index.d.ts.map
```

For example, with absolute paths:

```sh
FORK=/path/to/sveltekit-openapi-remote
PATCH_DIR=/path/printed/by/pnpm
for file in dist/cli.js dist/cli.js.map dist/cli.d.ts.map \
  dist/runtime/index.js dist/runtime/index.js.map \
  dist/runtime/index.d.ts dist/runtime/index.d.ts.map; do
  cp "$FORK/$file" "$PATCH_DIR/$file"
done
```

Review the list for future enhancements. Include any new or deleted runtime files and changed declarations as necessary. Avoid copying the entire fork or unrelated build output; do not overwrite package metadata wholesale.

### Commit the patch

```sh
pnpm patch-commit "$PATCH_DIR"
pnpm install
```

pnpm generates a patch file and registers it in the workspace configuration, typically:

```yaml
patchedDependencies:
  sveltekit-openapi-remote@0.1.11: patches/sveltekit-openapi-remote@0.1.11.patch
```

Review the generated diff. It should contain only intended changes and associated generated metadata. Commit the patch file, `pnpm-workspace.yaml`, `pnpm-lock.yaml`, and any changed consumer `package.json` files.

### Verify the consumer

```sh
pnpm install --frozen-lockfile
```

Run the application's existing generation command, type checks, build and tests. Specifically exercise `--spec` under pnpm, and test remote handlers with an asynchronous client factory and caching disabled. Verify that different authenticated requests do not share credentials. Ideally test a clean checkout in CI, including Windows if supported.

For Docker builds, copy the patch directory, workspace configuration, lockfile and relevant package manifests before running the dependency installation step. No special postinstall script is required.

## 3. Maintain the fork as upstream releases arrive

Keep the fork's `main` branch aligned with upstream and keep custom changes on release-specific branches. Do not merge custom changes into the fork's `main` if it is intended to mirror upstream.

### Configure remotes (once)

```sh
git remote -v
git remote add upstream https://github.com/Tam2/sveltekit-openapi-remote.git
```

Skip `remote add` if upstream already exists. `origin` should point to your fork.

### Review a new release

```sh
git fetch upstream --tags
git log --oneline v0.1.11..v0.1.12
git diff v0.1.11..v0.1.12 -- src/cli.ts src/runtime/index.ts package.json
```

`0.1.12` is an illustrative future release, not a claim that it exists. Review release notes, generator changes, runtime changes and dependency updates. Check whether upstream has implemented any of the fork's enhancements; drop redundant changes rather than blindly carrying them forward.

Optionally synchronise the clean main branch (assuming upstream uses `main`):

```sh
git switch main
git merge --ff-only upstream/main
git push origin main
```

If fast-forward fails, inspect the divergence rather than force-pushing.

### Port the custom commits

Create a branch from the new release tag and review the custom commits from the previous maintained branch:

```sh
git log --reverse --oneline v0.1.11..usability-enhancements-v0.1.11
git switch -c usability-enhancements-v0.1.12 v0.1.12
```

Cherry-pick the relevant commits in chronological order using their hashes from the previous command. Include subsequent fixes as well as the original enhancements. Resolve conflicts in source files, then regenerate the lockfile if necessary. Use `git cherry-pick --continue` after resolving conflicts, or `git cherry-pick --abort` to abandon the operation.

Build, run tests and review the resulting diff against the new upstream tag:

```sh
pnpm install
pnpm build
git diff v0.1.12...HEAD
```

Commit any intended lockfile or source corrections, then push:

```sh
git push -u origin usability-enhancements-v0.1.12
```

Regenerate the consumer patch using section 2. Do not simply rename an old patch: compiled output and source maps can change between releases. Retain older release branches for reproducibility.

## 4. Recover the original PR if necessary

The original fork was deleted, but GitHub may still expose the PR head through the upstream repository:

```sh
git fetch upstream pull/10/head:recovered-pr-10
git log -3 --oneline recovered-pr-10
git push origin recovered-pr-10
```

The original commits identified in the earlier review were `63e9932` (cross-spawn), `233134a` (package manager detection), and `f50e004` (client factory). Verify these locally before using them. To recreate the first maintained branch:

```sh
git switch -c usability-enhancements-v0.1.11 v0.1.11
git cherry-pick 63e9932 233134a f50e004
```

If the PR ref is unavailable, try downloading the [PR patch](https://github.com/Tam2/sveltekit-openapi-remote/pull/10.patch) and applying it with `git am --3way` on a clean branch based on the appropriate upstream tag.

## 5. Known issues and maintenance considerations

These are review findings from the original patch, not confirmation that fixes have been applied in this fork:

- **npm execution:** replace the original `npm dlx` branch with `npx` or a correctly formed `npm exec` invocation. Consider an explicit fallback for unknown package managers.
- **Reproducible generation:** consider using a locally installed, pinned `openapi-typescript` rather than downloading an unpinned version through `dlx`.
- **Request isolation:** `cacheClient` defaults to `true`. For module-scoped handlers with request-specific credentials, pass a factory and `false`, so the client is resolved for each invocation. Passing an existing promise or instance does not create a fresh client even with caching disabled.
- **Failed initialisation:** a rejected asynchronous client promise remains cached when caching is enabled. Consider clearing it on failure to permit retry.
- **Dependencies:** keep the fork's runtime dependencies and the consumer's `packageExtensions` in sync. Remove the extension if upstream declares the dependency itself.

Keep any fixes in separate commits to make future cherry-picks and upstream contributions easier.

## References

- [Original PR #10](https://github.com/Tam2/sveltekit-openapi-remote/pull/10)
- [Upstream releases](https://github.com/Tam2/sveltekit-openapi-remote/releases)
- [pnpm patch](https://pnpm.io/cli/patch)
- [pnpm patch-commit](https://pnpm.io/cli/patch-commit)
- [pnpm settings](https://pnpm.io/settings)

This workflow is based on the original patch and prior source review. The commands have not been executed against the recreated fork; verify branch names, release tags, build scripts and generated files locally.
