# Module Reference

SIR divides its functionality into modular building blocks. Toggle them from `plugins/SIR/modules/states.yml`, then use the linked configuration files to adjust behaviour. Module data lives under `plugins/SIR/modules/<Name>/` (for example `plugins/SIR/modules/JoinQuit/`).

## Join & Quit
- **Primary files:** `plugins/SIR/modules/JoinQuit/config.yml`, `plugins/SIR/modules/JoinQuit/messages.yml`
- **Main keys:** `disable-vanilla-messages` (join/quit), `cooldown` (join/between/quit), `spawn-before-login`, `log-to-console`.
- **Highlights:**
  - Disable vanilla join/quit spam while leaving SIR’s custom messages intact.
  - Apply cooldowns between join/quit announcements to prevent rapid reconnect spam.
  - Define first-join, group-based join, and quit messages with separate public/private outputs.
  - Attach sounds, invulnerability windows, spawn teleports, and priority-based overrides per entry.

## Announcements
- **Primary files:** `plugins/SIR/modules/Announcements/config.yml`, `plugins/SIR/modules/Announcements/announcements.yml`, `plugins/SIR/modules/Announcements/commands.yml`, `plugins/SIR/modules/Announcements/lang.yml`
- **Main keys:** config `interval`, `random`, `log-to-console`; `announcements` root in announcements.yml.
- **Highlights:**
  - Schedule broadcasts in ticks with sequential or random rotation.
  - Combine chat, action bar, title/subtitle, boss bar, and sound effects in a single announcement entry.
  - Execute console commands alongside each broadcast to trigger events or rewards.

## MOTD
- **Primary files:** `plugins/SIR/modules/MOTD/config.yml`, `plugins/SIR/modules/MOTD/motd.yml`
- **Main keys:** `always-load-default-icon`, `max-players` (type/count), `server-icon` (usage/image), `random-motd`, `center-width`.
- **Highlights:**
  - Switch between default, maximum, or custom server-list player counts.
  - Rotate icons (single, random, or ordered lists) from the dedicated icons folder.
  - Maintain multiple MOTD styles with two-line formatting and rainbow/colour tags.

## Advancements
- **Primary files:** `plugins/SIR/modules/Advancements/config.yml`, `plugins/SIR/modules/Advancements/messages.yml`, `plugins/SIR/modules/Advancements/data.yml`
- **Main keys:** `worlds`, `game-modes`, `advancements` (enabled/whitelist/list), `log-to-console`; `data` root in data.yml.
- **Highlights:**
  - Filter advancement broadcasts by world, game mode, or specific advancement IDs.
  - Tailor message formats for task, goal, challenge, and custom advancements.
  - Reward players with console or player-executed commands triggered by advancement completions.

## Chat System
These are now standalone modules—enable or disable each individually.

### Channels
- **Primary files:** `plugins/SIR/modules/Channels/channels.yml`, `plugins/SIR/modules/Channels/config.yml`, `plugins/SIR/modules/Channels/commands.yml`, `plugins/SIR/modules/Channels/lang.yml`
- **Main keys:** `version`, `default-channel`, `channels` in channels.yml; `default-bukkit-format`, `user-muted`, `simple-logger`, `allow-empty` in config.yml.
- Manage global and local channels with inheritance from `default-channel`.
- Assign permissions, priorities, prefixes/suffixes, click or hover actions, and colour policies per channel.
- Configure local subchannels with message prefixes or commands for quick access. See the [Chat Channels](Chat-Channels.md) guide for an in-depth walkthrough.

### Cooldowns
- **Primary file:** `plugins/SIR/modules/Cooldowns/cooldowns.yml`
- **Main keys:** `cooldowns` root.
- Define per-permission cooldown timers and spam checks.
- Trigger console commands and custom warning messages when thresholds are exceeded.

### Emojis
- **Primary file:** `plugins/SIR/modules/Emojis/emojis.yml`
- **Main keys:** `emojis` root.
- Replace shortcuts with coloured, formatted text or Unicode characters.
- Enforce permission, priority, and group rules, plus regex or word-only matching to fine-tune replacements.

### Mentions
- **Primary file:** `plugins/SIR/modules/Mentions/mentions.yml`
- **Main keys:** `mentions` root.
- Allow players to ping each other with sound feedback, hover tooltips, click-to-reply actions, and custom display formats.
- Configure different mention profiles with unique permissions or prefixes.

