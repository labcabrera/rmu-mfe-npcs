# Integrations

This document describes the external APIs rmu-mfe-npcs consumes. It is intended for developers of the project and of the APIs it calls.

## Overview

The remote calls the RMU APIs from the browser, with synchronous REST requests through the gateway. Every request carries the access token of the signed-in user and the `X-RMU-Client` header, which identifies the browser tab. A `401` triggers one silent renewal of the session and one retry. An error response is turned into an error with the `code` and the message of the API, which the pages show translated.

The calls are functions of rmu-react-shared-lib (`src/api/` in that project), one file per resource. This project holds no API client of its own.

## Consumed APIs

| API | Purpose | Owner | Contract |
| --- | --- | --- | --- |
| rmu-api-npcs | Reads, creates, changes and deletes creatures and NPCs. Reads the encounter tables and settings and resolves an encounter from the dice rolled in the browser. | RMU Engine | `docs/apis/provided/rmu-api-npcs-v1.yaml` of rmu-api-npcs. |
| rmu-api-core | Reads the realms, to filter the list and to choose where an NPC is created. Reads skills, skill categories and enumerations, to add skills to an NPC and name their specializations. | RMU Engine | `docs/apis/provided/rmu-api-core-v1.yaml` of rmu-api-core. |
| rmu-api-attack-tables | Reads the names of the attack and fumble tables offered in the attacks of an NPC. | RMU Engine | `docs/apis/provided/rmu-api-attack-tables-v1.yaml` of rmu-api-attack-tables. |
| rmu-api-spells | Reads the spell lists, when the skill added to an NPC specializes in one. | RMU Engine | `docs/apis/provided/rmu-api-spells-v1.yaml` of rmu-api-spells. |
| rmu-api-strategic | Reads the campaigns and factions of the user, works out the treasure of a creature from the dice rolled in the browser and awards it to a faction. | RMU Engine | `docs/apis/provided/rmu-api-strategic-v1.yaml` of rmu-api-strategic. |
| rmu-api-tactical | Reads the tactical games that have not started and adds the creatures of an encounter to one. | RMU Engine | `docs/apis/provided/rmu-api-tactical-v1.yaml` of rmu-api-tactical. |
| rmu-api-media | Lists and uploads the images chosen for an NPC. | RMU Engine | `docs/apis/provided/rmu-api-media-v1.yaml` of rmu-api-media. |

None of these contracts is copied to `docs/apis/consumed/`. The types of the requests and responses are written by hand in rmu-react-shared-lib, not generated from the contracts.
