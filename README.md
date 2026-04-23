# Phone / iMessage Building

Repo-first BuildingHub package for Phone / iMessage.

Coordinate SMS, calls, or iMessage-style conversations through a local bridge.

This package mirrors the reviewed BuildingHub manifest for `phone-imessage`. Installing the building contributes setup guidance, Agent Town placement metadata, and agent-facing capability notes only. It does not grant credentials, run service actions, or install executable code from this repository.

## What It Connects

- Requires a phone, SMS, or Apple Messages bridge configured on the machine/provider that will send messages. Vibe Research does not inject phone or iMessage access into agents.
- Tool surface: `SMS`
- Tool surface: `MCP`
- Endpoint: none declared
- Capability: `SMS`
- Capability: `MCP`

## Setup Expectations

1. Choose a relay: Set up the SMS, call, or Messages bridge outside Vibe Research.
2. Restrict contacts: Use explicit allowlists and confirmation flows for outbound communication.
3. Install the building: Add this building once the bridge is ready.

## Safety Notes

- Keep secrets, tokens, private keys, account IDs, local-only data, transcripts, screenshots, and private user content out of this package repository and the BuildingHub catalog.
- Treat this repository as declarative metadata. Executable helpers belong in separately reviewed integrations.
- No secret setup variables are declared in this manifest.

## Source Files

- `buildinghub/building.json` is the source manifest submitted to BuildingHub.
- `assets/thumbnail.svg` is the catalog thumbnail.
- `docs/review-notes.md` records the review checklist for this version.


