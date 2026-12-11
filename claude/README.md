# Waveform for Claude Code

Create, revise, download and publish Waveform landing pages and sites from Claude Code.

The plugin adds:

- the `waveform` MCP server (`https://getwaveform.com/mcp`), signed in with OAuth;
- a `waveform` skill that tells Claude how to create, follow, revise, download and publish
  pages with Waveform's own tools.

There are no hooks, scripts or background agents.

## Install

```sh
claude plugin marketplace add naffis/waveform-plugins
claude plugin install waveform@waveform
```

Or try it for one session from a clone of this repository: `claude --plugin-dir ./claude`.

## Sign in

In Claude Code, run `/mcp`, choose `plugin:waveform:waveform` and **Authenticate** (or run
`claude mcp login plugin:waveform:waveform` in a terminal). Your browser opens Waveform's
consent page, which connects the workspace active in your Waveform studio session (switch
workspace in the studio first). Review the access requested and approve it. Signing in never starts paid work.
Claude Code keeps the tokens in its own credential store.

Then ask, for example: "Use Waveform to make a landing page for my bike repair shop in
Leeds. Show me the designs. Don't publish yet."

## Docs

- Connect a client and sign in: https://getwaveform.com/docs/agent-clients
- First page in a few calls: https://getwaveform.com/docs/agent-quickstart
- Every MCP tool and its input: https://getwaveform.com/mcp-reference

## Notes

- Generation uses your workspace's credits. Publishing happens only when you ask for it.
- To use an API key instead of OAuth, see the Claude Code section of
  https://getwaveform.com/docs/agent-clients.
- Privacy: https://getwaveform.com/privacy · Support: https://getwaveform.com/contact
