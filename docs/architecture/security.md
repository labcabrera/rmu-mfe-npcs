# Security

This document describes how rmu-mfe-npcs authenticates users, limits what they can do and treats sensitive data. It is intended for developers and security reviewers.

## Overview

The project is a browser application served as static files. It exposes no API and stores nothing on a server. Every protected operation is decided by the API that receives it: what this project hides or disables in the screen is a convenience for the user, not a control.

## Inbound authentication

The container serves public static files and authenticates nobody: the bundle holds no secret and no data.

The user is signed in by the shell, with OpenID Connect against Keycloak, using the Authorization Code flow with PKCE and a public client. The shell asks to sign in before it opens the `/npcs` route. The remote does not sign in on its own. It reads the session of the shell through the shared OIDC context.

## Authorization

The APIs decide. The screen follows them in these ways:

| Check | Source | Effect |
| --- | --- | --- |
| Access to an NPC | The `access` field the API answers for the signed-in user. When the API does not send it: an administrator, or the owner of an NPC that is not of the public catalog | Shows or hides the edit, delete and change image actions. Anyone may copy a creature as an NPC of their own. |
| Realm of a new NPC | The `access` field of each realm, or its owner | When an NPC is created or copied, only the realms the user may write in are offered. |
| Administrator | The `groups` claim of the token, group `rmu-admin` | Allows an NPC with no realm, which is global, shows the option that makes an NPC part of the public catalog, and offers every campaign and tactical game the API returns instead of only those the user owns. |

An operation the user is not allowed to do is rejected by the API with a `403`, which the page shows.

## Outbound credentials

Requests to the RMU APIs carry the access token of the user as a bearer token. When an API answers `401`, the session is renewed silently once and the request is retried. The token is kept by the OIDC client of the shell. This project does not store it.

## Secrets management

Not applicable. The project has no secrets: its runtime configuration is public and is sent to the browser.

## Sensitive data

The application handles no personal data: it shows creatures, NPCs, and the names of the campaigns, factions and tactical games the user can reach.

| Data | Where it is kept | Notes |
| --- | --- | --- |
| Whether the filter panel of the NPC list is shown | Local storage, key `rmu.filters.npcs.list` | A preference of the browser, written by the list template of the shared library. |
| Filters of the list and situation of an encounter | The address of the page | They survive a reload and can be shared as a link. |
| API responses | Memory | Lost when the page is closed. |

## API security profile

Frontend-to-backend: a browser application that calls the APIs with the token of the signed-in user, obtained with Authorization Code and PKCE. No exceptions are recorded.
