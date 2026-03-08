# VS2026 Node-Gyp Override

- Branch: `fix/vs2026-node-gyp-override`
- Scope: root workspace dependency override for Electron rebuild on Windows with VS2026

## Problem

Running `pnpm install` failed during `electron-builder install-app-deps` because `node-gyp@11.5.0` could not detect Visual Studio 2026.

## Root Cause

`@electron/rebuild` resolved a transitive `node-gyp` version (`v11.5.0`) that does not support VS2026 detection.

Reference: [node-gyp issue #3282 comment](https://github.com/nodejs/node-gyp/issues/3282#issuecomment-3876068117)

## Patch

Add a `pnpm` override at workspace root:

```json
{
  "pnpm": {
    "overrides": {
      "@electron/rebuild>node-gyp": "^12.1.0"
    }
  }
}
```

## Why this approach

Installing `node-gyp` in `devDependencies` does not replace nested transitive versions used by `@electron/rebuild`. A `pnpm.overrides` rule forces the correct version on the actual rebuild path.

## Affected Files

- `package.json`
- `pnpm-lock.yaml`

## Expected Result

`pnpm install` should proceed without the Visual Studio detection failure on VS2026 environments.
