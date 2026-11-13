# Formatting Toolkit

SIR gives you fine-grained control over how text appears in chat, announcements, Discord, and private messages. This page summarises the tools available across the configuration files.

## Global Formatting Settings (`config.yml`)
- **Prefix management:**
  - `values.lang-prefix-key` triggers the main prefix anywhere it appears (default `<P>`).
  - `values.lang-prefix` is the formatted prefix injected into messages (default `' &e&lSIR &8»&7'`).
- **Centred text:** Prefix messages with `values.center-prefix` (default `<C>`) to centre them in chat; `values.center-width.chat` (default `154`) sets the width used.
- **Line breaks:** Use `values.line-separator` (default `<n>`) to create multi-line outputs, including titles and action bars.
- **Coloured console:** Toggle `options.colored-console` if your terminal supports ANSI colours.
- **Message type prefixing:** Enable `options.show-prefix` to see `[CHAT]`, `[ACTION-BAR]`, etc., in the console.

## Gradient & Rainbow Text
- `<G:2C08BA>text</G:028A97>` applies a gradient from the opening hex colour to the closing one.
- `<R:1>text</R>` cycles through rainbow colours; adjust the number to change the step.
- These tags work anywhere SIR parses messages: chat, announcements, MOTDs, join messages, and Discord outputs.

## Interactive Components
Many YAML entries accept hover and click actions:
- **Hover lists:** Supply an array of lines under `hover:` (e.g., channel definitions, mentions, tags).
- **Click actions:** Use `SUGGEST:`, `RUN:`, or `URL:` prefixes inside `click-action` or mention `click` fields.
- **Mentions:** Configure sender/receiver hover and sound feedback separately in `plugins/SIR/modules/Mentions/mentions.yml`.
- **Message lines:** Start a line with a channel tag such as `[action_bar]`, `[title:<seconds>] main<n>subtitle`, `[bossbar:<id>]`, `[json]`, `[webhook:<id>]`, `[tab_header]`, `[tab_footer]`, `[toast:<icon>:<style>]`, or `[brand]`.

## Sounds & Feedback
- Join, first-join, quit, and announcement entries can define a `sound:` value using vanilla sound keys.
- Mentions support distinct sounds for the sender and receiver.
- Discord messages can include embed colours to visually classify events.

## Tags & Emojis
- **Tags (`plugins/SIR/modules/Tags/tags.yml`):** Create display prefixes with hover descriptions. Attach permissions, priorities, and groups.
- **Emojis (`plugins/SIR/modules/Emojis/emojis.yml`):** Replace keys such as `:heart:` with coloured text or Unicode. Checks include regex matching, word boundaries, case sensitivity, and permission/group requirements.
- **PlaceholderAPI:** The expansions now use dashes: `%sir-tag_<id>%` and `%sir-emoji_<id>%` (formerly `sir_tag` and `sir_emoji`). Run `/sir migrate Placeholders` to rewrite old `sir_` placeholders in SIR's files, or `/sir migrate Placeholders --all` to scan every plugin folder. Changed files are backed up under `plugins/SIR/back-ups/`.

## Cooldowns & Feedback Messages
- Cooldowns reference `{time}` to communicate remaining wait time.
- Moderation modules provide `{player}`, `{type}`, `{message}` placeholders in log and notification formats.
- Mention messages can include `{prefix}`, `{sender}` and `{receiver}` for personalised notifications.

## Discord Embeds
Inside `plugins/SIR/modules/Discord/config.yml` you can:
- Set `default-server` and route each event through `channel-ids`.
- Set `embed.color` using named colours or hex values.
- Configure `author`, `thumbnail`, and `title` fields with placeholders like `{player}` and `{uuid}`.
- Toggle `timeStamp` to append the current time automatically.

## Boss Bars & Titles
- Announcements and other features that use Takion can trigger animated boss bars and layered titles. Use `[title]` lines with `<n>` separators, or `[bossbar:<id>]` with bars from `bossbars.yml`, and let the module handle delivery.

## Formatting Best Practices
1. **Validate colour codes:** Hex colours require braces (`{#C0C0C0}`) in chat formats; `&#FFFFFF` also works in announcements.
2. **Escape quotes where needed:** Use `"` inside strings defined with double quotes.
3. **Stay consistent:** Keep similar modules (e.g., join messages) aligned in style for a cohesive presentation.
4. **Test in-game:** Gradients and centred text can look different depending on font width—preview before finalising.

With these tools you can build memorable experiences, from immersive story events to polished server announcements—all without leaving YAML.
