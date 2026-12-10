# Superhuman Docs

Superhuman's official plugin that connects Cursor to Superhuman Docs through the hosted MCP server at `https://docs.superhuman.com/apis/mcp`.

## Install

In Cursor, open Customize, search for Superhuman Docs, and click Install. Sign in when Cursor prompts you.

## Manual setup

To add the server yourself instead of installing the plugin, put this in your `mcp.json`:

```json
{
  "mcpServers": {
    "superhuman-docs": {
      "url": "https://docs.superhuman.com/apis/mcp"
    }
  }
}
```

## Already connected by hand?

Use the plugin or a manual entry, not both. If your `mcp.json` has any entry for `https://docs.superhuman.com/apis/mcp`, remove it before you install the plugin. Otherwise every tool appears twice. The entry may be named `Superhuman Docs MCP` (from the connect button in Superhuman Docs), `SuperhumanDocs` (from the help center), or `superhuman-docs` (from the manual setup above).

## Sign-in and permissions

This plugin does not store a token. Cursor signs you in to Superhuman Docs, and tool calls run with your own Superhuman Docs access. During sign-in you can grant full access or limit the connection to selected workspaces, folders, and docs.

- [Security recommendations for the Docs MCP](https://help.superhuman.com/hc/en-us/articles/46210118248205-Security-recommendations-for-the-Docs-MCP)
- [Control what the Docs MCP can access](https://help.superhuman.com/hc/en-us/articles/49592332619021-Control-what-the-Docs-MCP-can-access)

## What you can ask an agent to do

An agent can work with your docs, pages, tables, views, charts, formulas, controls, comments, and AI blocks. The current list is in [Using the Superhuman Docs MCP](https://help.superhuman.com/hc/en-us/articles/46210102879629-Using-the-Superhuman-Docs-MCP).

## Support

- [Connect to the Superhuman Docs MCP](https://help.superhuman.com/hc/en-us/articles/46210076980365-Connect-to-the-Superhuman-Docs-MCP)
- [Using the Superhuman Docs MCP](https://help.superhuman.com/hc/en-us/articles/46210102879629-Using-the-Superhuman-Docs-MCP)
- [Security recommendations for the Docs MCP](https://help.superhuman.com/hc/en-us/articles/46210118248205-Security-recommendations-for-the-Docs-MCP)
- [Superhuman Help Center](https://help.superhuman.com/hc/en-us)
- [Privacy Policy](https://superhuman.com/legal/privacy-policy)
- [Terms of Service](https://superhuman.com/legal/terms)

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
