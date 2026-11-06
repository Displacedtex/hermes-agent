# Handoff

From: Codex, 2026-11-06.

## What I touched

- Completed the interrupted Hermes update using the installer's built-in recovery path.
- Repaired `telegram.channel_prompts` in fourteen profile configs with Hermes's atomic config writer.
- Restarted only the live `marketscout` and `realestate` profile gateways after the config repair; the default gateway had already been restarted by update recovery.
- Saved pre-repair profile configs under `~/.hermes/config-repair-backups/2026-11-06-channel-prompts/`.
- Updated the official stable channel from v0.22.7 (`b200f5bc60e3`) to v0.23.0 (`2bd378ed1b8d`) with a full 856.2 MB pre-update backup.
- Accepted Hermes's supported multiplex migration: one default launchd gateway now serves all fifteen homes; the two obsolete specialty services were uninstalled.
- Updated official catalog plugins across applicable homes and enabled the already-installed session-reset plugin.

## Verified

- `hermes status`, `hermes doctor`, config checks, launchd state and recent gateway logs are healthy for the core runtime.
- Default, MarketScout and real-estate one-shot model calls each returned the exact smoke response.
- MarketScout and real-estate Telegram polling progressed after their final restart.
- `hermes update --check` and all profile plugin checks report current; the four updated plugins pass Plugin Doctor.
- All fifteen homes resolve to one gateway PID, and default, MarketScout and real-estate returned `HERMES_023_OK` after migration.
- A caller audit found no exact `localhost:8644` references in local projects, launchd, Hermes scripts or cron; MarketScout/real-estate webhooks are disabled, and no profile has a subscription file. The default listener still owns its six unprefixed routes.

## Unverified / intentionally unchanged

- No Telegram message was injected as a user, so inbound user-to-bot delivery was not fabricated for testing.
- Optional missing providers/tools, the invalid unused Nous Portal refresh token and moderate upstream npm advisories were not changed.
- The 1.2 GB Hermes uv cache remains untouched because cleanup is not required for runtime correctness and deletion was not authorized.
- No webhook client was changed because no stale local client or retired profile-port dependency was found.

## Exact next step

No repair action is required. If Ryan reports a remaining bot-specific symptom, capture the profile name, timestamp and message type, then correlate it with that profile's `gateway.log` before changing configuration.
