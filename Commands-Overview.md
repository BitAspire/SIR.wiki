## 📚 Overview
Commands in S.I.R. represent core functionalities that can be enabled or disabled independently. Some commands require other commands or specific modules to function. All commands can be toggled through the `commands.yml` file or via the `/sir commands` menu interface.

## 🔧 Available Commands
S.I.R. currently includes 12 core commands divided into four categories:

### 🛠️ Administrative Commands
1. **sir**: Core administration command
   - Requires: None
   - Manages plugin settings and modules

2. **print**: Advanced message broadcasting
   - Requires: None
   - Aliases: rawmsg, rm
   - Supports multiple formats

3. **announcer**: Announcement management
   - Requires: Announcements module
   - Controls automated messages

### 💬 Chat Management
4. **chatview**: Channel visibility control
   - Requires: Channels module
   - Manages chat channel access

5. **ignore**: Player ignoring system
   - Requires: None
   - Aliases: ig
   - Controls message filtering

6. **clearchat**: Chat clearing utility
   - Requires: None
   - Aliases: cc
   - Manages chat visibility

### 📨 Messaging System
7. **msg**: Private messaging
   - Requires: None
   - Aliases: m, message, tell
   - Enables player communication

8. **reply**: Quick response system
   - Requires: msg command
   - Aliases: r
   - Streamlines conversations

### 🔇 Moderation Commands
9. **mute**: Player muting system
   - Requires: None
   - Base command for mute operations

10. **tempmute**: Temporary muting
    - Requires: mute command
    - Time-based restrictions

11. **unmute**: Mute removal
    - Requires: mute command
    - Reverses mute status

12. **checkmute**: Mute status checker
    - Requires: mute command
    - Verifies mute information

## ⚙️ Configuration (commands.yml)
```yaml
commands:
  sir:
    permissions:
      main: sir.admin
      subcommands:
        - modules
        - about
        - reload
        - help
        - commands
        - support
  print:
    override-existing: true
    enabled: true
    aliases: [ rawmsg, rm ]
    permissions:
      main: sir.print
      subcommands:
        - targets
        - chat
        - action-bar;action_bar
        - title
        - webhook
  announcer:
    permissions:
      main: sir.announcer
      subcommands:
        - preview
        - help
  chatview:
    permissions:
      main: sir.chatview
  ignore:
    override-existing: true
    enabled: true
    aliases: [ ig ]
    permissions:
      main: sir.ignore
  clearchat:
    override-existing: true
    enabled: true
    aliases: [ cc ]
    permissions:
      main: sir.clearchat
  msg:
    override-existing: true
    enabled: true
    aliases: [ m, message, tell ]
    permissions:
      main: sir.message
  reply:
    parent: msg # Do not edit this
    aliases: [ r ]
    permissions:
      main: sir.reply
  mute:
    override-existing: true
    enabled: true
    permissions:
      main: sir.mute.perm
  tempmute:
    parent: mute # Do not edit this
    permissions:
      main: sir.mute.temp
  unmute:
    parent: mute # Do not edit this
    permissions:
      main: sir.unmute
  checkmute:
    parent: mute # Do not edit this
    permissions:
      main: sir.checkmute

update: true

lang:
  no-permission: '<P> You do not have the permission &c{perm} &7to use this.'
  wrong-arg: '<P> The argument &c{arg} &7is invalid or does not exist.'
```

## 🔤 Language System
The command system includes built-in error messages that can be customized:

```yaml
lang:
  # Shown when a player lacks the required permission
  no-permission: '<P> You do not have the permission &c{perm} &7to use this.'
  
  # Shown when an invalid argument is provided
  wrong-arg: '<P> The argument &c{arg} &7is invalid or does not exist.'
```

### Variables:
- `{perm}`: Displays the missing permission
- `{arg}`: Shows the invalid argument provided

These messages are global and apply to all commands in the system, ensuring consistent error reporting across the plugin.

## 🎯 Command Dependencies
Some commands require specific conditions to function:

1. **Module Dependencies**
   - `announcer`: Requires Announcements module
   - `chatview`: Requires Channels module

2. **Command Dependencies**
   - `reply`: Requires msg command
   - `tempmute`: Requires mute command
   - `unmute`: Requires mute command
   - `checkmute`: Requires mute command

## 🖥️ Command Management Interface
Commands can be managed in two ways:

### 1. Configuration File
Edit `commands.yml` directly and reload the plugin with `/sir reload`

### 2. GUI Interface
Use `/sir commands` to access the visual command manager

![ezgif-7927cdef8f04c1](https://github.com/user-attachments/assets/e5664125-10d4-4ff9-9f82-e9ad0cbef127)

_The GUI provides an easy way to toggle commands without editing configuration files_

## ⚠️ Important Notes
- Changes via GUI take effect immediately
- Some commands depend on others or specific modules
- Disabling a parent command disables its dependent commands
- Commands can override existing server commands when configured
- All commands support permission-based access control
- Command states persist through server restarts

## 🔄 Best Practices
1. Only enable commands you plan to use
2. Check dependencies before disabling commands
3. Use the GUI for quick testing
4. Use the configuration file for permanent changes
5. Maintain proper permission setup

## 🎯 Coming Soon
- Additional commands
- Enhanced command interactions
- More configuration options
- Extended module integrations