# CSC Config Versions

This document tracks releases, plugin dependencies, and breaking changes.

Config files are stamped with **commit hashes** for exact traceability. Human-readable version names are applied via **Git tags**.

---

## Tag Schema

Release tags follow the format `s{season}.{revision}`:

| Component | Description | Example |
|-----------|-------------|---------|
| `s{season}` | CSC season number | `s12` = Season 12 |
| `.{REVISION}` | Incremental release within the season, starting at 0 | `.0`, `.1`, `.2` |

**Examples:**
- `s19.0` — First release of Season 19
- `s19.1` — Second release of Season 19 (bug fix, setting tweak, etc.)
- `s19.2` — Third release of Season 19
- `s20.0` — First release of Season 20

Reset revision to 0 at the start of each season.

### Reference Tags

- `live` (mutable): deployment pointer used by CSC-Core when pulling configs.
- `s{season}` (mutable by maintainer choice): season reference tag for historical grouping.

Only `s{season}.{revision}` tags are release tags. `live` and `s{season}` are operational/reference tags.

---

## Plugin Dependencies

All five templates (Match, Scrim, Combine, Preseason, FA-Colo) run the same plugin set, plus CS2FOW on Combine and FA-Colo.

Source of truth: [`manifest.yaml` in csconfederation/plugin-deploy](https://github.com/csconfederation/plugin-deploy/blob/main/manifest.yaml) — this table mirrors it and is updated at every release.

| Plugin | Version | Templates | Notes |
|--------|---------|-----------|-------|
| MatchZy | [0.9.3-csc.3](https://github.com/csconfederation/MatchZy/releases/tag/0.9.3-csc.3) | All | CSC fork (private) of upstream 0.9.3 |
| Metamod:Source | [2.0.0-git1494](https://github.com/alliedmodders/metamod-source/releases/tag/2.0.0.1494) | All | KHook-capable framework |
| CounterStrikeSharp | [1.0.381](https://github.com/roflmuffin/CounterStrikeSharp/releases/tag/v1.0.381) | All | Upstream release |
| CS2FOW | [1.2.0](https://github.com/csconfederation/cs2-fow/releases/tag/v1.2.0) | Combine, FA-Colo | CSC-owned anti-wallhack (private); map data `maps-1.42.0.2-11344699` |

---

## Changelog

<!--
Template for new entries:

### s{season}.{revision} — YYYY-MM-DD

**Plugins:**
- MatchZy x.x.x
- Metamod:Source x.x.x
- CounterStrikeSharp x.x.x

**Changes:**
- Description of change
- **Breaking:** Description of breaking change (if any)
-->

### s22.1 — 2026-12-30

**Plugins:**
- MatchZy 0.9.3-csc.3 (CSC fork) on all templates
- Metamod:Source 2.0.0-git1494 on all templates
- CounterStrikeSharp 1.0.381 on all templates
- CS2FOW 1.2.0 on Combine and FA-Colo

**Changes:**
- CS2FOW 1.2.0 on Combine and FA-Colo (Core-planning#834): keeps hiding enemies while players fight through a smoke.
- An HE now clears smoke within 200 units for 5 seconds (was 100 units, 2.5 seconds), matching the plugin.
- `cs2fow_bullet_clear_seconds 0`: new setting, off until it's measured in game.

### s22.0 — 2026-12-30

**Plugins:**
- MatchZy 0.9.3-csc.3 (CSC fork) on all templates
- Metamod:Source 2.0.0-git1494 on all templates
- CounterStrikeSharp 1.0.381 on all templates
- CS2FOW 1.1.1 on Combine and FA-Colo

**Changes:**
- **Breaking:** CSC Plugin is retired; MatchZy does its jobs (Core-planning#429). `CscPlugin.json` is gone from Scrim and Preseason, and so is `!changemap`: use `!map` or `.map`.
- `matchzy_allowed_maps` in Match, Scrim, Combine, Preseason and FA-Colo: the maps `.map` accepts, with the same short names as before.
- `admin_overrides.json` in Preseason lets any player use `.map`, as CSC Plugin did. On Scrim, players can no longer change the map: CSC-Core sets it from the booking.
- `matchzy_time_to_start 600` in Combine and FA-Colo: the match is cancelled if anyone is missing when the 10 minutes run out. That includes a player who joined and left; CSC Plugin only checked that everyone had joined once.

### s21.19 — 2026-12-19

**Plugins:**
- MatchZy 0.9.3-csc.1 (CSC fork) on all templates
- CSC Plugin 0.4.1 on all templates
- Metamod:Source 2.0.0-git1494 on all templates
- CounterStrikeSharp 1.0.381 on all templates
- CS2FOW 1.1.1 on Combine and FA-Colo

**Changes:**
- Add `configs/Combine/cfg/cs2fow.cfg`, identical to FA-Colo's (smoke occlusion on), for the CS2FOW rollout to Combine after the two-player acceptance test passed (Core-planning#756). Takes effect once plugin-deploy installs CS2FOW on `combine-template`; until then CS2 ignores the unknown commands.
- Plugin table and this entry synced to plugin-deploy's manifest (CSC Plugin 0.4.1, CS2FOW 1.1.1).

### s21.18 — 2026-12-11

**Plugins:**
- MatchZy 0.9.3-csc.1 (CSC fork) on all templates
- CSC Plugin 0.4.0 on all templates
- Metamod:Source 2.0.0-git1494 on all templates
- CounterStrikeSharp 1.0.381 on all templates
- CS2FOW 1.1.0 on FA-Colo only

**Changes:**
- Add `configs/FA-Colo/cfg/cs2fow.cfg` for the CS2FOW canary: `mp_playerid 1` and all values at the plugin's defaults, including smoke occlusion and HE clearing, so FA-Colo play validates the smoke threshold. It ends with the `cs2fow_config_loaded` transaction marker; settings roll back if it is not reached. No `sv_enable_donttransmit` (removed in CS2 1.42).
- Plugin table and this entry synced to plugin-deploy's manifest (MatchZy 0.9.3-csc.1, CS# 1.0.381, Metamod 1494).

### s21.17 — 2026-11-04

**Plugins:**
- MatchZy 0.9.2-csc.1 (CSC fork) on all templates
- CSC Plugin 0.4.0 on all templates
- Metamod:Source 2.0.0-git1483 on all templates
- CounterStrikeSharp 1.0.379 on all templates

**Changes:**
- `matchzy_max_tech_pause_time 600` in Match, Scrim, Combine, Preseason and FA-Colo: once a team's tech pauses on a map total 10 minutes, either team can `.unpause` alone (rules 6.1.6.2 and 6.1.6.3). A team with pauses left can still call one, which either team can end at once. Admin pauses don't count. Needs the CSC MatchZy build; upstream logs it as an unknown command.
- **Breaking:** `matchzy_tech_pause_time 0` (was 600): no per-pause limit; until a team's total runs out, both teams must `.unpause`.
- Ready clan tags are back: `matchzy_clan_tags_enabled true` in all six modes shows [Ready]/[Unready] in warmup in Match, Scrim, Preseason and 1v1 (Combine and FA-Colo use join ready mode, so no ready tags). Players' tags stay blank live because match configs set no team tags. Removed `sv_clantags_enabled 0`, so spectators keep their own tags and coaches show `[Team COACH]` again, as before s21.8.
- MatchZy 0.9.2-csc.1 also resets `.forceready` between series maps, leaves coaches out of ready-up, keeps spaces in team names, and sends `player_connect`/`player_say` events.

### s21.16 — 2026-11-04

**Plugins:**
- MatchZy 0.9.2 (upstream) on all templates
- CSC Plugin 0.4.0 on all templates
- Metamod:Source 2.0.0-git1483 on all templates
- CounterStrikeSharp 1.0.379 on all templates

**Changes:**
- Timeouts follow the new rule 6.1.6 in Match, Scrim, Combine, Preseason and FA-Colo (1v1 still has none).
- **Breaking:** tactical timeouts drop from 4 per map to 3 in regulation, plus 1 per overtime. Unused ones don't carry over (`mp_team_timeout_ot_add_once 1`, `mp_team_timeout_ot_add_each 1`, `mp_team_timeout_ot_max 1`, per Valve's cvar help on a dev clone).
- **Breaking:** each team gets 5 tech pauses per map (`matchzy_max_tech_pauses 5`); `.tech` is refused after that. Admin pauses (`.forcepause`) don't count.
- `matchzy_tech_pause_time 600`: after a single tech pause has run 10 minutes, either team can `.unpause` alone. MatchZy times each pause separately, so a team over 10 minutes in total across several pauses still needs admins to enforce 6.1.6.3.
- CounterStrikeSharp 1.0.379: schema for CS2 1.41.9.3 and entity/schema lookup fixes. Its `core.example.json` is unchanged, so the Scrim and Preseason `core.json` stays as is. Its Metamod pin is 1483, which is what we run.

### s21.15 — 2026-10-27

**Plugins:**
- MatchZy 0.9.2 (upstream) on all templates
- CSC Plugin 0.4.0 on all templates
- Metamod:Source 2.0.0-git1483 on all templates
- CounterStrikeSharp 1.0.378 on all templates

**Changes:**
- Set `sv_grenade_trajectory_time_spectator "0"` in `gamemode_competitive_server.cfg` for all six modes, so dead teammates no longer see grenade trails that reveal enemy positions. The cvar is server-wide, so in-server casters/observers lose trails too. Not yet tested on a live server.
- No plugin changes.

### s21.14 — 2026-10-26

**Plugins:**
- MatchZy 0.9.2 (upstream) on all templates
- CSC Plugin 0.4.0 on all templates
- Metamod:Source 2.0.0-git1483 on all templates
- CounterStrikeSharp 1.0.378 on all templates

**Changes:**
- No config file changes. Plugin versions follow plugin-deploy's manifest.
- CounterStrikeSharp 1.0.378 updates gamedata and schemas for CS2 1.41.9.2. Its `core.example.json` is unchanged, so the Scrim and Preseason `core.json` stays as is.
- Its Metamod pin is unchanged (1469), so Metamod 1483 stays.

### s21.13 — 2026-10-20

**Plugins:**
- MatchZy 0.9.2 (upstream) on all templates
- CSC Plugin 0.4.0 on all templates
- Metamod:Source 2.0.0-git1483 on all templates
- CounterStrikeSharp 1.0.377 on all templates

**Changes:**
- No config file changes. Plugin versions follow plugin-deploy's manifest.
- MatchZy 0.9.2 fixes round backups and restores (`.stop`, `matchzy_loadbackup`). The October 14 CS2 update rejects the absolute backup paths 0.9.1 used.
- MatchZy now runs `MatchZy/live_override.cfg` itself, right after `live.cfg`, and no longer ships it. The CSC copy still re-execs `gamemode_competitive_server.cfg` at the same point.
- Metamod 1483 is newer than the 1469 build CS# 1.0.377 pins; the plugin API is unchanged.
- CounterStrikeSharp 1.0.377 only updates gamedata. Its `core.example.json` is unchanged, so the Scrim and Preseason `core.json` stays as is.

### s21.12 — 2026-10-03

**Plugins:**
- MatchZy 0.9.1 (upstream) on all templates
- CSC Plugin 0.4.0 on all templates
- Metamod:Source 2.0.0-git1469 on all templates
- CounterStrikeSharp 1.0.376 on all templates

**Changes:**
- New colored `matchzy_match_start_message` in all six modes, printed when each map goes live: the mode, match ID with map number (`12345-0` is the first map; MatchZy's `{MAPNUMBER}` is 0-based), map, both team names, start time (server time), and the live reminders (no agent skins, `.tac`, `.tech`, `.stop`).
- Remove the reminder box and the version footer from `MatchZy/live_override.cfg` in all six modes. It only re-execs `gamemode_competitive_server.cfg`, which prints its own version footer. The SOCD reminder is dropped because CS2 enforces it.
- Tooling: `live_override.cfg` no longer needs a footer, and the linter rejects cfg lines over 510 characters. CS2 ignores longer lines with `Command too long... ignoring!` (tested on a template clone): a 544-character draft of this message was silently dropped.

### s21.11 — 2026-10-03

**Plugins:**
- MatchZy 0.9.1 (upstream) on all templates (plugin-deploy#37)
- CSC Plugin 0.4.0 on all templates
- Metamod:Source 2.0.0-git1469 on all templates
- CounterStrikeSharp 1.0.376 on all templates

**Changes:**
- Remove `matchzy_tech_pause_duration` and `matchzy_max_tech_pauses_allowed` from `MatchZy/config.cfg` in all six modes. MatchZy 0.9.1 removed them (they never had an effect), so they logged `Unknown command`.
- Set MatchZy 0.9.1's new options explicitly in all six modes: `matchzy_tech_pause_flag ""`, `matchzy_max_tech_pauses 0`, `matchzy_tech_pause_time 0`, `matchzy_time_to_start 0`, `matchzy_time_to_start_veto 0`. Tech pauses stay unlimited by policy; admins enforce rulebook 6.1.6 only on abuse.
- Combine and FA-Colo: `matchzy_ready_mode 1` with `matchzy_join_start_delay 60`. The match starts 60 seconds after all 10 players have joined, with no `.ready`. Someone leaving stops the countdown. Both play 5v5 only.
- Combine and FA-Colo: `matchzy_minimum_ready_required` 8 → 5. In a loaded match it is the per-team minimum that join-ready mode and `.forceready` use (8 could never be met by a 5-player team). Neither mode runs unloaded (`matchzy_kick_when_no_match_loaded true`), where it is a total across all players.
- Combine and FA-Colo: `matchzy_allow_force_ready false`. With join-ready, a force-readied team stays ready even if a player leaves during the countdown, so the match could start 4v5. With the old minimum of 8 it never worked there anyway. Admins can still `.forcestart`.
- Match: `matchzy_minimum_ready_required` 8 → 4. A team of 4 can `.forceready` and play 4v5. A normal start is unchanged: every connected player on both sides must `.ready`, with at least 5 per side, so 4 of 5 ready doesn't start. Match never runs unloaded, where the value would be a total. Known MatchZy 0.9.1 gaps: a force-ready carries over to later BO3 maps (that team then needs only 4 ready), and coaches on a side count as players (so 4 players plus a coach can `.ready`, as before, and 3 plus a coach can `.forceready`).
- Scrim, Preseason and 1v1 keep `.ready` and their current values.
- **Requires MatchZy 0.9.1** for Combine and FA-Colo autostart. On 0.9.0 the new options log `Unknown command`, and both modes still use `.ready` with force-ready off.

### s21.10 — 2026-10-02

**Plugins:**
- MatchZy 0.9.0 (upstream) on all templates
- CSC Plugin 0.4.0 on all templates
- Metamod:Source 2.0.0-git1469 on all templates
- CounterStrikeSharp 1.0.376 on all templates

**Changes:**
- Scrim and Preseason ship a CounterStrikeSharp `core.json` that adds `.` as a public chat trigger. `.map` now goes through CSC Plugin's allowlist like `!map`. MatchZy 0.9.0 leaves any `.X` command that has a `css_X` twin to CounterStrikeSharp, so those run once, as before. Known side effects: `.reload_admins` runs twice (two denial replies), and a command typed with a leading space (` .ready`) is no longer handled. The file is CounterStrikeSharp 1.0.376's `core.example.json` with that one change; re-check it on CounterStrikeSharp upgrades.

### s21.9 — 2026-10-02

**Plugins:**
- MatchZy 0.9.0 (upstream) on all templates
- CSC Plugin 0.4.0 on all templates
- Metamod:Source 2.0.0-git1469 on all templates
- CounterStrikeSharp 1.0.376 on all templates

**Changes:**
- Limit Scrim and Preseason `MapAliases` to the s21 map pool (ancient, anubis, cache, dust2, inferno, mirage, nuke). CSC Plugin 0.4.0 treats them as the `!map` allowlist and rejects everything else.
- CSC Plugin 0.4.0 is built for CounterStrikeSharp 1.0.376 (net10).

### s21.8 — 2026-10-01

**Plugins:**
- MatchZy 0.9.0 (upstream) on all templates
- CSC Plugin 0.3.0 on all templates
- Metamod:Source 2.0.0-git1469 on all templates
- CounterStrikeSharp 1.0.376 on all templates

**Changes:**
- Set the shared `sv_password` and `tv_password` in all six modes (#21). CSC-Web#380 and csc-discored#171 add the password to connect commands.
- Add `sv_clantags_enabled 0` to `server.cfg` in all six modes. This also hides MatchZy's `[Team COACH]` tags.
- Remove the fork-only `matchzy_clan_tags_enabled` from `MatchZy/config.cfg`.
- Remove `bot_kick` from `MatchZy/warmup.cfg`, as upstream 0.9.0 did: it also kicks CSTV. MatchZy now kicks bots by user ID.
- Pin `mp_halftime_duration "30"` (rulebook 6.1.5.1) in every mode except 1v1. MatchZy 0.9.0's `live.cfg` raised it from 15 to 20.
- Add an empty `MatchZy/admins.json` to every mode. It overwrites the copy older MatchZy zips left on templates, which made the MatchZy author an admin.

### s21.7 — 2026-09-26

**Plugins:**
- MatchZy 0.8.15-cssharp-1.0.375-csc.3 on all templates
- CSC Plugin 0.3.0 on all templates
- Metamod:Source 2.0.0-git1469 on all templates
- CounterStrikeSharp 1.0.375 on all templates

**Changes:**
- Remove `cl_show_clan_in_death_notice` from all six game mode configs.

### s21.6 — 2026-09-26

**Plugins:**
- MatchZy 0.8.15-cssharp-1.0.375-csc.3 on all templates
- CSC Plugin 0.3.0 on all templates
- Metamod:Source 2.0.0-git1469 on all templates
- CounterStrikeSharp 1.0.375 on all templates

**Changes:**
- Enable MatchZy ready/unready clan tags in all six mode configs. CSC match JSON omits team tags, so live match clan tags remain blank.
- MatchZy csc.3 packages the same enabled default and includes the csc.2 removeplayer fix.

### s21.5 — 2026-09-24

**Plugins:**
- MatchZy 0.8.15-cssharp-1.0.375-csc.1 on all templates
- CSC Plugin 0.3.0 on all templates
- Metamod:Source 2.0.0-git1469 on all templates
- CounterStrikeSharp 1.0.375 on all templates

**Changes:**
- MatchZy csc.1 records demos to an absolute `csgo/MatchZy/` path. The relative path
  resolved under `csgo/addons/metamod/`, so demos failed to record
  (csconfederation/MatchZy#9).
- Rebuild the CSC MatchZy fork against the official upstream
  CounterStrikeSharp.API 1.0.375 package (previously the fork's 1.0.375-46 test
  package) and deploy it to every template.
- Update CounterStrikeSharp to upstream 1.0.375 (CS2 1.41.8.2) and Metamod:Source
  to 2.0.0-git1469 on every template. This replaces the Preseason-only test
  builds and the 1.0.373 / git1411 pins on Match, Scrim, Combine, and FA-Colo.
  CS# 1.0.375 requires Metamod 1469 (KHook), so the two move together.
- Set an absolute `sv_logsdir` (`/home/dathost/cs2_linux/game/csgo/logs`) in all
  six `server.cfg` files. The relative `logs` resolved under `csgo/addons/metamod/`
  and silently wrote no log files.

### s21.4 — 2026-09-23

**Plugins:**
- MatchZy 0.8.15-cssharp-1.0.372 on Match, Scrim, Combine, and FA-Colo;
  0.8.15-cssharp-1.0.375-46 on Preseason
- CSC Plugin 0.3.0 on all templates
- Metamod:Source 2.0.0-git1411 on Match, Scrim, Combine, and FA-Colo;
  2.0.0-git1469 on Preseason
- CounterStrikeSharp 1.0.373 on Match, Scrim, Combine, and FA-Colo;
  1.0.375-46 on Preseason

**Changes:**
- Enable `cl_show_clan_in_death_notice` in all six game mode configs.

### s21.3 — 2026-09-23

**Plugins:**
- MatchZy 0.8.15-cssharp-1.0.372 on Match, Scrim, Combine, and FA-Colo;
  0.8.15-cssharp-1.0.375-46 on Preseason
- CSC Plugin 0.3.0 on all templates
- Metamod:Source 2.0.0-git1411 on Match, Scrim, Combine, and FA-Colo;
  2.0.0-git1469 on Preseason
- CounterStrikeSharp 1.0.373 on Match, Scrim, Combine, and FA-Colo;
  1.0.375-46 on Preseason

**Changes:**
- Restore Metamod 1411 for templates with the older CS# build after the Scrim
  Metamod 1469 canary failed to load MatchZy and CscPlugin. Preseason keeps
  Metamod 1469 with its newer CS# test build.
- Keep the logging and `tv_*` config fixes released in s21.2; no config files
  changed in this release.

### s21.2 — 2026-09-23

**Plugins:**
- MatchZy 0.8.15-cssharp-1.0.375-46 on Preseason; 0.8.15-cssharp-1.0.372 elsewhere
- CSC Plugin 0.3.0
- Metamod:Source 2.0.0-git1469 on all templates
- CounterStrikeSharp 1.0.375-46 on Preseason; 1.0.373 elsewhere

**Changes:**
- Configure `sv_logfile` and `sv_logsdir` before `log on` in every mode so the
  file logger has its destination when logging starts. Use `logs` without a
  trailing slash; the old value produced `logs//` in file headers. This is a
  precaution based on the September 23 startup log, pending validation on a
  fresh CS2 server.
- Remove `tv_snapshotrate` and `tv_show_allchat` from every `server.cfg` because
  the current game build reports both as unknown commands.
- Align the version document with the Metamod 1469 rollout and Preseason-only
  CounterStrikeSharp/MatchZy test builds. The plugin binaries themselves are
  pinned and deployed by `plugin-deploy`.

### s21.1 — 2026-09-01

**Plugins:**
- MatchZy 0.8.15-cssharp-1.0.372 (CSC fork)
- CSC Plugin 0.3.0
- Metamod:Source 2.0.0-git1411
- CounterStrikeSharp 1.0.373

**Changes:**
- **Breaking:** Remove the discontinued CS2FOW plugin and its Combine/FA-Colo
  configuration, including the `cfg/cs2fow.cfg` entry from the generated mode
  comparison.
- Update CounterStrikeSharp to 1.0.373 for CS2 1.41.7.7 and Metamod:Source to
  2.0.0-git1411 (built from upstream commit
  `7ec0f16948ab3a0910a98b4ac10e1c0e360d5339`).
- Update the CSC MatchZy fork to 0.8.15-cssharp-1.0.372 and CSC Plugin to
  0.3.0, matching plugin-deploy's manifest.
- Regenerate `modes.md` with FA-Colo and refresh all config version stamps for
  this release.

### s21.0 — 2026-07-28

**Plugins:**
- MatchZy 0.8.15-cssharp-1.0.371 (CSC fork)
- CSC Plugin 0.2.1
- Metamod:Source 2.0.0-git1410
- CounterStrikeSharp 1.0.371
- CS2FOW 0.3.1 (Combine only)

**Changes:**
- Add `configs/Combine/cfg/cs2fow.cfg` — the first CSC-owned CS2FOW config. CS2FOW execs
  `cfg/cs2fow.cfg` by name at load and again on every `OnLevelInit`, and plugin-deploy overlays
  csc-configs on top of the plugin archive, so this file now fully overrides the upstream-shipped
  defaults. Previously Combine ran upstream's cfg unmodified.
- Settings are deliberately biased toward failing open (revealing players rather than hiding them)
  and toward lower server cost, not toward maximum anti-wallhack coverage:
  `cs2fow_smoke_occlusion 0`, `cs2fow_visibility_hold_ms 200`,
  `cs2fow_shoulder_base_units`/`cs2fow_max_shoulder_units` both 128, `cs2fow_update_interval_ms 1`.
  Rationale for each is inline in the file.
- `cs2fow_update_interval_ms` stays at 1 (capture every tick) deliberately, and the file documents
  why it must not be raised to save CPU: `CheckTransmit` applies the worker's last published result
  verbatim rather than computing visibility, and the 100ms staleness gate only bounds how long a
  stale *hide* persists — nothing reveals a player early. The capture interval is therefore the
  worst-case time-to-reveal, and an enemy exposed but unsent for even one tick is not acceptable.
- `sv_enable_donttransmit 0` is carried into this file. It is required by CS2FOW and was previously
  supplied by the upstream cfg; overriding without it would silently revert engine transmit behavior.
- `tools/generate_mode_diffs.sh`: add `cfg/cs2fow.cfg` to the compared file list, so `modes.md`
  reflects it. Mode-local files are skipped silently for modes that don't ship them.
- No change to Match/Scrim/Preseason/1v1 — they carry `remove: [cs2fow]` in plugin-deploy and
  intentionally ship no cs2fow.cfg.

### s20.5 — 2026-07-27

**Plugins:**
- MatchZy 0.8.15-cssharp-1.0.371 (CSC fork)
- CSC Plugin 0.2.1
- Metamod:Source 2.0.0-git1410
- CounterStrikeSharp 1.0.371
- CS2FOW 0.3.1 (Combine only)

**Changes:**
- Sync plugin dependency table with plugin-deploy's `manifest.yaml`: bump CSC Plugin 0.2.0 → 0.2.1 and Metamod:Source git1403 → git1410.
- Add CS2FOW as a tracked plugin dependency (previously untracked here). It ships only on the Combine template as a rollout canary; Match/Scrim/Preseason explicitly remove it.
- No config file changes in this revision — plugin-deploy owns the actual server-side plugin builds this document tracks.

### s20.4 — 2026-07-10

**Plugins:**
- MatchZy 0.8.15-cssharp-1.0.371 (CSC fork)
- CSC Plugin 0.2.0
- Metamod:Source 2.0.0-git1403
- CounterStrikeSharp 1.0.371

**Changes:**
- Add `CscPlugin.json` to Scrim and Preseason templates (`addons/counterstrikesharp/plugins/CscPlugin/`), enabling `MapChangeMode` so players can run `!map <name>` / `!changemap <name>`.
- Map aliases cover the standard pool with common shorthands (`d2`, `anc`, `inf`, `mir`, `op`, `over`, `vert`, plus full names); `office` intentionally excluded.

### s20.3 — 2026-06-12

**Plugins:**
- MatchZy 0.8.15
- CSC Plugin 0.2.0
- Metamod:Source 1401
- CounterStrikeSharp 1.0.368

**Changes:**
- Enable detailed match logging in `server.cfg` across Match, Scrim, Combine, Preseason, and 1v1 modes.
- Add `mp_logdetail 3`, `mp_logmoney 1`, and `mp_logdetail_items 1` to capture damage, money, and item logging.

### s20.2 — 2026-06-02

**Plugins:**
- MatchZy 0.8.15
- CSC Plugin 0.2.0
- Metamod:Source 1401
- CounterStrikeSharp 1.0.368

**Changes:**
- Add CSC Plugin 0.2.0 to tracked plugin dependencies.
- Update plugin dependencies to CounterStrikeSharp 1.0.368.
- Add 1v1 mode config: `server.cfg`, `gamemode_competitive_server.cfg`, `MatchZy/config.cfg`, `MatchZy/live_override.cfg`, `MatchZy/warmup.cfg`.
- 1v1 settings: AK47 + deagle, full armor, no grenades, no economy, 16-round format (first to 9), 10-minute round time, no timeouts, unlimited OT.
- Extend `generate_mode_diffs.sh` to include 1v1 in the mode comparison table.

### s20.1 — 2026-05-07

**Plugins:**
- MatchZy 0.8.15
- Metamod:Source 1401
- CounterStrikeSharp 1.0.367

**Changes:**
- Enable free armor during MatchZy warmup across Match, Scrim, Combine, and Preseason.
- Explicitly disable free armor during live competitive play across Match, Scrim, Combine, and Preseason.
- Update plugin dependencies to Metamod:Source 1401.

### s20.0 — 2026-04-25

**Plugins:**
- MatchZy 0.8.15
- Metamod:Source 2.0.0.1396
- CounterStrikeSharp 1.0.367

**Changes:**
- Start the Season 20 release line.
- Update plugin dependencies to Metamod:Source 2.0.0.1396 and CounterStrikeSharp 1.0.367.

### s19.3 — 2026-03-28

**Plugins:**
- MatchZy 0.8.15
- Metamod:Source 1389
- CounterStrikeSharp 1.0.363

**Changes:**
- Remove the decorative `CSC <Mode> Config Loaded` and `<Mode> is Live` banner lines from all `MatchZy/live_override.cfg` files.
- Stamp `MatchZy/live_override.cfg` footers as `CSC <Mode> is Live` instead of `CSC <Mode> Config Loaded`.
- Update config tooling so header/footer stamping and linting preserve the new `live_override.cfg` footer format.

### s19.2 — 2026-03-18

**Plugins:**
- MatchZy 0.8.15
- Metamod:Source 1389
- CounterStrikeSharp 1.0.363

**Changes:**
- Update plugin dependencies to Metamod:Source 1389 and CounterStrikeSharp 1.0.363.
- Disable player annotations in `gamemode_competitive_server.cfg` across Match, Scrim, Combine, and Preseason.

### s19.1 — 2026-02-17

**Plugins:**
- MatchZy 0.8.15
- Metamod:Source 1383
- CounterStrikeSharp 1.0.362

**Changes:**
- Establish release/ref strategy: immutable `s19.x` releases, `live` deployment pointer, `s19` season reference.

### s19.0 — 2026-01-06

**Plugins:**
- MatchZy 0.8.15
- Metamod:Source 1375
- CounterStrikeSharp 1.0.355

**Changes:**
- Start Season 19.0 release line

### s0.0 — YYYY-MM-DD

**Plugins:**
- MatchZy x.x.x
- CSC Plugin x.x.x
- Metamod:Source x.x.x
- CounterStrikeSharp x.x.x

**Changes:**
- Initial release

---

## Tagging Releases

When ready to mark a release:

```bash
# Tag the current commit
git tag -a s20.0 -m "Season 20.0 - description"

# Push the tag
git push origin s20.0

# Create GitHub release from the release tag
gh release create s20.0 --title "s20.0" --notes "Season 20.0 config release"

# Promote to live after validation
git tag -fa live -m "Promote s20.0 to live" s20.0^{}
git push origin refs/tags/live --force
```

To see all releases:
```bash
git tag -l "s*.*"
```

To check which release a deployed hash belongs to:
```bash
git tag --contains <hash>
```

To see what's changed since last release:
```bash
git log s20.0..HEAD --oneline
```
