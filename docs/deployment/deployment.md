# Deployment

This document describes how rmu-mfe-npcs is built, released and deployed. It is intended for developers and for whoever operates the project.

## Deployable unit

A container image, `labcabrera/rmu-mfe-npcs`, published to Docker Hub. `make docker-build` builds it for the platform of the machine that runs it. It is nginx serving the production bundle: `npcs-app.js`, its chunks and `env-config.js`. It listens on port 80 and publishes no port of its own: the gateway of rmu-platform serves it under `/mfe/npcs/`. The image has no HTML page: a path that does not exist answers `404`.

The shared library is compiled into the bundle. The image build takes it from a sibling checkout, passed as the named build context `shared-lib`, so the version of the library an image carries is the one of that checkout when it was built.

## Pipeline

| Stage | Trigger | Purpose |
| --- | --- | --- |
| Check | Push to `develop` or `master`, and pull requests | Builds the shared library from its `develop` branch, installs, lints, type-checks and builds the bundle. |
| Release | `make create-release`, run by hand from a clean `develop` | Merges into `master`, computes the version from the commits, tags it, updates `CHANGELOG.md`, moves `develop` to the next `-SNAPSHOT` and pushes `develop`. |
| Publish | `make docker-push IMAGE_TAG=<version>`, run by hand | Builds the image and pushes it to Docker Hub. |

## Environments

| Environment | Purpose | Promotion trigger |
| --- | --- | --- |
| Local | Development, with the stack of rmu-platform. | `make build-local p=rmu-mfe-npcs` in rmu-platform, or `make docker-build` here. Both tag the image `local`. |
| Production | The public deployment, with the Compose files of rmu-platform. | The version of the image is set by hand in the environment file of rmu-platform, as `RMU_MFE_NPCS_VERSION`. |

## Configuration per environment

The image is the same in every environment. Inside the shell the runtime configuration of the shell applies, so this container needs no setting of its own to work. See [Configuration](../architecture/configuration.md).

## Release and rollback

Versions follow Semantic Versioning and are computed by semantic-release from Conventional Commits: a breaking change is a major version, a `feat` a minor one and anything else a patch. `RELEASE_BUMP=patch|minor|major` forces the step. Tags have no `v` prefix. A release is deployed by setting its version in rmu-platform and starting the container again.

The entry file `npcs-app.js` is always revalidated by the browser, and the chunks carry the hash of their content in their name and are cached for good, so a new version is picked up on the next load of the page. To roll back, set the previous version in rmu-platform and start the container again.

The remote must stay compatible with the shell that loads it: the libraries they share as singletons and the route it is mounted under. A change in either is released together with the shell.
