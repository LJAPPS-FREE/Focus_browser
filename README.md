# FOCUS Browser

FOCUS is an independent browser project built on top of the open-source Deta Surf codebase. The goal is to evolve the existing desktop application into a focused browsing and productivity workspace.

> **Project status:** early development. FOCUS is not yet a stable release and is not affiliated with or endorsed by Deta.

## Product direction
- Desktop browser experience for Windows first.
- Clean interface with vertical tabs, a sidebar and split view.
- Productivity tools such as notes, tasks and a focus timer.
- Optional AI assistance for working with web content.
- Local-first principles where practical, with clear user control over data.

## Technical foundation
- Electron for the desktop application.
- Svelte and TypeScript for the user interface.
- Rust components for selected backend functionality.
- Yarn workspaces and Turborepo for the monorepo and build tasks.
- electron-vite for application builds.

The main desktop application lives in `app/`; shared libraries and services live in `packages/`.

## Development
Requirements: Node.js 22.18.0 or later and Yarn 1.22.22.

```sh
yarn install
yarn dev
```

Build the application with `yarn build`. The existing Windows x64 installer script is `yarn build:desktop:win:x64`.

These commands are inherited from the upstream project and have not yet been validated for every FOCUS-specific environment. A Windows build should be tested in CI before being described as a supported release.

## Branding
The working product name is **FOCUS**. Deta names, logos and other upstream marks are not FOCUS branding and must not be presented as such.

## Upstream project and licensing
FOCUS is based on [Deta Surf](https://github.com/deta/surf). The upstream source describes Apache License 2.0 as its default license, with an MPL-2.0 exception for the `@ghostery/adblocker-electron` patch and possible file-specific license headers.

Retain required copyright, license and attribution notices, and review the license of each relevant component before redistribution. The Apache License does **not** grant rights to use Deta's name or logos as product branding. See [LICENSE](LICENSE) and individual file headers.

FOCUS branding and original contributions are separate from upstream materials. This project does not claim ownership of the upstream Deta Surf code.

## Roadmap
The initial roadmap prioritizes understanding and documenting the inherited codebase, establishing FOCUS branding, and validating a Windows development/build workflow before major interface changes.