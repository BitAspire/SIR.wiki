# 📑 Main Configuration (config.yml)
*This guide explains the core configuration options of SIR plugin.*

```yaml
########################
#   SIR by CroaBeast   #
# Depressed since 2004 #
########################

# 🔄 Updater Configuration
updater:
  # Controls the startup update notification
  # When true, sends a notification about available updates when the server starts
  # When false, no update checks will be performed at startup
  on-start: true

  # Controls update notifications for administrators
  # When true, sends update notifications to:
  # - Players with OP status
  # - Players with 'sir.admin.update' permission
  # When false, administrators won't receive update notifications
  send-op: true

# ⚙️ Core Plugin Options
options:
  # Language setting for plugin messages
  # Available options: 'en' (English)
  # More languages coming soon!
  lang: en

  # Console Output Formatting
  # Controls whether ANSI color codes are used in console output
  # Disable if you experience console formatting issues
  colored-console: true

  # Message Type Prefix Display
  # When true, shows the message type in console logs
  # Example outputs:
  # [CHAT] Hello World
  # [ACTION-BAR] Welcome!
  # [TITLE] Server Announcement
  # [BOSSBAR] Event Starting
  show-prefix: true

  # Permission System Override
  # Advanced permission control for OP players
  # false: Uses vanilla OP system (recommended)
  # true: Requires specific permissions even for OP players
  # Example: An OP player would need 'sir.admin.reload' to use /sir reload
  override-op: false

  # Mute System Priority
  # Controls the order of mute checks
  # true: SIR's mute system is checked before other plugins
  # false: Other plugins' mute systems take priority
  # Useful when using multiple mute systems
  check-mute: true

# 🎨 Message Formatting Values
values:
  # Prefix Key Configuration
  # Defines the trigger for the main plugin prefix
  # Default: '<P>'
  # Example: '<P> Welcome!' becomes ' &e&lSIR &8>&7 Welcome!'
  lang-prefix-key: '<P>'

  # Main Plugin Prefix
  # The prefix added when lang-prefix-key is detected
  # Default: ' &e&lSIR &8>&7'
  # Supports color codes and formatting
  lang-prefix: ' &e&lSIR &8>&7'

  # Center Text Marker
  # Used to center messages in chat
  # Place at the start of any message you want centered
  # Example: '<C>This will be centered'
  # Works in SIR configuration files and supported inputs
  center-prefix: '<C>'

  # Line Break Character
  # Used to create multi-line messages
  # Applications:
  # - Multiple chat lines in one config entry
  # - Title and subtitle separation
  # - Multiple lines in /print command
  # Example: 'Line 1<n>Line 2<n>Line 3'
  line-separator: '<n>'
```

## 📌 Important Notes

### 1. Updater System
- Keeps your plugin and configurations up to date
- Recommended to keep both options enabled
- Only notifies, doesn't automatically update

### 2. Permission System
- `override-op: false` maintains vanilla OP behavior
- `override-op: true` requires explicit permissions
- Useful for servers with complex permission structures

### 3. Console Output
- `colored-console` helps with readability
- `show-prefix` aids in debugging and monitoring
- Can be disabled if causing display issues

### 4. Message Formatting
- All prefix values are customizable
- Support for color codes and formatting
- Unicode characters are fully supported
- Center alignment available for chat messages

### 5. Mute System
- `check-mute` determines mute check priority
- Integrates with other mute plugins
- Helps prevent conflicts in moderation

### 6. Language Support
- Currently supports English
- More languages planned for future updates
- Community translations welcome

## 🔗 Useful Links
- [Unicode Character List](https://coolsymbol.com)
- [Color Code Guide](https://minecraft.fandom.com/wiki/Formatting_codes)
- [SIR Documentation](#)

## ⚠️ Best Practices
1. Keep updater enabled for security and feature updates
2. Test color codes in a test environment first
3. Back up your configuration before making changes
4. Use explicit permissions for better control
5. Monitor console output during configuration changes

Would you like me to expand on any of these sections or add more examples?