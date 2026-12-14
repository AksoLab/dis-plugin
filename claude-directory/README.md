# Dis — design skill for Claude

Dis is a design tool for you and your coding agents: an unlimited design canvas on your Mac that Claude edits live,
with auto layout, components, design tokens, motion, versions and comments.

This plugin adds the `dis-design` skill: a brief → direction → build → critique workflow for Dis, with lint and
screenshot checks, numeric rules for spacing, type, color and contrast, and checks against a generic "AI look".

## Requirements

- The Dis app (free, macOS 13+): https://disein.app/download
- Open Dis, then connect Claude in **Settings › Agents**. Dis adds its local MCP server to your agent config.

## Try

- "Design a pricing page for a note-taking app in Dis."
- "Address the open comments on this design."

## Data

The skill is instructions only. It runs no code and sends nothing anywhere. Claude's design work goes to the Dis app
on your own Mac through Dis's local MCP server. Privacy policy: https://disein.app/privacy

## Full plugin

The full plugin (skill plus MCP server config) is at the root of this repository:
https://github.com/AksoLab/dis-plugin

## License

MIT
