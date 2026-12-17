<p align="center">
  <img src="assets/logo.png" alt="SpecKeel logo: a galleon with SK on its sail" width="160">
</p>

<h1 align="center">SpecKeel plugin</h1>

<p align="center">Connect your coding agent to <a href="https://speckeel.trugraph.io">SpecKeel</a>: your project's specs, decisions and rules as reviewed records. You approve from your phone, and agents build only from what you approved.</p>

<p align="center">
  <a href="https://speckeel.trugraph.io/?from=readme-plugins#demo"><img src="assets/demo-poster.jpg" alt="Play the 55-second SpecKeel demo: an agent drafts spec cards, you approve them on your phone, and it builds what you approved" width="320"></a>
</p>

<p align="center"><a href="https://speckeel.trugraph.io/?from=readme-plugins#demo"><strong>▶ Watch the 55-second demo</strong></a></p>

This repository holds only the plugin manifests. It adds one thing to your agent: SpecKeel's remote MCP server at `https://speckeel.trugraph.io/mcp`. The first time the agent uses it, a SpecKeel page opens in your browser; sign in with GitHub, leave checked every project this agent may use, and tap **Allow**. Add or remove projects later from **Agent connections** in SpecKeel. There is nothing to install and no token to paste.

## Install

### Cursor (Grok Build)

[**Add SpecKeel to Cursor**](https://cursor.com/en/install-mcp?name=speckeel&config=eyJ1cmwiOiJodHRwczovL3NwZWNrZWVsLnRydWdyYXBoLmlvL21jcCJ9)

Or open this link on a machine with Cursor installed:

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=speckeel&config=eyJ1cmwiOiJodHRwczovL3NwZWNrZWVsLnRydWdyYXBoLmlvL21jcCJ9
```

Or add it by hand to `.cursor/mcp.json` (one project) or `~/.cursor/mcp.json` (all projects):

```json
{ "mcpServers": { "speckeel": { "url": "https://speckeel.trugraph.io/mcp" } } }
```

To try the plugin itself before it is in the marketplace, copy this repository to `~/.cursor/plugins/local/speckeel` and run **Developer: Reload Window**.

### Claude Code

```sh
/plugin marketplace add speckeel/speckeel-plugins
/plugin install speckeel@speckeel
```

Or without the plugin: `claude mcp add --transport http speckeel https://speckeel.trugraph.io/mcp`.

### Codex

```sh
codex plugin marketplace add speckeel/speckeel-plugins
```

Then install **SpecKeel** from the Plugins Directory.

### Claude on the web, phone and desktop

Settings, Connectors, **Add custom connector**, and paste `https://speckeel.trugraph.io/mcp`.

## What your agent gets

| Tool | What it does |
|---|---|
| `kb_briefing` | Start every task here: the workflow plus the approved records that fit the task |
| `kb_search`, `kb_get` | Find and read records |
| `kb_create`, `kb_update` | Draft records; the body must match its kind's schema |
| `kb_propose_change` | Propose a change to an approved record |
| `kb_submit` | Send a draft for human review |
| `kb_withdraw` | Take back your own draft, with a reason. It stays in the history as rejected. It is not deleted. |
| `kb_projects` | List the projects this connection may work in. When there is more than one, pass `project` on every other call. |
| `kb_link`, `kb_log`, `kb_record_run` | Link records, log work, report scenario test runs |

There is no approve tool. Approving, sending back and deciding are for people only, and the server enforces it.

## Files

| File | For |
|---|---|
| `plugin.json`, `mcp.json` | Agent Plugins format: Codex, Cursor and other agents that read it |
| `.cursor-plugin/plugin.json` | Cursor marketplace listing (name, logo) |
| `.claude-plugin/plugin.json`, `.mcp.json`, `.claude-plugin/marketplace.json` | Claude Code |
| `.agents/plugins/marketplace.json` | Codex marketplace |

## Links

- Docs: [speckeel.trugraph.io/docs](https://speckeel.trugraph.io/docs/)
- Security: [speckeel.trugraph.io/docs/security](https://speckeel.trugraph.io/docs/security/)
- Privacy: [speckeel.trugraph.io/docs/privacy](https://speckeel.trugraph.io/docs/privacy/)
- Issues: [github.com/speckeel/speckeel-plugins/issues](https://github.com/speckeel/speckeel-plugins/issues)

## License

The files in this repository are MIT licensed. SpecKeel itself is a hosted service with its own terms.
