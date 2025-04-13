# 📚 SIR Modules Documentation

## 📋 Table of Contents
1. Core Modules
   - Join & Quit System
   - Announcements
   - MOTD
   - Advancements
2. Chat System Modules
   - Channel System
   - Tags
   - Moderation
   - Emojis
   - Cooldowns
   - Mentions
3. Integration Modules
   - Discord
   - Login
   - Vanish

## 📥 Join & Quit System
This module manages player join and quit messages, first join events, and related features.

### Files Structure:
```
modules/join_quit/
├── config.yml
└── messages.yml
```

### Configuration (config.yml)
```yaml
# Control vanilla Minecraft join/quit messages
default-messages:
  # Disable vanilla join message (recommended: true)
  disable-join: true
  # Disable vanilla quit message (recommended: true)
  disable-quit: true

# Anti-spam system for rapid join/quit actions
cooldown:
  # Delay between join messages (in ticks)
  join: 0
  # Delay between a join and quit message
  between: 0
  # Delay between quit messages
  quit: 0
```

### Messages Configuration (messages.yml)
```yaml
# First Join Settings
first-join:
  1: # You can use numbers or custom names as section IDs
    # Play sound when player first joins
    sound: ENTITY_PLAYER_LEVELUP
    # Messages visible to all players
    public:
      - '&8[&6NEW&8] &7Welcome &e{player} &7to the server for the first time!'
    # Initial invulnerability period (in seconds)
    invulnerable: 3
    # First join spawn location
    spawn:
      enabled: false
      world: world

# Regular Join Messages
join:
  1: # Default join format
    permission: DEFAULT
    sound: ENTITY_PLAYER_LEVELUP
    public:
      - '&8[&a+&8] &7Welcome &e{player} &7to the server!'
    invulnerable: 3
    spawn-location:
      enabled: false
      world: world
      coordinates: 0,80,0
      rotation: 0,-90
  
  2: # VIP join format
    permission: join.vip
    public:
      - '&8[&a+&8] &7Welcome &b&lVIP &e{player} &7to the server!'
    private:
      - '<R:1>Thanks for playing here :D</R>'
  
  3: # PRO join format
    permission: join.pro
    priority: 2
    public:
      - '&8[&a+&8] &7Welcome &d&lPRO &e{player} &7to the server!'
    private:
      - '[TITLE] <G:2C08BA>Hello PRO {PLAYER}</G:028A97><n><G:2C08BA>from world {WORLD}.</G:028A97>'

# Quit Messages
quit:
  1:
    public:
      - '&8[&c-&8] &e{player} &7has left the server.'
```

### Features:
1. **Message Control**
   - Disable vanilla join/quit messages
   - Custom formats based on permissions
   - Priority system for message selection

2. **Anti-Spam Protection**
   - Configurable cooldowns for join/quit messages
   - Prevents message spam during rapid join/quit actions

3. **First Join Special Features**
   - Unique first-time join messages
   - Custom sounds and effects
   - Initial invulnerability period
   - Spawn location setting

4. **Permission-based Messages**
   - Different formats for different groups
   - Priority system for multiple permissions
   - Support for permission groups

5. **Message Types Support**
   - Public announcements
   - Private messages
   - Title messages
   - Action bar messages
   - Sound effects

6. **Variables Support**
   - `{player}` - Player name
   - `{world}` - World name
   - All standard SIR variables

7. **Formatting Features**
   - Color codes support
   - Gradient colors
   - Rainbow text
   - Small caps
   - Unicode characters

## 📢 Announcements Module

This module manages automated server announcements and broadcasts with various message types and scheduling.

### Command
- `/announcer` - Main command for managing announcements
  - `/announcer list` - View all announcements
  - `/announcer reload` - Reload announcements configuration
  - Requires permission: `sir.announcer`

### Files Structure:
```
modules/announcements/
├── announces.yml
└── config.yml
```

#### Configuration (config.yml)
```yaml
# Time between announcements (in server ticks, 20 ticks = 1 second)
# Set to 0 to disable announcements
interval: 2400

# Announcement order
# true: Random selection
# false: Sequential order (recommended)
random: false
```