### Moderation
- **Primary files:** `plugins/SIR/modules/Moderation/config.yml`, `plugins/SIR/modules/Moderation/swearing.yml`, `plugins/SIR/modules/Moderation/caps.yml`, `plugins/SIR/modules/Moderation/links.yml`, `plugins/SIR/modules/Moderation/format.yml`
- **Main keys:** config `lang-names`, `log-violations`, `notify-staff`; swearing `enabled`, `control`, `banned-words`, `replace-options`, `warnings`, `actions`, `bypass`; caps `enabled`, `control`, `warnings`, `maximum-caps`, `actions`, `bypass`; links `enabled`, `control`, `allowed-links`, `replace-options`, `warnings`, `actions`, `bypass`; format `enabled`, `capitalize`, `characters`, `bypass`.
- Block or replace swearing, excessive caps, or unapproved links with tiered violation limits.
- Notify staff with configurable permission checks and log violations to the console.
- Optionally enforce automatic message formatting (capitalization, prefixes, suffixes).

### Tags
- **Primary file:** `plugins/SIR/modules/Tags/tags.yml`
- **Main keys:** `tags` root.
- Provide customisable chat tags with permission, priority, and group requirements.
- Supply hover descriptions so players understand how tags are earned.

## Scoreboard
- **Primary files:** `plugins/SIR/modules/Scoreboard/config.yml`, `plugins/SIR/modules/Scoreboard/profiles.yml`, `plugins/SIR/modules/Scoreboard/commands.yml`, `plugins/SIR/modules/Scoreboard/lang.yml`
- **Main keys:** `settings`, `performance`, `compatibility` in config.yml; `profiles` root in profiles.yml.
- Custom sidebars with profiles, conditions, animations and cached placeholder updates.

## Custom Commands
- **Primary files:** `plugins/SIR/modules/CustomCommands/config.yml`, `plugins/SIR/modules/CustomCommands/commands.yml`, `plugins/SIR/modules/CustomCommands/lang.yml`, `plugins/SIR/modules/CustomCommands/menu.yml`, plus one file per command under `plugins/SIR/modules/CustomCommands/commands/`
- **Main keys:** config `permission-prefix`, `cooldown`, `max-repeat`; `commands` root in commands.yml.
- Creates custom commands from the files in the commands folder, one file per command.

## Discord Hook
- **Primary file:** `plugins/SIR/modules/Discord/config.yml`
- **Main keys:** `default-server`, `channel-ids` (first-join/join/quit/global-chat/advancements), `messages` (per event text/player-webhook/embed).
- Route first-join, join, quit, chat, and advancement events to specific DiscordSRV or EssentialsDiscord channels.
- Mix plain text with embed sections (author, thumbnail, description, timestamp, colours) per event.
- Support cross-server relays using the `OTHER_SERVER_ID:CHANNEL_ID` syntax.

## Login Hook
- **Primary file:** none; the Login module has no configuration file.
- Coordinate with authentication plugins (AuthMe, nLogin, OpeNLogin).
- Teleport players before or after authentication and reuse join message spawn definitions for consistent behaviour.

## Vanish Hook
- **Primary file:** `plugins/SIR/modules/Vanish/config.yml`
- **Main keys:** `fake-join-quit`, `vanish-chat` (`enabled`, `key`, `regex`, `prefix`, `not-allowed-messages`).
- Detect players hidden by vanish plugins (CMI, EssentialsX, SuperVanish, etc.).
- Optionally require a chat key prefix (with regex support) to let vanished players talk, or block them entirely with a friendly error message.

## Command Configurations
- **Directory:** `plugins/SIR/commands/` (states in `plugins/SIR/commands/states.yml`)
- Provider folders: `ColorProvider`, `IgnoreProvider`, `MessageProvider`, `MuteProvider`, `NickProvider`, `SettingsProvider` (each with `commands.yml`, `lang.yml`; Color, Ignore and Mute also have `data.yml`; Color has `menu.yml`; Settings has `settings.yml`).
- Includes per-command toggles, aliases, permission nodes, GUI menus (chat colour selector), language entries, and stored data.
- Update these files to alter the behaviour of `/sir`, `/print`, `/announcer`, `/chatview`, `/chatcolor`, `/ignore`, `/clearchat`, `/msg`, `/reply`, and the mute suite.

Use the module toggles to keep only what you need—SIR’s architecture ensures unused systems stay dormant and do not impact performance.
