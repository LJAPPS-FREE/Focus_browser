# FOCUS Foundation — December 2026

## Status
This branch is the December foundation workstream. It is based on `focus/initial-setup`; that branch already contained some FOCUS naming changes before this work began.

## Architecture audit
The repository is a Yarn workspaces/Turborepo monorepo.
- `app/`: Electron desktop application.
- `app/src/main/`: Electron main process, window lifecycle, IPC, application setup and backend process management.
- `app/src/preload/`: isolated preload scripts that expose APIs to renderer processes.
- `app/src/renderer/`: Svelte renderer applications, including Core, Settings, PDF, Overlay and Resource.
- `packages/`: shared TypeScript/Svelte packages and Rust-backed services.
- `patches/`: package patches; review each patch against its own license terms.

The project uses Electron, Svelte 5, TypeScript, electron-vite, Yarn 1 workspaces and Turborepo. The backend includes Rust components.

## Existing FOCUS setup found
Before this branch was created, `focus/initial-setup` already included productName FOCUS in `app/package.json`, an Electron Builder app ID of `com.ljapps.focus`, and a Core renderer HTML title of FOCUS.

This branch aligns the main-process fallback app name and Windows AppUserModelId with FOCUS.

## Windows build
The repository already defines `build:desktop:win:x64`, which invokes the existing electron-builder configuration. The build pipeline depends on workspace dependencies and Rust/backend artifacts. The presence of a script is not proof that a distributable installer builds successfully.

Recommended validation in a Windows CI environment:
1. Install Node.js 22.18+ and Yarn 1.22.22.
2. Install workspace dependencies with `yarn install`.
3. Build required packages and resolve platform-specific backend requirements.
4. Run `yarn build:desktop:win:x64`.
5. Install the artifact on a clean Windows 11 machine and smoke-test startup, navigation, profile persistence, links and uninstall behaviour.

No build or runtime test is claimed by this remote repository pass.

## Branding and upstream rights
FOCUS is the working product name. Do not reuse Deta logos or present FOCUS as an official Deta product. Keep upstream attribution, license files, third-party notices and per-file license headers intact.

The upstream README describes Apache-2.0 as the default license, with an MPL-2.0 exception for the `@ghostery/adblocker-electron` patch and possible file-specific headers. Review the actual license for each file and dependency before redistribution. The Apache license does not grant rights to Deta trademarks.

## Known technical considerations
- Internal protocol schemes such as `surf:` and `surflet:` are part of the inherited architecture. Do not rename them casually; first audit protocol registration, links, stored data and IPC.
- Internal package scopes such as `@deta/*` are dependency identifiers, not necessarily visible product branding. Renaming them would be a large refactor.
- The root workspace package name and build scripts are inherited; keep them stable until a dedicated build-system audit is complete.
- The existing Windows builder target is NSIS. Portable packaging has not yet been configured or verified.

## Next steps
1. Map visible user-facing strings and branding assets in the renderer.
2. Review app icons and Windows installer resources.
3. Validate a Windows build in CI.
4. Begin the Liquid Glass UI redesign after the build baseline is verified.