### Announcements Setup (announces.yml)
```yaml
announces:
  1: # Announcement ID (number or custom name)
    sound: ENTITY_PLAYER_LEVELUP
    lines:
      - '&7'
      - '<C>&aThis is a S.I.R announcement'
      - '<C>&7Disable announcements in&e modules.yml'
      - '&7'

  2:
    lines:
      - '[ACTION-BAR] &7Look, an action-bar S.I.R. announcement'
      - '[TITLE] {#321ABA}A S.I.R. title<n>&#869021A S.I.R. subtitle'
    commands:
      - 'say hi server this is a command'

  3:
    sound: ENTITY_PLAYER_BURP
    lines:
      - '&7'
      - '<C>&eThis is another S.I.R. announcement'
      - '<C>&7Disable announcements in&e modules.yml'
      - '&7'
```

### Features:
1. **Flexible Message Types**
   - Chat messages
   - Action bar announcements
   - Title/Subtitle combinations
   - Centered text support
   - Sound effects

2. **Command Integration**
   - Execute server commands with announcements
   - Multiple commands per announcement

3. **Scheduling Options**
   - Configurable intervals
   - Sequential or random order
   - Tick-based timing system

4. **Formatting Support**
   - Color codes
   - Gradient colors
   - Rainbow text
   - Unicode characters
   - Small caps

5. **Sound Effects**
   - Custom sounds per announcement
   - Multiple sound support

## 📋 MOTD Module

This module controls the server list appearance, including MOTD messages, player count, and server icons.

### Files Structure:
```
modules/motd/
├── config.yml
├── motds.yml
└── icons/
```

### Configuration (config.yml)
```yaml
# Player Count Display Configuration
max-players:
  # MAXIMUM: Shows online players + 1
  # CUSTOM: Uses custom count value
  # DEFAULT: Uses server.properties value
  type: DEFAULT
  count: 69420

# Server Icon Configuration
server-icon:
  # DISABLED: No custom icon
  # SINGLE: One specific icon
  # RANDOM: Random from folder
  # LIST: Sequential from folder
  usage: SINGLE
  image: server-icon.png

# MOTD Selection Mode
random-motds: false
```

### MOTD Messages (motds.yml)
```yaml
motds:
  first:
    1: '<R:1>Check out my server!</R>'
    2: '&7IP:&e play.my-server.com'
  
  custom-name:
    1: '               &7A Minecraft Server'
    2: '              &4Here is another line'
```

### Features:
1. **Dynamic Player Count**
   - Custom max player display
   - Automatic adjustment options
   - Flexible count configurations

2. **Server Icon Management**
   - Multiple icon support
   - Random rotation
   - Sequential display
   - Custom 64x64 PNG support

3. **MOTD Customization**
   - Multiple MOTD configurations
   - Random or sequential display
   - Two-line support
   - Full formatting support

4. **Formatting Options**
   - Color codes
   - Gradients
   - Rainbow text
   - Centered text
   - Unicode characters

## 🏆 Advancements Module

This module manages custom advancement notifications and rewards, including support for vanilla and datapack advancements.

### Files Structure:
```
modules/advancements/
├── config.yml
├── lang.yml
└── messages.yml
```

### Configuration (config.yml)
```yaml
# Worlds where advancement messages won't show
disabled-worlds:
  - custom_world

# Game modes that won't trigger advancement messages
disabled-modes:
  - SPECTATOR

# Specific advancements to ignore
# Supports datapack advancements
disabled-advs:
  - fusionmc:bastion_advancement_fix
  - vanillatweaks:classic_fishing_loot
  - vanillatweaks:double_shulker_shells
  - global:fusion_mc
  - vanillatweaks:wandering_trades
```

### Language Cache (lang.yml)
```yaml
# Automatically populated with server advancement data
minecraft:
  adventure:
    adventuring_time:
      path: type.challenge
      frame: challenge
      name: Adventuring Time
      description: Discover every biome
      item: DIAMOND_BOOTS
    arbalistic:
      path: type.challenge
      frame: challenge
      name: Arbalistic
      description: Kill five unique mobs with one crossbow shot
      item: CROSSBOW
```

