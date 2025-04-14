## 📋 Table of Contents
1. Administrative Commands
   - /sir (Core Management)
   - /print (Message Broadcasting)
   - /announcer (Announcement Control)

2. Chat Management Commands
   - /chatview (Channel Control)
   - /ignore (Player Filtering)
   - /clearchat (Chat Cleanup)

3. Messaging System
   - /msg (Private Messages)
   - /reply (Quick Responses)

4. Moderation Suite
   - /mute (Permanent Muting)
   - /tempmute (Temporary Muting)
   - /unmute (Mute Removal)
   - /checkmute (Mute Status)

## 🔍 Command Categories

### 🛠️ Administrative Commands
Core commands for managing the plugin and server communication:
- Server management
- Message broadcasting
- Announcement control

### 💬 Chat Management
Commands for controlling chat behavior and visibility:
- Channel management
- Player filtering
- Chat cleanup

### 📨 Messaging System
Private communication tools:
- Direct messaging
- Reply system
- Message history

### 🔇 Moderation Suite
Chat moderation and punishment system:
- Mute management
- Temporary restrictions
- Status checking

## 🛠️ /sir Command

The main administrative command for S.I.R., providing core management functionality and plugin control.

### Files Structure:
```
commands/
└── sir.yml
```

### Configuration (sir.yml)
```yaml
lang:
  # Main help menu configuration for all SIR commands
  # Shows when using /sir help or when no arguments are provided
  # {version} placeholder shows the current plugin version
  help:
    - '&7'
    - ' &6>> &e&lSIR &7v {version}'
    # Core plugin management command
    - '  &7 &b/sir&7: The main command of the plugin.'
    # Message broadcasting utility command
    - '  &7 &b/print&7: Prints a raw message to a target.'
    # Announcement system management command
    - '  &7 &b/announcer&7: Manage announcements task.'
    - '&7'

  # Support message with Discord server link
  # Shown when using /sir support
  # {link} placeholder contains the Discord invite URL
  support: '<P> Enter our Discord server: &b{link}'

  # Reload confirmation message
  # Displayed after successful plugin reload
  # {time} shows the reload duration in milliseconds
  # Used to verify the reload was successful and track performance
  reload: '<P> All data was reloaded successfully in {time} ms.'
```

### Features:

1. **Core Management**
   - Command cannot be disabled
   - Base permission: `sir.admin`
   - Primary plugin administration tool

2. **Subcommands**
   - `/sir modules` - Module management GUI
   - `/sir commands` - Command management GUI
   - `/sir reload` - Reload configuration
   - `/sir about` - Plugin information
   - `/sir help` - Command help
   - `/sir support` - Get support link

3. **GUI Management**
   - Visual module toggling
   - Command state control
   - Version requirement: 1.14+
   - Fallback to file configuration

4. **System Information**
   - Server software details
   - Java version display
   - Developer information
   - Version tracking

5. **Reload System**
   - Complete configuration reload
   - Module state refresh
   - Command registration update
   - Performance timing

6. **Variables Support**
   - `{version}` - Plugin version
   - `{time}` - Reload duration
   - `{link}` - Support server link

7. **Permission Structure**
   ```
   sir.admin
   ├── sir.admin.modules
   ├── sir.admin.commands
   ├── sir.admin.reload
   ├── sir.admin.about
   ├── sir.admin.help
   └── sir.admin.support
   ```

8. **Console Support**
   - Full console command access
   - GUI restrictions for console
   - Alternative configuration options

## 📢 /print Command

Advanced message broadcasting command with multiple formats and target selection options.

### Files Structure:
```
commands/
└── print.yml
```

