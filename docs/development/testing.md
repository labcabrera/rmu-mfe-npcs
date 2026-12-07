# Testing

This document describes how rmu-mfe-npcs is verified and how to run its checks. It is intended for developers working on the project.

## Strategy

The project has no automated tests of its own. Most of its logic is thin: the pages compose components and call functions of rmu-react-shared-lib, and that library has the unit tests of the API clients, the rules and the components. What is verified here is static: the linter and the type checker, and that the production bundle builds.

Behaviour is checked by hand in the browser, through the gateway of rmu-platform, with the dev server taking the place of the container.

## Test types

| Type | Scope | Location | Tooling |
| --- | --- | --- | --- |
| Static analysis | Lint rules, including that every visible text is translated | `src/` | ESLint |
| Type check | The whole source, against the types of the shared library | `src/` | TypeScript |
| Unit | Not applicable. The shared library holds them. | `src/` of rmu-react-shared-lib | Vitest |

## Running the tests

| Command | What it runs |
| --- | --- |
| `pnpm run lint` | ESLint over `src`. It must report no errors. |
| `pnpm exec tsc --noEmit` | The type check. `package.json` has no script for it. |
| `pnpm run build` | The production bundle. `make build` runs the same after checking that the shared library is linked. |

The Makefile has no target that runs the checks together. The CI workflow runs the three of them. It also runs `pnpm run test` when that script exists, so tests added later are picked up without changing the workflow.

## Test data

Not applicable. There are no automated tests and no `testdata/` directory. Manual checks use the data of the local stack of rmu-platform.

## Quality criteria

The build fails on any lint error, on a type error and when the bundle does not build. Lint warnings do not fail it. No coverage threshold applies.
