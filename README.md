# Muse AI in Your IDE: MCP and Local Gateway Setup

**[Full step-by-step guides with downloads → musetopup.shop/api](https://musetopup.shop/api)** · [Local gateway (DeskBridge / Muse Local Gateway) docs](https://musetopup.shop/gateway)

There is no official Muse API key for individual plans, so developers who want Muse inside Cursor or Claude Code use community bridges. This repo maps the two routes that actually work, with copy-paste configuration for each. Read the security section before you run any of it: every option here moves traffic between your IDE, a local process, and your own Muse account, and the trust boundary is yours to manage.

## Route A: Local gateway over MCP (Cursor / Claude Code)

A local gateway process runs on your machine and exposes Muse to your IDE as an MCP server. Your IDE talks to `127.0.0.1`; the gateway talks to Muse using your signed-in session. Nothing needs a public port.

1. Download a gateway build and its setup guide from the [gateway page](https://musetopup.shop/gateway) (DeskBridge for Windows, or the cross-platform Muse Local Gateway).
2. Start the gateway and note its local URL and key (default `http://127.0.0.1:18610`).
3. Add the MCP server to your IDE config — see [`mcp-config.example.json`](mcp-config.example.json):

```json
{
  "mcpServers": {
    "muse-local-gateway": {
      "command": "node",
      "args": [
        "/path/to/muse-local-gateway/dist/index.js"
      ],
      "env": {
        "MUSE_GATEWAY_URL": "http://127.0.0.1:18610",
        "MUSE_GATEWAY_KEY": "replace-with-your-local-key"
      }
    }
  }
}
```

4. Restart the IDE, confirm the `muse-local-gateway` tools appear, and run a trivial prompt before pointing it at a real repo.

Cursor reads MCP servers from its settings JSON; Claude Code reads them from its MCP configuration. The server block is the same in both — only the file it lives in differs.

## Route B: Web-session bridge (Magpie / useapi style)

Bridge tools drive your existing muse.ai web session from code — useful for image/video generation pipelines and n8n workflows rather than interactive coding. The [Dev Tools page](https://musetopup.shop/api) documents both families side by side, including image/video generation, narrated-short pipelines, and multi-account failover. Key facts before you choose:

| | Local gateway (Route A) | Web-session bridge (Route B) |
|---|---|---|
| Best for | IDE coding, local files, shell | Media generation, automation, n8n |
| Runs where | Your machine | Your machine or a small server |
| Account used | Your Muse plan | Your Muse plan |
| Token source | Your plan allowance | Your plan allowance |
| Public exposure | None if bound to localhost | Depends on deployment — lock it down |

Both routes consume your personal plan's token allowance. They are not developer API keys and there is no separate developer billing; a heavy agent loop in Cursor burns the same weekly budget as the same loop in the app. Run the numbers first with the [token calculator](https://musetopup.shop/#calculator).

## Security checklist

- Bind every bridge/gateway to `127.0.0.1` or a private tailnet address. Never expose the admin or bridge port to the public internet.
- Treat the gateway key like a password: local config only, never committed to a repo. The example config in this repo uses a placeholder for exactly this reason.
- Use a dedicated Muse account for automation if you run unattended loops, so a runaway agent cannot drain the account you work in.
- Read the security doc for whichever tool you pick — both gateway projects document what they do and do not protect, and the [gateway page](https://musetopup.shop/gateway) mirrors those notes.

## Troubleshooting

- **IDE shows no MCP tools**: the config file path is wrong for your IDE version, or the gateway process is not running. Check the gateway URL in a browser first.
- **401 / key rejected**: the key in your IDE config does not match the gateway's current key; regenerate and update both sides.
- **Works, then stops mid-task**: you have likely hit your weekly allowance. Check usage in the Muse app; see the [weekly-limit guide](https://musetopup.shop/resources) for options.
- **Slow first response**: web-session bridges pay a session warm-up cost; local gateways do not.

## Related

- [205 free Muse video prompts + 68 agent skills](https://musetopup.shop/resources)
- [Token cost calculator](https://musetopup.shop/#calculator)

This is an independent community resource maintained by MuseTopUp, not affiliated with, endorsed by, or sponsored by Meta. The bridge and gateway projects referenced are community tools (MIT / Apache-2.0); review their licences and security notes before use.