### Configuration (print.yml)
```yaml
lang:
  help:
    # Main command help menu, displayed when using /print without arguments
    # Shows all available subcommands and their basic usage
    main:
      - '&7'
      - ' &6>> &ePrint Help Menu'
      - '  &7- &b/print&7: Shows this help menu.'
      - '  &7- &b/print targets&7: Shows the targets info.'
      - '  &7- &b/print action-bar&7: Help for Action Bar.'
      - '  &7- &b/print chat&7: Help for Chat messages.'
      - '  &7- &b/print TITLE&7: Help for titles messages.'
      - '&7'

    # Detailed information about target selection options
    # Explains all available target selectors and their formats
    targets:
      - '&7'
      - ' &6>> &ePrint Targets Info'
      - '  &7- &b<player>&7: Selects one player'
      - '  &7- &b@a&7: Selects all online players'
      - '  &7-&b world:myWorld&7: Selects all players in a valid and existing world'
      - '  &7-&b perm:my.perm&7: Selects all players that has that permission'
      - '  &7-&b group:myGroup&7: Selects all players in a perms group (Only with Vault)'
      - '&7'

    # Usage instructions for the action bar subcommand
    # Format: /print action-bar <target> <message>
    action-bar: '<P> Usage: &b/print action-bar <target> <my message>'

    # Usage instructions for the chat message subcommand
    # Format: /print chat <target> <type:default|centered|mixed> <message>
    chat: '<P> Usage: &b/print chat <target> <type> <my message>'

    # Usage instructions for the title subcommand
    # Format: /print title <target> <fade-in,stay,fade-out> <message>
    title: '<P> Usage: &b/print title <target> <times> <my message>'

  # Error message when trying to send an empty or null message
  empty-message: '<P> &cYou can not send an empty message.'

  # Feedback messages for target selection results
  reminder:
    # Shown when no valid targets are found or when target selector is invalid
    empty: '<P> This target or group of targets is/are invalid or empty.'
    # Success message after sending the message, {TARGET} shows recipient(s)
    success: '<P> The message was send correctly to {TARGET}!'
```

### Features:

1. **Target Selection System**
   - Individual player targeting
   - All players selector (`@a`)
   - World-based targeting
   - Permission-based selection
   - Group-based selection (Vault)

2. **Message Types**
   - Regular chat messages
   - Action bar notifications
   - Title messages
   - Centered text support

3. **Formatting Support**
   - Color codes
   - Custom tags
   - Emojis integration
   - Center alignment

4. **Title Controls**
   - Custom timing settings
   - Default timing option
   - Fade in/out control
   - Duration adjustment

5. **Permission Structure**
   ```
   sir.print
   ├── sir.print.targets
   ├── sir.print.chat
   ├── sir.print.action-bar
   └── sir.print.title
   ```

6. **Module Integration**
   - Tags module support
   - Emojis module support
   - Channel system
   - Vault compatibility

7. **Chat Formatting Modes**
   - Default alignment
   - Centered text
   - Mixed formatting
   - Multi-line support

8. **Console Support**
   - Full command access
   - Target confirmation
   - Success notifications
   - Error handling

## 📢 /announcer Command

Part of the Announcements module, this command manages and previews automated server announcements.

+ ⚠️ **Module Requirement**
+ This command requires the Announcements module to be enabled.
+ If the module is disabled, the command will not function.

### Files Structure:
```
commands/
└── announcer.yml
```

### Configuration (announcer.yml)
```yaml
lang:
  # Main help menu for the Announcer command
  # Displays all available subcommands and their usage
  # Shown when using /announcer help or with invalid arguments
  help:
    - '&7'                                                  # Empty line for spacing
    - ' &6>> &eAnnouncer command Help'                     # Header with command name
    - '  &7- &b/announcer [help]&7: Shows this help menu.' # Base command usage
    - '  &7- &b/announcer preview <ID>&7:'                 # Preview subcommand
    - '    &7Shows a preview of an announcement.'          # Preview description
    - '&7'                                                 # Empty line for spacing

  # Error message shown when an invalid announcement ID is provided
  # Displayed when:
  # - The announcement ID doesn't exist in announces.yml
  # - No announcement ID is provided with preview command
  # - The announcement ID format is invalid
  # References the announces.yml file where announcements are configured
  select: '<P> Please select a valid announce from&a announces.yml'
```

### Features:

1. **Command Structure**
   - Base permission: `sir.announcer`
   - Requires Announcements module
   - In-game only preview system

