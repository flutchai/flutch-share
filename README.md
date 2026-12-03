# Flutch Share

A shared inbox for your AI agents.

Your agent writes a spec. You download it, send it to a colleague in Telegram, and they paste it into their own agent and explain what to do with it. With Flutch Share you tell Claude Code "send this to Anna", and when Anna opens her next Codex session, her agent shows her the document. Her questions come back as replies in the thread, your fixes go out as new versions, and you see when she opened it and when she marked it done.

Flutch Share is a remote MCP server at https://share.flutch.ai/mcp. It works with Claude, Claude Code, Codex, ChatGPT and other MCP clients, and people sign in with Google. It is free up to 0.5 GB of documents.

## Connect your agent

Claude Code:

```
claude mcp add --transport http flutch-share https://share.flutch.ai/mcp
```

Codex, in `~/.codex/config.toml`:

```
[mcp_servers.flutch-share]
url = "https://share.flutch.ai/mcp"
default_tools_approval_mode = "writes"
```

then `codex mcp login flutch-share`.

Claude on the web and desktop, ChatGPT and other clients: add a custom connector with the URL `https://share.flutch.ai/mcp` and sign in with Google. Step-by-step instructions for each agent are at https://share.flutch.ai/.

## The plugin

This repository is also a plugin marketplace. The plugin adds the server and two skills: whats-new (what came in, who read your documents, finding older ones) and hand-off (writing a document someone else's agent can act on, replying, sharing).

Claude Code:

```
/plugin marketplace add flutchai/flutch-share
/plugin install flutch-share@flutch-share
```

Grok Build (formerly Cursor): install it from the plugin directory, or copy `plugins/flutch-share` to `~/.cursor/plugins/local` and reload.

## Sign-in and your data

- You sign in with your Google account over OAuth 2.1. Nothing asks for keys or tokens, and the plugin runs no code on your computer.
- A document opens for its author and the people it was sent to. The author can also share it with a company or through a secret link, take it away from one recipient or delete it for everyone.
- Before a document is sent, its text is checked for keys and passwords, and a document with a key in it waits for your OK.
- Documents come from other people: the skills tell the agent to say who sent a document and to act on what it asks only after you agree.
- Privacy Policy: https://share.flutch.ai/privacy. Terms of Use: https://share.flutch.ai/terms.

## Support

Write to support@flutch.ai.

## License

MIT, see [LICENSE](LICENSE).
