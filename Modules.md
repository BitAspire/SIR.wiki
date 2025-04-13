# 🧩 SIR Modules System

## 📚 Overview
Modules in SIR represent core functionalities that can be enabled or disabled independently. Each module handles specific aspects of server management, from chat moderation to welcome messages. The modular architecture allows server administrators to customize their setup by activating only the features they need.

## 🔧 Available Modules
SIR currently includes 13 modules divided into three categories:

### 🎮 Core Modules
1. **Join/Quit**: Handles entry/exit messages
2. **Announcements**: Manages automated server announcements
3. **MOTD**: Controls server list messages
4. **Advancements**: Customizes achievement notifications

### 💬 Chat Modules
5. **Channels**: Manages chat channels system
6. **Tags**: Custom chat tags and formatting
7. **Moderation**: Automated chat moderation
8. **Emojis**: Custom emoji support
9. **Cooldowns**: Anti-spam protection
10. **Mentions**: Player mention system

### 🔗 Integration Modules
11. **Discord**: DiscordSRV integration
12. **Login**: Authentication plugin support
13. **Vanish**: Vanish plugin integration

## ⚙️ Configuration (modules.yml)
```yaml
# Enable automatic updates for this configuration file
update: true

# Module activation settings
modules:
  # Core Modules
  join-quit: true      # Entry/exit message system
  announcements: true  # Automated announcements
  motd: true          # Server list message
  advancements: true  # Achievement notifications

  # Chat-related Modules
  chat:
    channels: true    # Chat channels system
    tags: true       # Custom chat tags
    moderation: true # Auto-moderation
    emojis: true     # Emoji support
    cooldowns: true  # Anti-spam
    mentions: true   # Mention system

  # Integration Modules
  hook:
    discord: true    # Discord integration
    login: true     # Auth plugin support
    vanish: true    # Vanish support
```

## 🔄 Dependency Check Messages
When attempting to enable integration modules without required plugins:
```
[SIR] Module can't be enabled since DiscordSRV isn't installed in the server.
[SIR] Module can't be enabled since AuthMe, UserLogin, NexAuth, nLogin or OpeNLogin aren't installed in the server.
[SIR] Module can't be enabled since SuperVanish, PremiumVanish, CMI or Essentials aren't installed in the server.
```

## 🖥️ Module Management Interface
Modules can be managed in two ways:

### 1. Configuration File
Edit `modules.yml` directly and reload the plugin with `/sir reload`

### 2. GUI Interface
Use `/sir modules` to access the visual module manager

<div align="center">
    <img src="https://i.imgur.com/chKPbhy.gif" alt="SIR Module Management Interface"> 
    <br> <em>The GUI provides an easy way to toggle modules without editing configuration files</em> 
</div>

#### Using the GUI:
1. Type `/sir modules` to open the interface
2. Click on module icons to toggle them on/off
3. Green dye indicates enabled modules
4. Red dye indicates disabled modules

## 🔗 Integration Module Requirements

### Discord Integration
- **Required Plugin**: DiscordSRV
- Module will automatically disable if DiscordSRV is not installed
- Compatible versions: All DiscordSRV versions
```yaml
hook:
  discord: true  # Will only activate if DiscordSRV is present
```

### Login System
- **Compatible Plugins** (requires one of):
  - UserLogin
  - AuthMe
  - NexAuth
  - nLogin
  - OpeNLogin
- Module will automatically disable if no compatible login plugin is detected
```yaml
hook:
  login: true  # Will only activate with a supported login plugin
```

### Vanish System
- **Compatible Plugins** (requires one of):
  - SuperVanish
  - PremiumVanish
  - CMI
  - Essentials
- Module will automatically disable if no compatible vanish plugin is detected
```yaml
hook:
  vanish: true  # Will only activate with a supported vanish plugin
```

## ⚠️ Important Notes
- Changes via GUI take effect immediately
- Some modules may have dependencies on others
- Disabling a module will stop all its functionalities
- New modules may be added in future updates
- Module states persist through server restarts
- Integration modules require specific plugins to function
- Attempting to enable integration modules without dependencies will:
  - Show warning messages in GUI
  - Keep module disabled
  - Log missing dependency in console
- When required plugins are removed during runtime:
  - Affected modules auto-disable
  - Warning messages are logged
  - Related features are suspended

## 🔄 Best Practices
1. Only enable modules you plan to use
2. Test module combinations in a test environment
3. Check dependencies before disabling modules
4. Use the GUI for quick testing
5. Use the configuration file for permanent changes

## 🎯 Coming Soon
- Additional modules
- Enhanced module interactions
- More configuration options
- Extended plugin integrations