### Message Configuration (messages.yml)
```yaml
type:
  # Regular advancement messages
  task:
    - ' &e{player}&7 has got the {low-type} <hover:"&7{description}">&a{adv}</text>'
    - '[cmd] minecraft:experience add {player} 100 points'

  # Goal advancement messages
  goal:
    - ' &e{player}&7 has reached the {type} <hover:"&7{description}">&b{adv}</text>'
    - '[cmd] minecraft:experience add {player} 500 points'

  # Challenge advancement messages
  challenge:
    - ' &e{player}&7 has finished the &d{cap-type}&7: <hover:"&7{description}">&5{adv}</text>'
    - '[cmd] minecraft:experience add {player} 1000 points'

  # Custom advancement messages
  custom:
    - ' &e{player} &7has made the {low-type} <hover:"&7{description}">&b{adv}</text>'
```

### Features:

1. **Advanced Filtering**
   - World-specific disabling
   - Gamemode-based filtering
   - Specific advancement blacklisting

2. **Message Types Support**
   - Task advancements
   - Goal advancements
   - Challenge advancements
   - Custom datapack advancements

3. **Automatic Language System**
   - Server advancement caching
   - Datapack integration
   - Multi-language support
   - Dynamic updates

4. **Reward System**
   - Command execution on completion
   - Experience rewards
   - Custom commands per type
   - Variable integration

5. **Formatting Features**
   - Hover descriptions
   - Color coding
   - Type-based formatting
   - Custom styling per advancement type

6. **Variables Support**
   - `{player}` - Player name
   - `{adv}` - Advancement name
   - `{description}` - Advancement description
   - `{type}` - Advancement type
   - `{low-type}` - Lowercase type
   - `{cap-type}` - Capitalized type

7. **Datapack Compatibility**
   - Vanilla advancement support
   - Custom datapack integration
   - Automatic recognition
   - Format preservation

## 💬 Channel System Module

A comprehensive chat channel management system supporting global and local channels with advanced formatting and permission controls.

### Command
- `/chatview` - Main command for managing chat channels
  - `/chatview toggle <channel>` - Toggle specific channel visibility
  - `/chatview list` - List available channels
  - Requires permission: `sir.chat.view`

### Files Structure:
```
modules/chat/
├── config.yml
└── channels.yml
```

### Main Configuration (config.yml)
```yaml
# Empty message control
allow-empty:
  enabled: false
  message: '<P> &cYou can not send an empty message.'

# Console logging format
simple-logger:
  enabled: false
  # You can use PlaceholderAPI, {PREFIX} and {SUFFIX}
  format: ' &7{player}: {message}'

# Chat event handling
# Enable for compatibility with:
# - InteractiveChat
# - Ignore chat command
# - Per Radius channel
# - Hover and Click events
# NOT recommended to enable unless needed
default-format: false
```

### Channels Configuration (channels.yml)
```yaml
# Default channel settings
# These settings are used ONLY when a value is missing in a custom channel
default-channel:
  enabled: true
  color-options:
    normal: false    # Regular color codes (&a, &b, etc)
    special: false   # Formatting codes (&l, &n, etc)
    rgb: false       # RGB colors (&#RRGGBB)
  radius: 0          # Chat radius (0 = global)
  cooldown:
    time: 5
    message: '<P> &cYou can not send another message in {time} seconds.'
  format: ' &7{player} &8: &7{message}'

# Complete example of all possible channel configurations
example-channel:
  permission: custom.permission
  priority: 3
  group: CUSTOM_GROUP
  global: true
  radius: 0
  worlds:
    - defaultWorldLoL
    - example-world
  prefix: "&a&l USER &7"
  suffix: " &8&l• &7"
  color: "{#c0c0c0}"
  color-options:
    normal: true
    special: true
    rgb: true
  click-action: "SUGGEST:/msg {player} hello"
  hover:
    - "Click here to contact this player"
  format: "{prefix} {player} {suffix}: {color}{message}"
  # Local channel section - Creates a local variant of this channel
  local:
    permission: custom.permission.local  # Optional - inherits from parent
    global: false  # Must be false for local channels
    radius: 50     # Chat radius for local messages
    worlds:        # Optional - inherits from parent
      - world
      - world_nether
    access:        # Required for local channels
      prefix: "@"  # Chat prefix for local messages
      commands:    # Commands for local chat
        - /local
        - /l
    format: "[LOCAL] {prefix} {player}: {message}"  # Optional - inherits from parent/default

# Active channels configuration
channels:
  default:
    format: '&7 {player}&8: {#C0C0C0}{message}'
    # Missing values will use default-channel settings
  
  vip:
    permission: chat.vip
    prefix: '&e&l VIP'
    color-options:
      normal: true
    # Format not defined - will use default-channel format
  
  staff-local:
    global: false  # Local channel configuration
    permission: chat.staff
    priority: 100
    prefix: '&c&l STAFF'
    color-options:
      normal: true
      special: true
      rgb: true
    format: '[STAFF] {prefix} &7{player}&8: #FF9999{message}'
    access:        # Required for local channels
      prefix: "@"  # Prefix for local messages
      commands:    # Commands for accessing local chat
        - /stafflocal
        - /sl
```

