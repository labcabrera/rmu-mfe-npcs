# rmu-mfe-npcs

[![License](https://img.shields.io/badge/license-GPL3.0-green.svg)](https://www.gnu.org/licenses/gpl-3.0.html)
[![Rolemaster](https://img.shields.io/badge/rolemaster-rmu-green.svg)](http://ironcrown.co.uk/unified-rolemaster/)
[![React 19](https://img.shields.io/badge/react-19-green.svg)](https://www.npmjs.com/package/react)
[![Material UI 9.5.0](https://img.shields.io/badge/@mui-9.5.0-green.svg)](https://www.npmjs.com/package/@mui/material/v/9.5.0)

Micro frontend of RMU Engine for creatures, non-player characters and encounters.

> [!WARNING]
> **This application is an independent project developed by fans of Rolemaster Unified. It is not affiliated with, endorsed by, or licensed by Iron Crown Enterprises (ICE), the owners of the Rolemaster intellectual property.**
> **All Rolemaster trademarks, game systems, and materials are the property of Iron Crown Enterprises. This software is provided for personal, non-commercial use only. If you enjoy Rolemaster, please support the official publications and content from ICE.**

## Overview

rmu-mfe-npcs is where the creatures of a game are found and prepared: the list of the creature catalog and of the NPCs of the user, the view of each one with its combat statistics, the form to create and edit an NPC, and a wizard that rolls an encounter step by step. A creature can be copied as an NPC of the user, its treasure can be rolled for a faction of a campaign, and the creatures of an encounter can be added to a tactical game.

It is a Webpack Module Federation remote with no page of its own. [rmu-mfe-shell](https://github.com/labcabrera/rmu-mfe-shell) signs the user in, loads it at runtime and mounts it under `/npcs`. Its data comes from the RMU APIs, mainly [rmu-api-npcs](https://github.com/labcabrera/rmu-api-npcs).

![System context](docs/diagrams/c4-context.svg)

Source of the diagram: [docs/diagrams/c4-context.puml](docs/diagrams/c4-context.puml). The project is part of [RMU Engine](https://github.com/labcabrera/rmu-platform).

## Getting started

Prerequisites:

- Node.js 24 (`nvm use`) and pnpm 10 through corepack (`corepack enable`).
- A checkout of [rmu-react-shared-lib](https://github.com/labcabrera/rmu-react-shared-lib) next to this one. The library is not published to a registry: `package.json` takes it from `../rmu-react-shared-lib`.
- Docker, to run the rest of RMU Engine from [rmu-platform](https://github.com/labcabrera/rmu-platform).

```bash
make link-shared-lib   # builds the library and installs the dependencies
make build             # production bundle in dist/
```

After a change in the library, build it again (`pnpm run build` in its checkout): this project picks it up through the link.

## Local development

`make help` lists every target. The Makefile only wraps pnpm, Docker and git.

The remote is always seen inside the shell, through the gateway of rmu-platform at http://localhost. Start the stack there (`make up`), then choose how this remote is served:

| How | Commands |
| --- | --- |
| Dev server with hot reload | `cp .env.example .env`, `make start` here and `make mfe-dev s=npcs` in rmu-platform, which stops the container so the gateway sends `/mfe/npcs/` to port 8084. `make mfe-container s=npcs` goes back to the container. |
| Container built from this checkout | `make docker-build`, which tags the image `labcabrera/rmu-mfe-npcs:local`. The stack of rmu-platform uses it when `RMU_MFE_NPCS_VERSION=local` is set in its `.env`. |

The dev server on port 8084 serves the bundle and `/env-config.js`, and no HTML page: the application is opened at http://localhost/npcs. The `.vscode` folder has a launch configuration that starts the dev server and opens that address in Chrome with the debugger attached.

Visible text goes through `t()`: the linter rejects literal strings. The translations are in [rmu-mfe-assets](https://github.com/labcabrera/rmu-mfe-assets), in `locales/npcs_{en,es}.json`.

## Configuration

No address is compiled into the bundle: the application reads its settings at runtime from `env-config.js`. Inside the shell, the configuration of the shell applies. The variables are described in [docs/architecture/configuration.md](docs/architecture/configuration.md), and `.env.example` has the local values.

## Testing

The project has no automated tests of its own: the logic it uses is tested in rmu-react-shared-lib. Its checks are static.

```bash
pnpm run lint            # ESLint over src
pnpm exec tsc --noEmit   # type check
make build               # the bundle builds
```

See [docs/development/testing.md](docs/development/testing.md).

## Documentation

Architecture, configuration, security, testing and deployment: [docs/](docs/index.md). Releases and images are described in [docs/deployment/deployment.md](docs/deployment/deployment.md).
