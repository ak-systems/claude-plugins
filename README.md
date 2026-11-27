# ak.farm plugins for Claude

A plugin marketplace for the Claude apps and Claude Code.

**Add it:** Claude (web or Desktop) > Customize > Plugins > Add > Add marketplace > Add from a repository > `ak-systems/claude-plugins`.
In Claude Code: `claude plugin marketplace add ak-systems/claude-plugins`, then `claude plugin install ak-farm-connectors@ak-farm`.

## ak-farm-connectors

| Connector | URL | What it gives Claude |
|---|---|---|
| ak-sessions | https://mcp.ak.farm/claude | list, create (from presets), start and stop claude.ak.farm sessions |
| ak-memory | https://mcp.ak.farm/memory | the shared memory |
| pleading-paper | https://mcp.ak.farm/pleading-paper | cases and documents |
| ak-ci | https://mcp.ak.farm/ci | read-only CI: why a build failed, logs, tests, deploys, Pulumi plans |
| ak-finance | https://mcp.ak.farm/finance | finance.ak.farm: documents, facts, scenarios and the simulator (read; writes ask first) |

These URLs are not secrets. `mcp.ak.farm` answers only Anthropic's servers, and each connector needs its own sign-in, which only the owner can give.
To sign in: open claude.ak.farm > Settings > Connected apps on the home network, click "Allow a new connection for 10 minutes", then connect each one and approve.
