# Chat Channels

SIR’s channel system lets you create layered chat experiences without editing code. Everything is managed from `plugins/SIR/modules/Channels/channels.yml`.

## File Structure Overview

```yaml
version: 2
default-channel: {...}
channels:
  local: {...}
  staff: {...}
  member-local: {...}
  trade: {...}
```

- **`version`** identifies the configuration schema. The current format uses `version: 2`.
- **`default-channel`** defines the base settings and the fallback channel for ordinary chat.
- **`channels`** lists each named channel. Each key is the channel ID used by commands and user settings.
- **`inherits`** names another entry under `channels` to inherit from. If omitted, settings come from `default-channel`. Override only the properties you need; lists replace the inherited list.
- **`access.default`** is not inherited by named channels. It defaults to `false` for them and `true` for `default-channel`.

Unknown parents and circular inheritance produce a warning and fall back to `default-channel` during resolution. Local variants are separate entries with `inherits`, rather than nested `local:` children.

## Default Channel Blueprint

`default-channel` is your safety net. Use it to decide:

- Whether the channel is enabled (`enabled`).
- Default access and audience settings (`access.*`, `audience.*`).
- Base colour permissions and default colour (`style.colors.*`).
- Labels and message formatting (`style.tag`, `style.prefix`, `style.suffix`, `style.format`).
- Channel logging (`logging.*`) and Discord relay (`relay-to-discord`).

This full example matches the shipped `channels.yml` in SIR v2.6.1:

```yaml
version: 2

# Channels v2 notes:
# - If inherits is not declared, the channel inherits from default-channel.
# - If access.default is false and there are no prefixes or commands, players cannot select the channel directly.
# - Every audience filter is cumulative.
# - If logging.enabled is false, SIR uses the legacy chat logger behavior.
# - Legacy or hybrid files are auto-migrated to channels v2 on load.
# - Channel text supports MiniMessage through Takion/PrismaticAPI, SIR tags,
#   legacy color codes, hex colors, and documented placeholders.

# Base channel used when a channel does not declare inherits.
default-channel:
  # If false, this channel is ignored by the channel resolver.
  enabled: true
  # Access controls how players select or enter this channel.
  access:
    # If true, players use this channel when no prefix or command selects another one.
    default: true
  # Audience controls who receive messages from this channel.
  audience:
    # Maximum distance, in blocks, between sender and receivers. 0 means the whole server.
    radius: 0
    # If true, the sender also receives their own formatted message.
    include-sender: true
  # Style controls the final chat output for this channel.
  style:
    # Label available as {tag} inside format.
    tag: '&8[&6Global&8]'
    # Color permissions available inside this channel.
    colors:
      # Allows standard Minecraft color codes.
      normal: false
      # Allows formatting codes such as bold, italic, and underline.
      special: false
      # Allows RGB or hex colors when supported by the server.
      rgb: false
      # Allows MiniMessage tags in player messages.
      mini-message: false
      # Channel color used by {color}. If unset, {color} falls back to the sender's chat color.
      default: '&f'
    # Final chat line. Common placeholders: {tag}, {player}, {color}, {chat-color}, {color-start}, {color-end}, and {message}.
    format: '{tag} &7{player}&8: {color}{message}'
  # Logging controls extra channel-specific chat logging.
  logging:
    # If false, SIR uses the legacy/global chat logger behavior.
    enabled: false
  # If true, messages from this channel are relayed through the Discord module.
  # This is independent of radius/global delivery; keep false for staff/private channels.
  relay-to-discord: false

# Additional named channels. Each child key is the channel ID used by commands and user settings.
channels:
  # Local channel selected by !, /l, or /local.
  local:
    # Higher priority channels win when multiple channels match the same message.
    priority: 100
    access:
      # This channel is only selected by its prefix or commands.
      default: false
      # Prefixes typed before a message to select this channel.
      prefixes: [ "!" ]
      # Commands that send directly through this channel.
      commands: [ "/l", "/local" ]
      # If true, the selected prefix is removed from the final message.
      strip-prefix: true
    audience:
      # Maximum distance, in blocks, between sender and receivers.
      radius: 120
    style:
      tag: '&8[&aLocal&8]'
      # Hover text shown when the chat component supports interactive messages.
      hover:
        - '&7Message sent to players within 120 blocks.'
      format: '{tag} &7{player}&8: {color}{message}'
    # Enable this only if this channel should be sent to Discord.
    relay-to-discord: false

  # Staff-only channel example.
  staff:
    # Permission required to send messages through this channel.
    permission: 'sir.channel.staff.use'
    priority: 200
    access:
      # This channel is only selected by its prefix or commands.
      default: false
      prefixes: [ "#" ]
      commands: [ "/sc", "/staffchat" ]
    audience:
      # Permission required to receive messages from this channel.
      permission: 'sir.channel.staff.see'
      include-sender: true
    style:
      tag: '&8[&cStaff&8]'
      colors:
        normal: true
        special: true
        rgb: true
        mini-message: false
        default: '&c'
      hover:
        - '&7Only visible to staff.'
      format: '{tag} &f{player}&8: {color}{message}'
    logging:
      enabled: true
      # Format used by the channel-specific logger.
      format: '&7[Staff] {player}: {message}'
    # Keep false to avoid sending staff chat to Discord.
    relay-to-discord: false

  # Local member channel example with distance and permission filters.
  member-local:
    permission: 'sir.channel.member.use'
    access:
      # This channel is only selected by its prefix or commands.
      default: false
      prefixes: [ "@" ]
      commands: [ "/memberlocal" ]
    audience:
      radius: 50
      permission: 'sir.channel.member.see'
      include-sender: true
    style:
      tag: '&8[&bMember Local&8]'
      prefix: '&6Member'
      colors:
        normal: true
        mini-message: false
        default: '&f'
      format: '{tag} {prefix} &7{player}&8: {color}{message}'

  # Trade channel example that inherits the global defaults from default-channel.
  trade:
    access:
      # This channel is only selected by its prefix or commands.
      default: false
      prefixes: [ "$" ]
      commands: [ "/tradechat", "/tc" ]
    style:
      tag: '&8[&2Trade&8]'
      hover:
        - '&7Trade offers and market chatter.'
```

