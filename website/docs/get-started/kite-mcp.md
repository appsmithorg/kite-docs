---
title: Connect Kite to AI agents with MCP
description: Connect Kite to ChatGPT, Claude, Claude Code, Codex, and other MCP clients using Kite's hosted MCP server.
---

# Connect Kite to AI agents with MCP

Kite's MCP server lets compatible AI assistants work with your Kite account. Connect it in an agent, sign in with your Kite account, and ask the agent to check your work, review your website, or start a task.

The server uses Streamable HTTP and OAuth. Its address is:

```text
https://kite.ai/mcp
```

You don't need to create an API token or copy OAuth credentials. The agent opens Kite's sign-in page when you connect.

:::tip Already using ChatGPT?
Kite also has an official app in the ChatGPT app directory (the marketplace), published by **Appsmith, Inc.** Search for **Kite** and connect it there. The official app is the simplest way to use Kite in ChatGPT. See [Kite for ChatGPT](/get-started/kite-for-chatgpt).
:::

## Connect from Claude

### Claude on the web or desktop

On Free, Pro, or Max:

1. Open **Settings → Connectors**. In some versions, this is **Customize → Connectors**.
2. Select **Add custom connector**.
3. Enter **Kite** as the name and `https://kite.ai/mcp` as the server URL.
4. Leave the OAuth fields empty and select **Add**.
5. Select **Connect** beside Kite and sign in with your Kite account.
6. In a chat, select **+ → Connectors** and make sure Kite is enabled.

On a Team or Enterprise plan, an owner can add Kite once under **Organization settings → Connectors** with the same server URL. Each person then selects the Kite connector (labelled **Custom**) in their own connector list and selects **Connect** to sign in.

### Claude Code

Run this in a terminal:

```sh
claude mcp add --transport http kite https://kite.ai/mcp
```

In Claude Code, run `/mcp`, select Kite, and complete sign-in in the browser.

You can also install the [official Kite Claude plugin](https://github.com/appsmithorg/kite-claude-plugin), which includes a Kite skill as well as the MCP connector. In Claude Code, run:

```text
/plugin marketplace add appsmithorg/kite-claude-plugin
/plugin install kite@kite
```

## Connect from ChatGPT

For regular ChatGPT chats, use the official **Kite** app in the ChatGPT app directory. Search for **Kite**, choose the app published by **Appsmith, Inc.**, and connect your Kite account. See the step-by-step [ChatGPT setup guide](/get-started/kite-for-chatgpt).

If you need to add the MCP server directly in an MCP-enabled ChatGPT client, add a remote MCP server at `https://kite.ai/mcp` and complete the Kite sign-in flow. Custom MCP server availability depends on your ChatGPT plan and workspace settings; the marketplace app is the supported Kite integration for ChatGPT.

## Connect from Codex

Add Kite as a remote MCP server in the Codex CLI:

```sh
codex mcp add kite --url https://kite.ai/mcp
```

If Codex doesn't start sign-in automatically, run:

```sh
codex mcp login kite
```

Complete the browser sign-in with your Kite account. The Codex app and IDE extension use the same MCP server configuration as the CLI.

## Connect from another MCP client

Choose **Add remote MCP server** (or the equivalent in your agent), enter `https://kite.ai/mcp`, and use the client's OAuth sign-in flow. Do not paste credentials into the OAuth client ID or client secret fields; Kite supplies sign-in through OAuth discovery.

For clients that use a JSON configuration file, the server entry generally looks like this:

```json
{
  "mcpServers": {
    "kite": {
      "type": "http",
      "url": "https://kite.ai/mcp"
    }
  }
}
```

The exact configuration location and OAuth support vary by client. If a client asks for a bearer token instead of opening Kite sign-in, it may not support Kite's OAuth flow; use a supported MCP client or the official ChatGPT app.

## What an agent can do

Once connected, an agent can use Kite tools to:

- List your Kite teams and check tasks, task results, and comments.
- Read website details, drafts, saved versions, site health, analytics, and AI visibility plans.
- Start research, request a website change, build a new website, or start video production.
- Review pending approvals and, when you confirm, answer supported website or social post approvals.
- Preview and publish website changes through separate steps.

Some actions use Kite credits. Agents should explain the action and ask you to confirm before starting paid work, changing a website, merging a draft, publishing, or answering an approval. Content edits can go live immediately, so review the agent's proposed request before approving it.

## Access and permissions

- Sign in with the Kite account you already use. The agent can access only the Kite teams available to that account and to which the integration has been enabled.
- Each MCP client signs in through Kite's OAuth flow. If you no longer want an agent connected, remove Kite from that agent's connector or MCP server settings.
- An MCP connection gives the agent access to Kite tools. Review the agent's confirmation before authorizing an action, especially one that starts work, uses credits, or changes something live.
- The official ChatGPT app is published by **Appsmith, Inc.** Check the publisher before connecting an app named Kite.

## Troubleshooting

**The agent cannot find Kite or connect.** Check that the server URL is exactly `https://kite.ai/mcp`, then restart or refresh the MCP connection and complete the browser sign-in.

**The sign-in succeeds, but no teams appear.** Confirm you're using the same Kite account you use in the browser workspace and that the account belongs to a Kite team.

**Your agent has no custom MCP option.** Some clients and managed plans restrict custom MCP servers. Ask your workspace administrator, or use the official Kite app in ChatGPT.

## Related

- [Kite for ChatGPT](/get-started/kite-for-chatgpt)
- [Ways to work with Kite](/get-started/ways-to-use-kite)
- [Approvals and autonomy](/slack/approvals)
- [How credits work](/pricing-credits/how-credits-work)
