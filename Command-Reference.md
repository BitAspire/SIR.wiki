# Command Reference

Commands come from command providers and modules. Each provider keeps its files in `plugins/SIR/commands/<provider>/` (`commands.yml`, `lang.yml`, and `data.yml` where needed), and `plugins/SIR/commands/states.yml` stores which providers are enabled. Module commands live in `plugins/SIR/modules/<Name>/`. Use this page to understand what each command does and which permissions control it.

## Administrative Commands
| Command | Default Permission | Purpose | Configuration Files |
| --- | --- | --- | --- |
| `/sir` | `sir.admin` | Entry point for every subcommand below; `sir.admin` grants `sir.admin.*`. | `commands/main/lang.yml` |
| `/sir modules [<module>] [enable\|disable\|toggle]` | `sir.admin.modules` | View enabled/disabled modules or change a module's state. | `commands/main/lang.yml` |
| `/sir commands [<provider>] [enable\|disable\|toggle]` | `sir.admin.commands` | View command providers or change a provider's state (saved to `commands/states.yml`). | `commands/states.yml` |
| `/sir about` | `sir.admin.about` | Show plugin information. | `commands/main/lang.yml` |
| `/sir reload` | `sir.admin.reload` | Reload configurations without restarting. | `commands/main/lang.yml` |
| `/sir help` | `sir.admin.help` | List the available subcommands. | `commands/main/lang.yml` |
| `/sir support` | `sir.admin.support` | Send the support Discord link. | `commands/main/lang.yml` |
| `/sir migrate <Essentials\|SIR\|Placeholders> [--all]` | `sir.admin.migrate` | Import data from EssentialsX or older SIR files. `Placeholders` rewrites old `sir_` placeholders to the dashed form inside `plugins/SIR/`; `--all` scans every plugin folder. Backups go to `plugins/SIR/back-ups/`. | `commands/main/lang.yml` |

## Broadcasting & Messaging
| Command | Default Permission | Highlights | Configuration Files |
| --- | --- | --- | --- |
| `/print` (`/raw-message`, `/raw-msg`, `/rawmsg`, `/emit`) | `sir.print` | Send formatted chat, action bar, title, boss bar, TAB header/footer, toast, or JSON messages. Part of the CustomCommands module. | `modules/CustomCommands/commands/print.yml` |
| `/print targets` | `sir.print.targets` | Explain the target selectors (`<player>`, `@a`, `world:`, `radius:`, `perm:`, `group:`). | `modules/CustomCommands/commands/print.yml` |
| `/announce` (`/announcer`, `/announcements`, `/announcement`) | `sir.announce` | `help` shows usage; `preview [<id>]` previews an announcement. | `modules/Announcements/commands.yml` |
| `/chat-view` (`/chatview`, `/chat-toggle`, `/chattoggle`, `/ctoggle`) | None | Toggle visibility for local chat channels. | `modules/Channels/commands.yml` |
| `/chat-color` (`/chatcolor`, `/color`) | `sir.color` | Open the InventoryFramework GUI or pick a colour, format, `rainbow`, `gradient`, or `reset`. | `commands/ColorProvider/` |
| `/clear-chat` (`/clearchat`, `/cc`, `/clear`) | `sir.clear-chat` | Wipe chat for everyone (`@a`) or one player. Part of the CustomCommands module. | `modules/CustomCommands/commands/clear-chat.yml` |

Discord webhooks are no longer a `/print` subcommand. Put the `[webhook:<id>]` tag at the start of a message line to send it through a webhook defined in `webhooks.yml`.

## Private Messaging Suite
| Command | Default Permission | Highlights | Configuration Files |
| --- | --- | --- | --- |
| `/message` (`/m`, `/msg`, `/tell`) | `sir.message` | Send private messages with hover/click feedback and sounds. | `commands/MessageProvider/` |
| `/reply` (`/r`) | `sir.reply` | Respond to the last private message sender. | `commands/MessageProvider/` |
| `/ignore` (`/ig`) | `sir.ignore` | Manage a personal ignore list persisted in `commands/IgnoreProvider/data.yml`. | `commands/IgnoreProvider/` |

## Moderation Commands
| Command | Default Permission | Highlights | Configuration Files |
| --- | --- | --- | --- |
| `/mute` | `sir.mute` | Apply indefinite mutes; ties into moderation module messaging. | `commands/MuteProvider/` |
| `/tempmute` (`/temp-mute`, `/tmute`) | `sir.temp-mute` | Apply timed mutes with configurable templates. | `commands/MuteProvider/` |
| `/unmute` | `sir.unmute` | Remove active mutes. | `commands/MuteProvider/` |
| `/check-mute` (`/cmute`, `/checkmute`) | `sir.check-mute` | Inspect mute status for a player. | `commands/MuteProvider/` |

## Command Tips
- Many commands support aliases defined in their YAML files (e.g., `/color`, `/rawmsg`, `/ig`).
- Language strings for success/error messages live alongside each command configuration under `lang.yml` files.
- Use `/sir commands` in-game to review command providers and their current status, and `/sir commands <provider> disable` to turn one off.
- Set `override-existing: false` in a command's YAML if you prefer another plugin's implementation.

Grant permissions through your Vault-compatible manager and reload after editing the YAML files to apply changes.