## Creating a Global Channel

1. Add a new entry under `channels:` (e.g., `staff:`).
2. Configure optional fields:
   - `description`: Descriptive text for the channel.
   - `permission`: Permission required to send through the channel; `DEFAULT` means no special permission.
   - `group`: Require the sender to belong to a specific permission group.
   - `priority`: Higher values take precedence among otherwise equivalent channels. Permission-restricted channels sort before unrestricted ones, and grouped channels before ungrouped ones.
   - `access.default`: Set to `true` to make the channel eligible for ordinary chat when no prefix selects another channel.
   - `access.prefixes` / `access.commands`: Lists of message prefixes and commands that select the channel directly.
   - `audience.*`: Restrict who receives messages.
   - `style.*`: Set the label, colours, interactive text, and final message format.
3. Use `audience.radius: 0` for server-wide range. This is the shipped default; other audience filters still apply. A `global` override is supported for routing classification, but it does not remove audience filters and is not needed for ordinary global or local channels.
4. Save the file and reload with `/sir reload`.

## Adding Local Channels

Set a positive `audience.radius` to limit range. To share a parent’s settings, create a separate channel with `inherits`:

```yaml
channels:
  vip:
    permission: chat.vip
    access:
      default: true
    style:
      prefix: '&6VIP'
      format: '{prefix} {player}: {color}{message}'

  vip-local:
    inherits: vip
    permission: chat.vip.local
    access:
      default: false
      prefixes: [ "@" ]
      commands: [ "/viplocal" ]
      strip-prefix: true
    audience:
      radius: 50
      permission: chat.vip.local
    style:
      format: '[VIP-LOCAL] {prefix} {player}: {color}{message}'
```

- Players type `@Hello` or use `/viplocal Hello` to send through `vip-local`.
- `vip-local` inherits the parent’s style, including `style.prefix`, unless overridden.
- Sender permission and recipient permission are separate. Set `audience.permission` explicitly when reception must also be restricted.
- If `audience.radius` is omitted, the inherited radius is used.

## Access Controls & Quality-of-Life

- **Default access:** `access.default: true` makes a named channel a fallback candidate. If `access.default` is `false` and there are no prefixes or commands, players cannot select the channel directly.
- **Commands & prefixes:** `access.prefixes` accepts multiple prefixes; `access.commands` lists commands with their leading `/`, as in the shipped example. Both can select global or local channels.
- **Prefix removal:** `access.strip-prefix` defaults to `true` and removes the selected prefix and leading whitespace from the message. Set it to `false` to keep the prefix.
- **Membership:** Top-level `permission` and `group` control the sender’s access. Local channels with `access.default: false` also respect recipients’ channel toggles.

