# Waveform plugins

Plugins that connect AI coding tools to [Waveform](https://getwaveform.com), which designs,
builds and hosts landing pages and sites.

| Client | Folder | Install |
|---|---|---|
| Claude Code | [`claude/`](claude/) | `claude plugin marketplace add naffis/waveform-plugins`, then `claude plugin install waveform@waveform` |

Each plugin connects to Waveform's MCP server (`https://getwaveform.com/mcp`) and signs in
with OAuth. This repository holds only the plugin packages; Waveform's app code is not here.

Privacy: https://getwaveform.com/privacy · Support: https://getwaveform.com/contact · License: MIT
