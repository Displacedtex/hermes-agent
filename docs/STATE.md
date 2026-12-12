# State

Last updated: 2026-11-06 by Codex after local runtime repair.

## Installed runtime

- Hermes Agent v0.23.0 (2026.9.24), stable, local commit `2bd378ed1b8d`.
- Install: `/Users/ryangherardi/.hermes/hermes-agent` (git install, detached at the pinned release).
- Python 3.14.9; config schema v52.
- One launchd-supervised multiplexed gateway serves all fifteen homes: default plus fourteen named profiles.
- Default serves Telegram and the shared webhook listener; profile callbacks use `/p/<profile>/webhooks/<route>`.
- `hermes doctor` passes core runtime, config, API-connectivity, database, tool, and memory-provider checks.

## 2026-11-06 repair

- Root cause: an interrupted `hermes update` had pulled code but not completed dependency/UI preparation or restarted gateways, leaving a mixed-module warning and paused specialty gateways.
- Built-in update recovery completed Python/Node preparation, rebuilt TUI/web/desktop assets, refreshed the model catalog and skills, and restarted the three live gateways.
- Fourteen profile configs stored `telegram.channel_prompts` as an ignored quoted JSON string. They now store a YAML mapping with a string prompt, preserving each profile's intended skill routing.
- Rollback copies: `~/.hermes/config-repair-backups/2026-11-06-channel-prompts/`.
- Official stable update completed from v0.22.7 to v0.23.0 with full backup `~/.hermes/backups/pre-update-2026-11-06-152850.zip`.
- Hermes migrated the three standalone gateway services to one multiplexed default service and removed the obsolete MarketScout and real-estate plists.
- Official Holographic, Home Assistant, and Spotify catalog pins are current across applicable profile homes.
- `hermes-session-reset-policy` is enabled, and Doctor confirms `session_reset.mode: both` is applied.

## Verification

- All fourteen repaired values load as non-empty `dict[str, str]` mappings.
- `hermes update --check` reports stable v0.23.0 is current; every profile reports current plugin pins.
- Plugin Doctor passes the reset-policy, Holographic, Home Assistant, and Spotify plugins.
- All fifteen profile homes resolve to the same live gateway PID; one-shot inference returned `HERMES_023_OK` through default, MarketScout, and real-estate.
- Webhook migration audit found no local caller on a retired profile port and no profile-local subscription store. The six default routes remain on `127.0.0.1:8644`; a read-only GET probe returned 405 on the unchanged route, proving it is registered.
- No equity-trader code, owner process, credentials, schedules, or security settings were changed.

## Known non-blocking warnings

- Optional providers/tools are unconfigured; Nous Portal has an invalid refresh token but configured primary providers work.
- Root and web npm trees retain moderate upstream advisories; the TUI tree is clear.
- `~/.hermes/cache/uv/` is 1.2 GB outside Hermes pruners; no deletion was authorized or performed.