### Features:

1. **Channel Types**
   - **Global Channels**
     - Server-wide communication
     - Customizable formatting
     - Permission-based access
   - **Local Channels**
     - Radius-based chat
     - Command and prefix triggers
     - World-specific settings

2. **Permission System**
   - Channel-specific permissions
   - Group integration
   - Priority system
   - Bypass permissions
   - Inheritance system

3. **Formatting Options**
   - Custom prefixes/suffixes
   - RGB color support
   - Gradient colors
   - Click events
   - Hover messages
   - Multiple format types

4. **Channel Control**
   - World restrictions
   - Radius limitations
   - Command integration
   - Custom access methods
   - Cooldown system

5. **Inheritance System**
   1. Channel looks for specific value in its configuration
   2. If not found, checks parent channel (for local variants)
   3. If still not found or is global channel, uses default-channel value
   4. If default-channel doesn't define it, uses plugin's defaults

6. **Local Channel Requirements**
   - Must set `global: false`
   - Must include `access` section with:
     - `prefix`: Chat trigger
     - `commands`: Command triggers
   - Optional custom radius
   - Inherits parent/default values

7. **Variables Support**
   - `{player}` - Player name
   - `{prefix}` - Channel prefix
   - `{suffix}` - Channel suffix
   - `{message}` - Player message
   - `{color}` - Channel color
   - PlaceholderAPI support

8. **Interactive Features**
   - Clickable messages
   - Hover text
   - Command execution
   - Suggestion commands
   - URL links

9. **Console Integration**
   - Custom console format
   - Simplified logging
   - Debug options
   - Command logging

10. **Anti-Spam Features**
    - Message cooldowns
    - Empty message control
    - Format validation
    - Permission checks

This module provides a complete chat management solution with flexible configuration options and powerful features for both global and local communication needs.

## 🏷️ Tags Module

The Tags module allows for custom chat tags with permissions, priorities, and group support.

### Files Structure:
```
modules/chat/
└── tags.yml
```

### Configuration (tags.yml)
```yaml
tags:
  custom-tag:
    tag: "[I'M GOD]"
    permission: "tag.god"
    priority: 20
    group: vip
    description:
      - "This tag can only be obtained having VIP"
      - "Buy one in walmart.com"
```

### Features:

1. **Tag Configuration**
   - Custom tag text
   - Permission-based access
   - Priority system
   - Group integration
   - Multi-line descriptions

2. **Inheritance System**
   - Priority-based selection
   - Permission checks
   - Group validation
   - Default fallbacks

## 📢 Cooldowns Module

Controls message timing and spam prevention in chat channels.

### Files Structure:
```
modules/chat/
└── cooldowns.yml
```

### Configuration (cooldowns.yml)
```yaml
cooldowns:
  default:
    permission: DEFAULT
    priority: 0
    # Anti-spam system
    check:
      enabled: false
      count: 5           # Messages allowed
      time-limit: 10     # Time window (seconds)
      commands:          # Actions when limit reached
        - "kick {player}"
    time: 5             # Cooldown between messages
    messages:
      - '<P> &cYou can not send another message in {time} seconds.'
```

### Features:

1. **Cooldown Control**
   - Time between messages
   - Permission-based settings
   - Priority system
   - Custom messages

