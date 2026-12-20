# Chrome Bookmark Organizer

An Agent Skill for triaging a Chrome bookmark inbox and previewing a full bookmark reorganization. Folder creation and movement each require their own approval.

## Install

With the Agent Skills installer:

```bash
npx skills add https://github.com/mohamadreza-rezaei/chrome-bookmark-organizer --skill chrome-bookmark-organizer --global
```

Select your agents in the installer. To install manually, copy the `chrome-bookmark-organizer` folder into your client's user-level skills directory. Codex and Grok Build use `~/.agents/skills`. Claude Code uses `~/.claude/skills`. See [Grok Build skill directories](https://docs.grok.com/build/agents-window/skills). Clients without automatic skill discovery can load `SKILL.md` explicitly.

## Connect Chrome

Register your local Chrome MCP URL with each client using Streamable HTTP. For example, with the default Hangwin bridge:

```bash
codex mcp add chrome-bookmarks --url http://127.0.0.1:12306/mcp
claude mcp add --transport http --scope user chrome-bookmarks http://127.0.0.1:12306/mcp
```

The stock Hangwin tools provide bookmark search, addition and deletion. Applying moves requires a provider that exposes tree inspection, folder creation and native move. The skill checks the connected tool set and stops before unsupported writes.

Try: “Dry-run Chrome bookmark organization for Bookmarks bar / Inbox using existing folders. Show the proposed changes only.”