2. **Subcommands**
   - `/announcer help` - Display command usage
   - `/announcer preview <ID>` - Test announcements

3. **Preview System**
   - Individual announcement testing
   - Real-time formatting
   - Sound effect testing
   - Command execution simulation

4. **Module Integration**
   - Direct access to announcement configurations
   - Permission checking
   - World filtering
   - Vanish detection

5. **Dynamic Tab Completion**
   - Available announcement IDs
   - Command suggestions
   - Permission-based filtering

6. **Safety Features**
   - Console restriction for previews
   - Validity checking
   - Module state verification
   - Error handling

7. **Formatting Support**
   - Color codes
   - Placeholders
   - Center alignment
   - Multi-line messages

8. **Permission Structure**
   ```
   sir.announcer
   ├── sir.announcer.help
   └── sir.announcer.preview
   ```

### Integration with Announcements Module:
- Direct access to announcement configurations
- Real-time message testing
- Sound and command execution
- World and permission filtering
- Vanish-aware system

## 👁️ /chatview Command

Command to toggle visibility of local chat channels for individual players.

+ ⚠️ **Module Requirement**
+ This command requires the Channels module to be enabled.
+ The command will not function if the Channels module is disabled.
+ Additionally, this command only works with local channels, not global ones.

### Files Structure:
```
commands/chat_view/
├── lang.yml
└── data.yml
```

### Configuration (chat_view/lang.yml)
```yaml
lang:
  # Help message for the ChatView command
  # Shown when:
  # - No arguments are provided
  # - Invalid arguments are used
  # - Player lacks permissions
  # Format explanation:
  # <local format name> - Name of chat channel to toggle
  help: "<P> &7Correct usage: &b/chat-view &3<local format name>"

  # Visibility toggle confirmation messages
  # {channel} placeholder shows the affected chat channel name
  
  # Success message when enabling channel visibility
  # Displayed when:
  # - Channel is successfully unhidden
  # - Player gains access to previously hidden channel
  'true': "<P> &7The messages of the channel &e{channel}&7 are&a visible&7."

  # Success message when disabling channel visibility
  # Displayed when:
  # - Channel is successfully hidden
  # - Player removes access to a visible channel
  'false': "<P> &7The messages of the channel &e{channel}&7 are&c not visible&7."
```

### Features:

1. **Channel Visibility Control**
   - Toggle local chat channels
   - Per-player settings
   - Persistent configuration
   - Real-time updates

2. **Permission System**
   - Base permission: `sir.chatview`
   - Channel-specific permissions
   - Local channel restrictions
   - Permission inheritance

3. **Data Management**
   - UUID-based storage
   - Persistent preferences
   - Auto-loading system
   - Save on change

4. **Channel Integration**
   - Local channel detection
   - Global channel filtering
   - Channel type verification
   - Format preservation

5. **User Interface**
   - Dynamic tab completion
   - Status feedback
   - Channel validation
   - Error handling

6. **Safety Features**
   - Console restriction
   - Permission verification
   - Channel existence check
   - Invalid input handling

7. **Module Dependencies**
   - Requires Channels module
   - Integrates with chat system
   - User data management
   - Channel format handling

8. **Technical Details**
   ```
   Storage Format (data.yml):
   UUID: [
     "channel1",
     "channel2",
     ...
   ]
   ```

### Integration with Chat System:
- Direct access to channel configurations
- Real-time visibility updates
- Permission-based filtering
- Channel type detection
- Data persistence handling

## 🚫 /ignore Command

A command to manage player message filtering, allowing users to ignore specific players or all players in chat and private messages.

### Files Structure:
```
commands/ignore/
├── lang.yml
└── data.yml
```