2. **Anti-Spam Protection**
   - Message count limits
   - Time window controls
   - Automated actions
   - Command execution

## 😀 Emojis Module

Manages custom chat emojis and replacement system.

### Files Structure:
```
modules/chat/
└── emojis.yml
```

### Configuration (emojis.yml)
```yaml
emojis:
  1:
    key: ':admin:'
    checks:
      is-regex: false     # Regex pattern matching
      is-word: false      # Word-only matching
      case-sensitive: false
    value: '&5owo'
  
  2:
    key: ':heart:'
    value: '&c<3'
```

### Features:

1. **Emoji Configuration**
   - Custom triggers
   - Replacement text
   - Color support
   - Unicode support

2. **Matching Options**
   - Regex support
   - Word-only matching
   - Case sensitivity
   - Pattern matching

# 💫 Mentions Module

Handles player mentions in chat with custom formatting and notifications.

### Files Structure:
```
modules/chat/
└── mentions.yml
```

### Configuration (mentions.yml)
```yaml
mentions:
  default:
    permission: DEFAULT
    prefix: '@'
    click: 'RUN:/msg {sender} hi buddy'
    hover:
      - '&7Sender: &e{sender}'
      - '<R:1>Click to send a message</R>'
    sound:
      sender: ''
      receiver: ENTITY_PLAYER_LEVELUP
    messages:
      sender: []
      receiver:
        - '[title:3] &bHi, {receiver}!<n>&7{sender} mentions you'
        - '[action-bar] &eReply to your friend!'
    value: '&b{prefix}{receiver}'
```

### Features:

1. **Mention System**
   - Custom prefix triggers
   - Permission control
   - Interactive features
   - Sound notifications

2. **Message Types**
   - Chat messages
   - Action bars
   - Titles/Subtitles
   - Sound effects

3. **Interactive Elements**
   - Click actions
   - Hover text
   - Command suggestions
   - Custom formatting

## 🛡️ Moderation Module

A comprehensive chat moderation system with multiple filters and controls.

### Files Structure:
```
modules/chat/
└── moderation.yml
```

### Configuration (moderation.yml)
```yaml
options:
  # Display names for violation types
  lang-names:
    swearing: "Swearing"
    caps: "Caps"
    Links: "Links"
    format: "Format"

  # Violation logging configuration
  log-violations:
    enabled: true
    format: '<p> &7{player} incurs &e{type}&7 violation here: &f"{message}"'

  # Staff notification system
  notify-staff:
    enabled: true
    permission: sir.moderation.staff.notify

modules:
  # Anti-Swearing System
  swearing:
    enabled: true
    control: BLOCK  # BLOCK or REPLACE
    banned-words:
      - "bad-word1"
      - "bad-word2"
      - "[regex] (?i)f(.[^ ]*)?ck"  # Regex support
    replace-options:
      type: CHARACTER  # WORD or CHARACTER
      order: true
      replacements:
        - '*'
        - '#'
    warnings: "<p> &7Please avoid swearing in the chat."
    actions:
      maximum-violations: 3
      commands:
        - "mute {player} Swearing"
      messages:
        - "<p> &cYou've been blocked to chat for swearing."
    bypass: sir.moderation.bypass.swearing

  # Caps Lock Control
  caps:
    enabled: true
    control: BLOCK  # BLOCK or REPLACE
    warnings: "<p> &7Please avoid using multiple caps."
    maximum-caps: 10
    actions:
      maximum-violations: 5
      commands:
        - "mute {player} Caps"
      messages:
        - "<p> &cYou've been blocked to chat for caps."
    bypass: sir.moderation.bypass.caps

  # Link Control System
  links:
    enabled: false
    control: BLOCK  # BLOCK or REPLACE
    allowed-links:
      - "example.com"
      - "another-safe-site.com"
    replace-options:
      type: CHARACTER
      order: true
      replacements:
        - '*'
        - '#'
    warnings: "<p> &7Please avoid using links in chat."
    actions:
      maximum-violations: 3
      commands:
        - "mute {player} Links"
      messages:
        - "<p> &cYou've been blocked to chat for links."
    bypass: sir.moderation.bypass.links

  # Message Format Control
  format:
    enabled: false
    capitalize: true
    characters:
      prefix: ''
      suffix: '.'
    bypass: sir.moderation.bypass.format
```

