# Markdown Support

This plugin supports basic Markdown rendering from AI responses. KOReader includes a built-in Lua Markdown parser.

## Table Support

For complex content, the AI may generate tables. However, the default Lua Markdown parser does not support tables.

To enable table rendering, the plugin can use the native [hoedown](https://github.com/hoedown/hoedown) parser on supported platforms (Kindle, Kobo, PC, and Mac — not Android).

Installing hoedown is optional and only needed if you want to view table content.

For installation instructions, visit the [hoedown4eink](https://github.com/boypt/hoedown4eink) project by @BOYPT and refer to its README.