### Configuration (ignore/lang.yml)
```yaml
lang:
  # Complete command help menu
  # Shows all available options and syntax for the ignore command
  help:
    - '&7'
    - ' &6>> &eIgnore command Help'
    - '  &7- &b/ignore <player> [-chat]&7: Ignores/un-ignores the messages of the player.'
    - '    &7 The -chat argument indicates that you want to ignore chat messages only.'
    - '&7'

  # Error message when no player is specified in the command
  # Shown when using /ignore without any arguments
  need-player: '<P> &cYou need a player to use this command.'

  # Prevention message when trying to ignore yourself
  # This is a safety measure to prevent self-isolation
  not-yourself: '<P> &cYou can not ignore yourself.'

  # Error message for invalid or offline player targets
  # {target} placeholder shows the invalid player name
  not-player: '<P> &cThe player {target} does not exist.'

  # Notification when trying to message someone who is ignoring you
  # {type} shows either "Chat" or "Private Messages" based on context
  ignoring: '<P> &7This player is ignoring you in &e{type}&7.'

  # Success messages for different ignore scenarios
  success:
    # When successfully ignoring a specific player
    # {target} = player name, {type} = ignore type (chat/messages)
    player: '<P> &7You are now ignoring &a{target}&7 in &e{type}&7.'

    # When enabling ignore-all mode
    # {type} indicates which communication type is being ignored
    all: '<P> &7You are now ignoring all players in &e{type}&7.'

  # Messages shown when removing players from ignore list
  remove:
    # When un-ignoring a specific player
    # {target} = player name, {type} = ignore type
    player: '<P> &7You are now&c not&7 ignoring &a{target}&7 in &e{type}&7.'

    # When disabling ignore-all mode
    # {type} shows which communication type is no longer ignored
    all: '<P> &7You are now&c not&7 ignoring all players in &e{type}&7.'

  # Channel type definitions for message formatting
  channels:
    # Used when ignoring public chat messages
    chat: 'Chat'
    # Used when ignoring private messages (/msg, /tell, etc.)
    msg: 'Private Messages'
```

### Features:

1. **Ignore Types**
   - Chat messages
   - Private messages
   - Individual players
   - All players (`@a`)

2. **Data Management**
   - UUID-based storage
   - Per-player settings
   - Channel-specific ignoring
   - Persistent configuration

3. **Command Syntax**
   ```
   /ignore <player|@a> [-chat]
   ```
   - `player`: Target player to ignore
   - `@a`: Ignore all players
   - `-chat`: Optional flag for chat-only ignore

4. **Permission System**
   ```
   sir.ignore
   ```
   - Console restricted
   - In-game only command
   - Permission-based access

5. **Toggle System**
   - Individual player toggling
   - Global ignore toggling
   - Channel-specific toggles
   - State persistence

6. **Storage Format**
   ```yaml
   UUID:
     chat: [list of ignored UUIDs for chat]
     msg: [list of ignored UUIDs for messages]
     ignoreAllChat: true/false
     ignoreAllMsg: true/false
   ```

7. **Integration Features**
   - Chat system integration
   - Private message filtering
   - Vanish compatibility
   - Command feedback

8. **Safety Features**
   - Self-ignore prevention
   - Invalid player handling
   - Console restriction
   - Data validation

### Technical Details:
- Data is stored per-player using UUIDs
- Separate tracking for chat and private messages
- Automatic data saving on changes
- Memory-efficient storage

## 🧹 /clearchat Command

A utility command to clear chat messages for all players or specific players.

### Files Structure:
```
commands/
└── clear-chat.yml
```

### Configuration (clear-chat.yml)
```yaml
lang:
  # Detailed help menu showing all command options and usage
  # Displayed when using /clearchat without arguments
  help:
    - '&7'
    - ' &6>> &eClearChat command Help'
    - '  &7- &b/clearchat&7: Shows this help menu.'
    - '  &7- &b/clearchat <@a/player>&7: Clears the chat to all or one player.'
    - '&7'

  # Error message when specified player is not found
  # {target} shows the invalid player name that was attempted
  not-player: '<P> &cThe player {target} does not exist.'

  # Success messages for different clearing scenarios
  success:
    # Confirmation message when clearing chat for all players
    all: "<P> The chat was cleared for all players."
    
    # Confirmation message when clearing chat for a specific player
    # {player} shows the name of the player whose chat was cleared
    player: "<P> The chat was cleared for &e{player}&7."
```

### Features:

1. **Clear Options**
   - All players (`@a`)
   - Individual player targeting
   - 200 lines of clearing
   - Console support

2. **Command Syntax**
   ```
   /clearchat <@a|player>
   ```
   - `@a`: Clear for all players
   - `player`: Clear for specific player

3. **Permission System**
   ```
   sir.clearchat
   ```
   - Base command permission
   - Allows both global and targeted clearing

4. **Aliases**
   - `/cc`
   - `/clearchat`

5. **Target Selection**
   - Online player validation
   - All players selector
   - Invalid target handling
   - Case-insensitive matching

6. **Safety Features**
   - Player existence check
   - Permission verification
   - Command feedback
   - Error handling

7. **Technical Details**
   - Sends 200 empty messages
   - Direct player message clearing
   - No chat history storage
   - Immediate execution

8. **Integration**
   - Tab completion support
   - Message formatting
   - Player name suggestions
   - Console command support

### Usage Examples:
```
/clearchat @a       # Clears chat for everyone
/clearchat Player1  # Clears chat for Player1 only
/cc @a             # Alternative syntax for global clear
```

## 💬 Private Messaging Commands

Commands for private player-to-player communication with reply functionality.

### Files Structure:
```
commands/
└── msg-reply.yml
```

### Configuration (msg-reply.yml)
```yaml
lang:
  # Error shown when muted players attempt to send messages
  # Prevents muted players from bypassing chat restrictions
  is-muted: '<P> &cYou are muted, and not allowed to send private messages.'

  # Error for empty message attempts
  # Prevents sending blank or whitespace-only messages
  empty-message: '<P> &cYou can not send an empty message.'

  # Error when no target player is specified
  # Shown when using /msg without a player name
  need-player: '<P> &cYou need a player to use this command.'

  # Error for invalid/offline player targets
  # {target} shows the invalid player name attempted
  not-player: '<P> &cThe player {target} does not exist.'

  # Error when using /reply without previous conversation
  # Requires a prior /msg command to work
  not-replied: '<P> &cYou did not send a message to a player before.'

  # Prevention of self-messaging
  # Stops players from messaging themselves
  not-yourself: '<P> &cYou can not send a message to yourself.'

  # Format for message sender's view
  for-sender:
    # How the message appears to the sender
    # {receiver} = recipient's name, {message} = sent text
    message: ' &eME &8> &6{receiver}&7: &f{message}'
    # Sound played when sending a message
    # Set to '' to disable the sound
    sound: ENTITY_PLAYER_LEVELUP

  # Format for message receiver's view
  for-receiver:
    # How the message appears to the recipient
    # {sender} = sender's name, {message} = received text
    message: ' &6{sender} &8> &eME&7: &f{message}'
    # Sound played when receiving a message
    # Set to '' to disable the sound
    sound: ENTITY_PLAYER_LEVELUP

  # Console message formatting
  console-formatting:
    # Display name for console in messages
    name: '&cConsole'
    # Format for console log entries
    # {sender}, {receiver}, {message} placeholders
    format: ' &6{sender} &8> &e{receiver}&7: &f{message}'

  # Vanished player messaging settings
  vanish-messages:
    # Whether to allow messaging vanished players
    enabled: false
    # Error shown when attempting to message vanished players
    message: '<P> &cYou can not send a message to a vanished player.'
```

### Features:

1. **Message Commands**
   - `/msg <player> <message>` - Send private message
   - `/reply <message>` - Reply to last message
   - Aliases: `/tell`, `/w`, `/r`

2. **Permission Structure**
   ```
   sir.msg
   sir.reply
   ```

3. **Conversation Tracking**
   - Last message memory
   - Reply target tracking
   - Cross-console support
   - Session persistence

4. **Sound System**
   - Configurable sounds
   - Sender notification
   - Receiver notification
   - Disable option

5. **Security Features**
   - Mute integration
   - Self-message prevention
   - Empty message blocking
   - Vanish compatibility

6. **Format Customization**
   - Sender view
   - Receiver view
   - Console format
   - Color support

7. **Console Integration**
   - Console messaging
   - Custom console name
   - Console-to-player
   - Player-to-console