### Features:

1. **Anti-Swearing System**
   - Word blacklist
   - Regex support
   - Replace or block options
   - Custom replacements

2. **Caps Control**
   - Maximum caps limit
   - Replace or block options
   - Percentage-based detection
   - Custom warnings

3. **Link Control**
   - Whitelist domains
   - Replace or block options
   - Custom replacements
   - URL detection

4. **Format Control**
   - Auto-capitalization
   - Prefix/suffix enforcement
   - Custom formatting rules
   - Message structure

5. **Violation Management**
   - Warning system
   - Maximum violation limits
   - Automated punishments
   - Staff notifications

6. **Bypass System**
   - Permission-based bypasses
   - Module-specific permissions
   - Staff notifications
   - Logging controls

7. **Replacement Options**
   - Character-by-character
   - Whole word
   - Custom replacements
   - Order preservation

8. **Action System**
   - Custom commands
   - Warning messages
   - Automated mutes
   - Violation tracking

9. **Staff Features**
   - Violation notifications
   - Detailed logging
   - Custom log format
   - Permission-based access

## 🎮 Discord Integration Module

Connects Minecraft chat and events with Discord channels through DiscordSRV.

### Files Structure:
```
modules/hook/
└── discord.yml
```

### Configuration (discord.yml)
```yaml
# Default DiscordSRV server ID
# If not set, uses DiscordSRV's default configuration
default-server: SERVER_ID

# Channel mappings for different message types
ids:
  first-join:
    - CHANNEL_ID
    - OTHER_SERVER_ID:CHANNEL_ID
  join:
    - CHANNEL_ID
    - OTHER_SERVER_ID:CHANNEL_ID
  quit:
    - CHANNEL_ID
    - OTHER_SERVER_ID:CHANNEL_ID
  global-chat:
    - CHANNEL_ID
    - OTHER_SERVER_ID:CHANNEL_ID
  advances:
    - CHANNEL_ID
    - OTHER_SERVER_ID:CHANNEL_ID

# Message format configuration for each event type
channels:
  first-join:
    text: ''  # Empty for embed-only
    embed:
      color: YELLOW
      author:
        name: 'Made by CroaBeast'
        url: 'https://www.spigotmc.org/resources/96378/'
        iconURL: 'https://crafatar.com/avatars/{UUID}'
      thumbnail: 'https://crafatar.com/avatars/{UUID}'
      title:
        text: 'S.I.R. - Chat Plugin'
        url: ''
      description: ':bell: `{player} has join the server for the first time`'
      timeStamp: true

  join:
    text: ''
    embed:
      color: GREEN
      author:
        name: 'Made by CroaBeast'
        url: 'https://www.spigotmc.org/resources/96378/'
        iconURL: 'https://crafatar.com/avatars/{UUID}'
      thumbnail: 'https://crafatar.com/avatars/{UUID}'
      title: 'S.I.R. - Chat Plugin'
      description: ':white_check_mark: `{player} has join the server`:bangbang:'
      timeStamp: true

  quit:
    text: ':x: `{player} has left the server` :broken_heart:'
    embed:
      color: RED
      author:
        name: ''
        url: ''
        iconURL: ''
      thumbnail: ''
      title: ''
      description: ''
      timeStamp: true

  global-chat:
    text: '**{prefix}** {player} `{suffix}` :white_small_square: {message}'

  advances:
    text: '**{player}** has complete the {low-type}: **{adv}**'
```

### Features:

1. **Multi-Server Support**
   - Multiple Discord servers
   - Channel-specific routing
   - Custom server IDs
   - Cross-server communication

2. **Event Broadcasting**
   - First joins
   - Regular joins/quits
   - Global chat
   - Advancements
   - Custom events

3. **Message Formatting**
   - Embed support
   - Plain text options
   - Rich formatting
   - Custom colors
   - Timestamps

4. **Variable Support**
   - Player information
   - UUID integration
   - Prefix/Suffix
   - Custom placeholders

5. **Customization Options**
   - Per-event formatting
   - Channel-specific settings
   - Embed customization
   - Icon/Thumbnail support

