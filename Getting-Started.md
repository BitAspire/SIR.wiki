# Getting Started

This guide walks through installing SIR, preparing the configuration files, and activating the modules that suit your server.

## 1. Installation Checklist
1. **Download the latest SIR jar** from the project releases page.
2. **Copy the jar into `plugins/`** on your Spigot/Paper/Folia server. No external libraries are required—Takion and metrics tooling are already packaged in the jar.
3. **Start the server once**. SIR will generate its data folder and write default YAML files plus bundled module and command jars directly under `plugins/SIR/`.
4. **Confirm the folder layout:**
   - `plugins/SIR/config.yml`
   - `plugins/SIR/bossbars.yml`
   - `plugins/SIR/webhooks.yml`
   - `plugins/SIR/commands/` (`lang.yml`, `main/lang.yml`, `states.yml`, `<provider>/`, `*.jar`)
   - `plugins/SIR/modules/` (`states.yml`, `<Name>/`, `*.jar`)
   - `plugins/SIR/users/`
   - `plugins/SIR/logs/`
5. **Stop the server** so you can make configuration changes safely.

## 2. First-Run Priorities
| File | Purpose | Key Actions |
| --- | --- | --- |
| `config.yml` | Global preferences | Decide whether to colour console logs, expose message prefixes, or allow Bukkit’s default configuration methods. |
| `modules/states.yml` | Module toggles | Enable/disable JoinQuit, Announcements, MOTD, Advancements, Channels, Discord, Scoreboard, CustomCommands, and the other bundled modules. |
| `modules/Channels/channels.yml` | Channel layout | Review the default/global channel, then design any staff, VIP, or local channels. |
| `modules/JoinQuit/messages.yml` | Join, first-join, and quit flows | Customize public/private lines, sounds, and spawn/invulnerability behaviour per permission group. |
| `modules/Announcements/announcements.yml` | Automated broadcasts | Mix chat, action bar, title, and command actions to match your schedule. |

## 3. Enabling Modules
- Toggle each module under `modules/states.yml` (`modules.<Name>.enabled`). Each bundled module is its own jar and folder (Channels, JoinQuit, Announcements, Discord, Scoreboard, CustomCommands, and others).
- In-game on Minecraft 1.14 or newer, `/sir modules` opens a GUI: left-click toggles a module, right-click opens the in-game config editor when that module has a `config.yml`.
- From console or older servers, use `/sir modules <module> [enable|disable|toggle]`.
- Reload in-game with `/sir reload` or restart the server. SIR logs a summary of loaded/enabled/registered modules so you can verify the state quickly.

## 4. Permissions & Groups
- SIR reads permissions from your Vault-compatible manager. `/sir commands` opens the commands GUI on Minecraft 1.14 or newer; each provider’s permission nodes live in that provider’s bundled `commands.yml`.
- Channel, emoji, tag, cooldown, and message rules can also enforce permissions defined inside their respective YAML entries.
- Use the `group` attribute in emojis and tags if you rely on group tracking from your permissions plugin. Channels filter recipients with `audience.group` (`recipient-group`).

## 5. Update Management
- Automatic update checks are controlled in `config.yml` (`updater.on-start`, `updater.send-op`).
- `config.yml` contains an `update: true` flag—leave this enabled to receive inline changelog hints when defaults change between versions. Bundled module and command jars follow `options.load-default-jars.always-update`.
- SIR’s update checker leverages the bundled Takion utilities and only notifies players with `sir.admin.update` unless you disable OP notifications.
- `/sir migrate Placeholders [--all]` rewrites legacy placeholder keys. `/sir` also provides `modules`, `about`, `reload`, `help`, `commands`, `support`, and `migrate`.

## 6. Troubleshooting Tips
- **Missing permissions?** Use `/sir commands` or consult the command reference to confirm nodes, then verify they are granted through your permission plugin.
- **Discord messages not sending?** Make sure `modules/Discord/config.yml` contains valid channel IDs and that DiscordSRV or EssentialsDiscord is running.
- **Login teleport issues?** Set `spawn-before-login` in `modules/JoinQuit/config.yml` according to your authentication plugin’s expectations and define spawn targets inside join message entries.
- **Muted players bypassing chat?** Confirm the Moderation module’s actions and the `/mute` command configuration under `commands/MuteProvider/`.

When in doubt, review the [Module Reference](Module-Reference.md) for per-feature explanations or check console logs—SIR’s startup banner lists exactly which modules and hooks are active.