8. **Technical Details**
   - Async chat support
   - Reply memory system
   - Sound effect handling
   - Message formatting

# 🔇 Mute Commands
*Last updated: 2025-04-14 03:33:59 by CroaBeast*

A suite of commands for managing player mutes and chat restrictions.

### Files Structure:
```
commands/mute/
├── lang.yml
└── data.yml
```

### Configuration (mute/lang.yml)
```yaml
lang:
  # Command usage instructions for all mute-related commands
  help:
    # Usage for permanent mute command
    perm: "<P> &7Correct usage: &b/mute &3<player> <reason>"
    # Usage for temporary mute command with time parameter
    temp: "<P> &7Correct usage: &b/tempmute &3<player> <time> <reason>"
    # Usage for unmute command
    unmute: "<P> &7Correct usage: &b/unmute &3<player> <reason>"
    # Usage for mute status check command
    check: "<P> &7Correct usage: &b/checkmute &3<player>"

  # Default values for mute operations
  default:
    # Default admin name when not specified
    admin: "Unknown"
    # Default reason for mute actions
    mute-reason: "Not following server rules."
    # Default reason for unmute actions
    unmute-reason: "Time ended."

  # Messages for already muted players
  is-muted:
    # Message for permanently muted players
    # {target}, {admin}, {reason} placeholders
    perm: "&e&lMUTE &8> &b{target} is already muted permanently by &c{admin}&7 due to {reason}."
    # Message for temporarily muted players
    # Additional {time} placeholder shows remaining time
    temp: "&e&lMUTE &8> &b{target} is already muted by &c{admin}&7 due to {reason}. Time left: {time}"
    # Message when trying to unmute a non-muted player
    unmute: "&e&lMUTE &8> &b{target} is not muted yet."

  # Time unit display configuration
  time:
    seconds: "second(s)"
    minutes: "minute(s)"
    hours: "hour(s)"
    days: "day(s)"
    weeks: "week(s)"
    months: "month(s)"
    years: "year(s)"

  # Mute action notification messages
  action:
    # Permanent mute notification
    perm: "&e&lMUTE &8> &b{target}&7 was muted permanently by &c{admin}&7 due to &b{reason}&7."
    # Temporary mute notification with duration
    temp: "&e&lMUTE &8> &b{target}&7 was muted for &3{time}&7 by &c{admin}&7 due to &b{reason}&7."
    # Unmute notification
    unmute: "&e&lMUTE &8> &b{player}&7 was unmuted by &c{admin}&7 due to &b{reason}&7."
  
  # Mute status check message format
  check:
    - "&e&lMUTE &8> {player} is muted for &3{time}&7 by &c{admin}&7 due to &b{reason}&7."
```

### Features:

1. **Command Set**
   - `/mute <player> [reason]` - Permanent mute
   - `/tempmute <player> <time> [reason]` - Temporary mute
   - `/unmute <player> [reason]` - Remove mute
   - `/checkmute <player>` - Check mute status

2. **Time Format Support**
   - s - Seconds
   - m - Minutes
   - h - Hours
   - d - Days
   - w - Weeks
   - M - Months
   - y - Years

3. **Permission Structure**
   ```
   sir.mute
   sir.tempmute
   sir.unmute
   sir.checkmute
   ```

4. **Data Storage**
   - UUID-based tracking
   - Expiration timestamps
   - Admin tracking
   - Reason logging

5. **Mute Types**
   - Permanent mutes
   - Timed mutes
   - Auto-expiring mutes
   - Manual unmutes

6. **Time Management**
   - Task scheduling
   - Auto-unmute system
   - Time parsing
   - Duration formatting

7. **Integration Features**
   - Chat system blocking
   - Private message blocking
   - Command blocking
   - Notification system

8. **Technical Features**
   - Task ID tracking
   - Time conversion
   - Data persistence
   - Auto-save system

### Example Usage:
```
/mute Player1 Breaking chat rules
/tempmute Player2 1h Spam
/tempmute Player3 7d Excessive swearing
/unmute Player1 Apologized
/checkmute Player2
```
