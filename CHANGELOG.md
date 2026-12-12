# Changelog

## [0.2.1](https://github.com/Ruivalim/shell-exec/compare/v0.2.0...v0.2.1) (2026-12-12)


### Bug Fixes

* **deps:** update dependency @backstage/plugin-scaffolder-node to v1 ([#10](https://github.com/Ruivalim/shell-exec/issues/10)) ([2196b85](https://github.com/Ruivalim/shell-exec/commit/2196b85b138baaccf6622d7a68c61446be3b4c4f))

## 0.2.0

### Breaking

- `args` are no longer passed through the shell. With `args`, the command runs directly and each argument reaches it exactly as written. Before, arguments were joined with spaces and handed to `/bin/sh`, which split arguments containing spaces and let template parameters run as shell code. Without `args`, `command` still runs through the shell, so move any shell syntax there.

### Fixed

- A command killed by a signal (for example by the OOM killer) now fails the step. Before, it counted as a success with exit code 0.
- A relative `cwd` is resolved against the template workspace instead of the backend's working directory.

### Added

- The package default-exports a backend module, so installing is `backend.add(import('@ruivalim/shell-exec'))`.
- Tests.

### Changed

- Built against `@backstage/plugin-scaffolder-node` 0.13, now a regular dependency instead of a peer.
- Requires Node.js 22 or 24.
