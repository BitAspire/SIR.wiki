# Summary

## Core Commands

1. **🔧 Main Commands**
   - `/sir` - Core plugin management
   - `/print` - Raw message broadcasting
   - `/announcer` - Announcement control

2. **💬 Chat Management**
   - **/chatview**
     - Local channel visibility
     - Individual toggle system
     - Channel-specific controls
   - **/msg & /reply**
     - Private messaging
     - Reply tracking
     - Sound notifications
     - Vanish compatibility

3. **🔇 Moderation Commands**
   - **/mute System**
     - Permanent mutes
     - Temporary mutes
     - Unmute management
     - Status checking
   - **/ignore System**
     - Channel-specific ignoring
     - Global ignore options
     - Player targeting

## Key Features Across All Commands

- **Advanced Configuration**
  - Detailed language files
  - Custom message formats
  - Placeholder support
  - Sound integration

- **Permission System**
  - Granular permissions
  - Command-specific controls
  - Module-dependent access
  - Role-based restrictions

- **Data Management**
  - UUID-based storage
  - Persistent configurations
  - Real-time updates
  - Auto-saving system

- **User Experience**
  - Tab completion
  - Command aliases
  - Intuitive syntax
  - Clear feedback

### File Structure Overview
```
commands/
├── announcer.yml      # Announcer command configuration
├── sir.yml           # Main plugin command settings
├── print.yml         # Print command configuration
├── commands.yml      # Core command settings
├── clear-chat.yml    # Clear chat command settings
├── msg-reply.yml     # Messaging system configuration
│
├── chat-view/        # ChatView command folder
│   ├── lang.yml     # Language configuration
│   └── data.yml     # Player data storage
│
├── ignore/           # Ignore system folder
│   ├── lang.yml     # Language configuration
│   └── data.yml     # Ignored players storage
│
└── mute/            # Mute system folder
    ├── lang.yml     # Language configuration
    └── data.yml     # Muted players storage
```

## Integration Features

- **Module Dependencies**
  - Channel system for ChatView
  - Announcer module for broadcasts
  - Mute integration with chat
  - Cross-command communication

- **Safety Features**
  - Permission verification
  - Input validation
  - Error handling
  - Anti-abuse measures

- **Performance**
  - Efficient data storage
  - Optimized command processing
  - Smart caching
  - Resource management

This command system provides a comprehensive suite of tools for server management, from basic communication to advanced moderation, while maintaining user-friendly interfaces and robust functionality.