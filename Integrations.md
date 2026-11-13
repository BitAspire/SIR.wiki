# Integrations

SIR detects and collaborates with multiple third-party plugins. This page outlines what each integration does and how to configure it.

## Bundled Libraries
- **Takion 2.2.3** – Provides the scheduler, animated boss bars, gradient/formatting engine, and shared resource helpers. The library is shaded inside the jar, so no separate dependency is required.
- **InventoryFramework** – SIR's own fork is shaded in for menus such as the `/chat-color` GUI.
- **AdvancementInfo** – Shaded in for the Advancements module.
- **bStats** – Anonymous metrics collection (ID `25264`). Disable it globally through `plugins/bStats/config.yml` if desired.

## Permissions & Chat
- **Vault** – Grants SIR access to group prefixes/suffixes and permission checks. When Vault is absent the plugin falls back to basic permission logic.
- **InteractiveChat** – Detected for compatibility so both plugins can cooperate on hover/click components.
- **ViaVersion** and **PacketEvents** – Optional soft dependencies. PacketEvents is required for `[toast]` advancement popups (1.12+).

## Placeholder Support
- **PlaceholderAPI** – Optional but recommended. SIR registers the `sir-tag`, `sir-emoji`, and `sir-custom` expansions, and you can use placeholders in:
  - Chat formats (`channels.yml`)
  - Announcements and command outputs
  - Join/Quit messages and mentions
  - Discord embed templates
- Identifiers now use dashes. Run `/sir migrate Placeholders [--all]` to rewrite old `sir_` placeholders.

## Discord Bridges
- **DiscordSRV & EssentialsDiscord** – Enable the Discord module to stream first-join, join, quit, global chat, and advancement events into Discord channels.
  - Configure routing in `plugins/SIR/modules/Discord/config.yml` with `default-server` and `channel-ids`, using channel IDs or cross-server mappings (`OTHER_SERVER_ID:CHANNEL_ID`).
  - Each event supports plain text and embeds with author, thumbnail, title, description, colour, and timestamp fields.
  - EssentialsDiscord manages its own configuration; SIR only sends formatted payloads.

## Authentication Plugins
SIR recognises the following login plugins:
- AuthMe
- nLogin
- OpeNLogin

The Login module has no configuration file. Set `spawn-before-login` in `plugins/SIR/modules/JoinQuit/config.yml` to decide whether first-join spawn handling runs before login hooks finish, and define spawn locations within your join message groups. This prevents location leaks and keeps the onboarding flow consistent across plugins.

## Vanish Plugins
SIR integrates with CMI, EssentialsX, SuperVanish, and PremiumVanish. With the Vanish module enabled you can:
- Block vanished players from chatting entirely.
- Require a special chat prefix/suffix (with optional regex matching) so staff can intentionally talk while hidden.
- Provide custom feedback messages when a vanished player attempts to speak without the key.

## Moderation Suites
- **AdvancedBan** – When installed, SIR also treats players muted by AdvancedBan as muted. SIR's Moderation module can complement punishment plugins by running commands after violation limits (e.g., `mute {player} Caps`).
- The `/mute`, `/tempmute`, `/unmute`, and `/check-mute` commands store their data under `plugins/SIR/commands/MuteProvider/`, allowing you to align SIR's mute system with your broader moderation stack.

## Discord Webhooks
Separate from the Discord module, `plugins/SIR/webhooks.yml` lets you define webhook endpoints. Start any message line with `[webhook:<id>]` (for example in `/print` or custom commands) to broadcast announcements or staff alerts directly to Discord without relying on DiscordSRV.

Keep these integrations enabled only when you use them—SIR checks for each plugin at startup and logs a summary so you know what was detected.
