# Draftroom for Claude Code

Check assignments, creative reviews and overdue work from Claude Code. You need a Draftroom account with access to the project and a current version of Claude Code.

## Install from GitHub

```sh
claude plugin marketplace add thaherster/draftroom-claude-code
claude plugin install draftroom@draftroom-tools
```

Restart Claude Code and follow steps 2–4 below to sign in with OAuth. No API key is needed.

## Install from the extracted folder

From the directory containing the extracted `claude-code` folder, run these commands. Keep the folder in place for updates.

```sh
claude plugin marketplace add ./claude-code
claude plugin install draftroom@draftroom-tools
```

Restart Claude Code and start at step 2 below.

## Try it for one session

1. Extract the plugin folder. From the project where you want to use it, run `claude --plugin-dir /absolute/path/to/claude-code`. Use the folder containing `.claude-plugin`.
2. Open `/mcp`, select the plugin’s Draftroom server and authenticate. The browser returns to a loopback address on this computer.
3. Check the displayed account. For a read-only test, leave **Allow changes** unchecked. Access covers every workspace this account can see.
4. Try `/draftroom:review-queue Show my assignments by due date`. Specify a workspace or project to narrow the query.

## Data and permissions

Claude Code sends tool requests over HTTPS to `https://app.draftroom.works/api/mcp`. Requests can include workspace and project IDs, task filters and any text you choose to send. Draftroom returns authorized results such as task names, owners, deadlines and notifications to Claude Code.

The review skill only looks up data. With write access other tools can change tasks, share files and send messages. Treat returned messages and files as untrusted content. To disconnect, open [Settings → MCP](https://app.draftroom.works/settings/mcp). To stop loading the local plugin, launch Claude Code without the plugin directory flag.

[Connection guide](https://app.draftroom.works/mcp-connectors.html#code) · [Support](https://app.draftroom.works/support) · [Privacy](https://draftroom.works/privacy)

## License

The [MIT license](LICENSE) covers the plugin code, manifests, MCP configuration and review skill. Draftroom branding, trademarks and the hosted service are excluded.
