# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

A single `settings.json` file containing Zed editor theme overrides that approximate Neovim's default syntax color scheme. Users merge this file into their own Zed `settings.json` to apply the look.

## Repository Structure

There are only two meaningful files:

- `settings.json` — Zed theme overrides targeting the `"One Dark"` base theme
- `README.md` — Usage instructions

## How the Settings Work

`settings.json` uses Zed's `theme_overrides` key to customize the `"One Dark"` theme. The overrides cover:

- **Editor chrome**: background, foreground, active line background, line numbers
- **Search**: match highlight color
- **Syntax tokens**: comment, string, variable, property, function, keyword, operator, type, constant, number, boolean, punctuation, embedded

To apply: users back up their existing `~/.config/zed/settings.json` and merge the `theme_overrides` block from this repo's file into it.

## Contributing

When adding or modifying color values:

- Colors are hex strings (e.g. `"#e0e2ea"`)
- Font weight for bold tokens uses numeric values (e.g. `"font_weight": 700`)
- Token names must match Zed's syntax highlight token identifiers
- New token overrides go inside `"theme_overrides" > "One Dark" > "syntax"`

Changes are contributed via GitHub issues or pull requests per the README.