## Audience Filters

Audience filters are cumulative:

- **`audience.radius`** sets the maximum distance in blocks. `0` means no distance restriction; a positive value gives the channel local range.
- **`audience.same-world`** restricts recipients to the sender’s world when `true`; the default is `false`.
- **`audience.worlds`** lists allowed recipient world names. An empty list includes all worlds; an omitted list uses inherited settings, or all worlds if none are configured.
- **`audience.permission`** requires a recipient permission. Omitted permissions are unrestricted unless inherited; `DEFAULT` also means unrestricted.
- **`audience.group`** requires a recipient permission group. If no recipient group is configured or inherited, the channel’s top-level `group` is used.
- **`audience.include-sender`** defaults to `true`. The sender is added after recipient filtering so they receive their own formatted message. Set it to `false` to exclude them.

## Colour Governance & Formatting

- `style.colors.normal` toggles standard `&0`–`&f` colours in player messages.
- `style.colors.special` toggles formatting such as `&l`, `&o`, `&n`, `&m`, and `&k`.
- `style.colors.rgb` enables RGB or hex colours such as `{#C0C0C0}` when supported by the server.
- `style.colors.mini-message` allows MiniMessage tags in player messages.
- `style.colors.default` supplies `{color}`. If unset, `{color}` falls back to the sender’s chat colour.
- `style.tag`, `style.prefix`, and `style.suffix` supply `{tag}`, `{prefix}`, and `{suffix}` in the format. `{sir-prefix}` and `{sir-suffix}` are aliases for the channel prefix and suffix.
- `style.format` defines the final chat line. Common placeholders include `{player}`, `{message}`, `{tag}`, `{prefix}`, `{suffix}`, `{color}`, `{chat-color}`, `{color-start}`, and `{color-end}`. The last three refer to the sender’s chat colour and its start/end values.
- `style.hover` is a list of hover-text lines. `style.click.action` and `style.click.value` configure the click action and its input when interactive chat is supported.

The four colour permissions default to `false`. Channel text supports MiniMessage through Takion/PrismaticAPI, SIR tags, legacy colour codes, hex colours, and documented placeholders.

## Logging & Discord Relay

- **`logging.enabled`** enables the channel-specific logging format. When `false`, SIR uses the legacy/global chat logger behaviour; it does not disable logging.
- **`logging.format`** sets the channel-specific log line when `logging.enabled` is `true`. If no nonblank format is supplied, logging falls back to the configured simple logger format or the channel’s chat format.
- **`relay-to-discord`** sends the channel’s messages through the enabled Discord module when `true`. It defaults to `false` and is independent of radius/global delivery. Keep it `false` for staff/private channels.

## Cooldowns & Spam Control

Cooldowns and spam checks belong to the **Cooldowns** module, configured in `plugins/SIR/modules/Cooldowns/cooldowns.yml`. There is no per-channel `cooldown` block in `channels.yml`; `{time}` belongs to the cooldown warning message, not the channel format.

## Migrating from v1

Legacy v1 and hybrid files auto-migrate on load and are rewritten as `version: 2`. The migration moves `radius` and audience filters under `audience`, `color-options.*` under `style.colors.*`, `color` to `style.colors.default`, and `prefix`, `suffix`, `tag`, `hover`, and `format` under `style`. It converts `access.prefix` to `access.prefixes` and nested `local:` children to separate channels with `inherits`. Use the v2 names when editing; adding legacy keys to a v2 file triggers migration again.

## Troubleshooting

- **Players see the wrong format:** Check `permission`, `group`, `access.default`, and `priority` on the channels they can access. A named channel does not inherit `access.default: true` from `default-channel`.
- **Local prefixes not working:** Check `access.prefixes`, sender permissions, and `audience.radius`. Use `access.strip-prefix` to control whether the prefix stays visible.
- **Players cannot see a channel:** Check every `audience.*` filter and their channel toggles. A sender permission alone does not restrict recipients.
- **Hex colours or MiniMessage tags ignored:** Enable `style.colors.rgb` or `style.colors.mini-message`, respectively, on the channel or its inherited base.