## 🔒 Login Module

### Files Structure:
```
modules/hook/
└── login.yml
```

### Configuration (login.yml)
```yaml
# If a login plugin is installed, this file will be activated.
# Compatible login plugins: [ AuthMe, UserLogin, nLogin, OpeNLogin, NexAuth ]
update: true

# Enabling this will teleport the player before log-in/register if
# a message group has a "spawn:" section.
# Disabling it will teleport AFTER the player log-in/register.
spawn-before: true
```

## 🎭 Vanish Module

### Files Structure:
```
modules/hook/
└── vanish.yml
```

### Configuration (vanish.yml)
```yaml
# If a vanish plugin is installed, this section will be activated.
# Compatible vanish plugins: [ CMI, EssentialsX, SuperVanish, etc ]
update: true

# This option will allow vanished players to chat (or not) when enabled.
# This feature is EXPERIMENTAL, so errors might occur using this feature
# along with other chat-related modules.
chat-key:
  enabled: false
  # The key to check in the chat message.
  key: '?'
  # If the key is a regex one.
  regex: false
  # If not regex, will check if the key is a prefix or suffix.
  # Default: PREFIX
  place: PREFIX
  # The message to send when players are not allowed to chat.
  # Disable these messages setting it like this: []
  not-allowed: '<P> &cYou are not allowed to chat when you are vanished.'
```

## Module Overview

### Summary of Modules

1. **🏆 Advancements Module**
   - Custom advancement notifications
   - Reward system
   - Type-based formatting
   - World & gamemode filtering

2. **Join & Quit Messages**
  - Custom join/quit messages
  - First join handling
  - Multi-format support
  - Conditional messages

3. **Announcements System**
  - Scheduled announcements
  - Random message selection
  - Multi-format support
  - Conditional broadcasting

4. **MOTD System**
  - Dynamic server listings
  - Custom MOTD formats
  - Player count customization
  - Multi-line support

5. **💬 Chat System Core Modules**
   - **Channel System**
     - Global and local channels
     - Advanced formatting
     - Permission controls
     - Inheritance system
   - **Tags Module**
     - Custom chat tags
     - Priority system
     - Group integration
   - **Cooldowns Module**
     - Anti-spam protection
     - Time-based controls
   - **Emojis Module**
     - Custom emoji support
     - Pattern matching
   - **Mentions Module**
     - Interactive mentions
     - Sound notifications
     - Custom formatting

6. **🛡️ Moderation Module**
   - Anti-swearing system
   - Caps control
   - Link filtering
   - Format enforcement
   - Violation management

7. **🔌 Integration Modules**
   - **Discord Integration**
     - Multi-server support
     - Rich embed formatting
     - Event broadcasting
   - **Login Module**
     - Multi-plugin support
     - Spawn management
     - Authentication control
   - **Vanish Module**
     - Plugin compatibility
     - Chat control for vanished players
     - Experimental features

### Key Features Across All Modules

- **Extensive Customization**
  - Every module is highly configurable
  - Support for custom formats and messages
  - Flexible permission system

- **Plugin Integration**
  - Compatible with major plugins
  - Expandable framework
  - Seamless interactions

- **Performance Optimized**
  - Efficient event handling
  - Smart caching systems
  - Minimal resource usage

- **Developer Friendly**
  - Clear configuration structure
  - Consistent formatting
  - Detailed documentation

### File Structure Overview
```
modules/
├── advancements/
│   ├── config.yml
│   ├── lang.yml
│   └── messages.yml
├── announcements/
│   ├── config.yml
│   └── messages.yml
├── chat/
│   ├── channels.yml
│   ├── tags.yml
│   ├── cooldowns.yml
│   ├── emojis.yml
│   ├── mentions.yml
│   └── moderation.yml
├── hook/
│   ├── discord.yml
│   ├── login.yml
│   └── vanish.yml
├── join-quit/
│   ├── config.yml
│   └── messages.yml
└── motd/
    ├── icons/ #Save your icons here
    ├── config.yml
    └── messages.yml
```

This modular system provides a comprehensive solution for server chat management, from basic message formatting to advanced moderation tools, while maintaining flexibility and ease of use for both administrators and developers.