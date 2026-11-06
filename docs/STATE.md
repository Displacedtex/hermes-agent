# State

Last updated: 2026-11-06 by Codex after local runtime repair.

## Installed runtime

- Hermes Agent v0.22.7 (2026.9.24), stable, local commit `b200f5bc60e3`.
- Install: `/Users/ryangherardi/.hermes/hermes-agent` (git install, detached at the pinned release).
- Python 3.14.9; config schema v52.
- Default, `marketscout`, and `realestate` gateways are launchd-supervised and running.
- Default gateway serves Telegram plus the local webhook listener; the two specialty profiles serve Telegram.
- `hermes doctor` passes core runtime, config, API-connectivity, database, tool, and memory-provider checks.

## 2026-11-06 repair

- Root cause: an interrupted `hermes update` had pulled code but not completed dependency/UI preparation or restarted gateways, leaving a mixed-module warning and paused specialty gateways.
- Built-in update recovery completed Python/Node preparation, rebuilt TUI/web/desktop assets, refreshed the model catalog and skills, and restarted the three live gateways.
- Fourteen profile configs stored `telegram.channel_prompts` as an ignored quoted JSON string. They now store a YAML mapping with a string prompt, preserving each profile's intended skill routing.
- Rollback copies: `~/.hermes/config-repair-backups/2026-11-06-channel-prompts/`.

## Verification

- All fourteen repaired values load as non-empty `dict[str, str]` mappings.
- MarketScout and real-estate logs confirm Telegram `getUpdates` progression and a running gateway after restart.
- One-shot inference returned `HERMES_SMOKE_OK` through default, MarketScout, and real-estate profiles.
- No equity-trader code, owner process, credentials, schedules, or security settings were changed.

## Known non-blocking warnings

- Optional providers/tools are unconfigured; Nous Portal has an invalid refresh token but configured primary providers work.
- Upstream npm lockfiles currently report high/moderate advisories; Hermes doctor says to wait for upstream lockfile updates.
- Standalone specialty gateway topology remains intentional and was not migrated to multiplex mode.
