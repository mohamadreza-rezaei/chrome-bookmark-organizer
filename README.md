# Chrome Bookmark Organizer

Turn a Chrome bookmark inbox into a plan you can review. Keep your existing folder structure or preview a reorganization of the whole library. The skill asks for separate approval before creating folders and before moving bookmarks.

## What you need

- A client that supports Agent Skills or can load a `SKILL.md` file.
- Chrome and an MCP server connected to the Chrome profile you want to organize. Connect the extension before adding the endpoint to your client.
- For applying changes, a provider that can list folder children, create an empty folder, and move a bookmark by ID. The [stock Hangwin bridge](https://github.com/hangwin/mcp-chrome) supports bookmark search, addition, and deletion. It can provide a limited preview. The AI Lab Pro Chrome MCP overlay adds the three organizer operations.

## Install the skill

```bash
npx skills add https://github.com/mohamadreza-rezaei/chrome-bookmark-organizer --skill chrome-bookmark-organizer --global
```

Select your agents in the installer. To install manually, copy the [skill folder](chrome-bookmark-organizer/) to your user skills directory.

| Client | User skills directory |
| --- | --- |
| Codex | `~/.agents/skills/` |
| Grok Build | `~/.agents/skills/` |
| Anthropic Claude Code | `~/.claude/skills/` |

Other agents can load [SKILL.md](chrome-bookmark-organizer/SKILL.md) explicitly.

## Connect Chrome

These examples use Streamable HTTP at `http://127.0.0.1:12306/mcp`. Run the desktop app or CLI on the same machine as the Chrome bridge. Substitute your configured port if it differs.

### Codex

```bash
codex mcp add chrome-bookmarks --url http://127.0.0.1:12306/mcp
codex mcp list
```

[Codex MCP configuration](https://developers.openai.com/codex/mcp/)

### Grok Build

For Terminal UI:

```bash
grok mcp add --transport http chrome-bookmarks http://127.0.0.1:12306/mcp
grok mcp doctor chrome-bookmarks
```

For the desktop Agents Window, add this entry to the `mcpServers` object in your `mcp.json` through Customize. Keep any existing server entries.

```json
{
  "mcpServers": {
    "chrome-bookmarks": {
      "url": "http://127.0.0.1:12306/mcp"
    }
  }
}
```

[Grok Build Terminal UI](https://docs.grok.com/build/features/mcp-servers) · [Grok Build Agents Window](https://docs.grok.com/build/agents-window/mcp)

### Anthropic Claude Code and Claude.ai

For Claude Code on the Chrome machine:

```bash
claude mcp add --transport http --scope user chrome-bookmarks http://127.0.0.1:12306/mcp
claude mcp list
```

In Claude Code, use `/mcp` to check the connection. Claude.ai custom connectors run from Anthropic's servers and require a reachable remote MCP endpoint. Use local Claude Code for the loopback Chrome bridge and keep that browser endpoint private.

[Claude Code MCP setup](https://code.claude.com/docs/en/mcp) · [Claude.ai custom connectors](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp)

## Run a preview

> Dry-run Chrome bookmark organization for Bookmarks bar / Inbox using existing folders. Show the proposed destinations only.

Replace the example path with your inbox. For a full library review, ask for a reorganization preview. The skill reports proposed moves and unresolved links. A dry run performs read operations only.
