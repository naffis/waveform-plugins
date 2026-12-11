# Waveform for Cursor

Create, revise, download and publish Waveform landing pages and sites from Cursor.

The plugin adds:

- the `waveform` MCP server (`https://getwaveform.com/mcp`), signed in with OAuth;
- a `waveform` skill that tells Cursor's agent how to create, follow, revise, download and
  publish pages with Waveform's own tools.

There are no hooks, rules, scripts or background agents.

## Install

Open this link to add the server to Cursor:

[Add Waveform to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=waveform&config=eyJ1cmwiOiJodHRwczovL2dldHdhdmVmb3JtLmNvbS9tY3AiLCJhdXRoIjp7IkNMSUVOVF9JRCI6IndhdmVmb3JtLWN1cnNvciJ9fQ==)

Or copy `mcp.json` from this folder into `~/.cursor/mcp.json` (every project) or
`.cursor/mcp.json` (one project). To add the skill too, copy `skills/waveform` into
`~/.cursor/skills/` or the project's `.cursor/skills/`.

## Sign in

In Cursor Settings → MCP, click **Connect** next to `waveform`. Your browser opens Waveform's
consent page, which connects the workspace active in your Waveform studio session (switch
workspace in the studio first). Review the access requested and approve it. Signing in never starts
paid work. Cursor keeps the tokens in its own credential store.

The `auth.CLIENT_ID` value `waveform-cursor` tells Waveform this is Cursor. It is not a
secret.

Then ask, for example: "Use Waveform to make a landing page for my bike repair shop in
Leeds. Show me the designs. Don't publish yet."

## Docs

- Connect a client and sign in: https://getwaveform.com/docs/agent-clients
- First page in a few calls: https://getwaveform.com/docs/agent-quickstart
- Every MCP tool and its input: https://getwaveform.com/mcp-reference

## Notes

- Generation uses your workspace's credits. Publishing happens only when you ask for it.
- To use an API key instead of OAuth, see the Cursor section of
  https://getwaveform.com/docs/agent-clients.
- Privacy: https://getwaveform.com/privacy · Support: https://getwaveform.com/contact
