<a href="https://authzero.dev"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/authzerodotdev/authzerodotdev/main/logo-light.png"><img src="https://raw.githubusercontent.com/authzerodotdev/authzerodotdev/main/logo-dark.png" alt="AuthZero" width="228"></picture></a>

# AuthZero for Claude

This plugin connects Claude to [AuthZero](https://authzero.dev) and teaches it five jobs. AuthZero signs people in, decides what they and their AI agents may do, and records what looks wrong.

## Install

In Claude Code:

```text
/plugin marketplace add authzerodotdev/claude-plugin
/plugin install authzero@authzero
```

Then run `/mcp`, choose **authzero** and sign in. You choose one organization and what Claude may do in it.

## What it can do

| Skill | Ask for example |
| --- | --- |
| `add-sign-in` | "Add sign-in with AuthZero to this client." |
| `protect-mcp-server` | "Protect this MCP server with AuthZero." |
| `explain-access` | "Why can this person not open invoices?" |
| `look-into-alert` | "Look into the open findings of the production application." |
| `review-agent` | "What can this agent reach, and what does it not need?" |

Claude chooses the skill by itself. To start one yourself, type `/authzero:` and its name.

## What it may do with your data

- The plugin has no program that runs on your computer. It has instructions for Claude and the address of one server, `https://mcp.authzero.dev/mcp`.
- Claude sees only the organization that you chose, only what your own role allows, and only the scopes that you allowed.
- Seven tools only read. Three can change something, and each change waits until you confirm it on a page of AuthZero.
- No tool returns a password, a secret, a token or a key.
- What the tools return goes into your conversation with Claude. This can include names and email addresses of your users.
- Every call is recorded in the security events of the application and kept for 30 days. The [privacy page](https://authzero.dev/privacy) says the rest.

To end the access, open [your account](https://console.authzero.dev/account) and withdraw it there. Removing the plugin from Claude does not end it.

The skills about code also work without signing in. They read the public [documentation](https://developers.authzero.dev).

## Your own installation

If you host AuthZero yourself, add your own server instead: `claude mcp add --transport http authzero https://YOUR-MCP-ADDRESS/mcp`. The operator has to admit the domain `claude.ai`.

## Help

[Documentation](https://developers.authzero.dev/claude-plugin) · [isroil@authzero.dev](mailto:isroil@authzero.dev) for questions and security reports. The license is [Apache 2.0](LICENSE).

[![M8ven Score](https://m8ven.ai/badge/mcp/authzerodotdev-claude-plugin-d9spu3?v=17ab3653a70cdf743e230c830010feb9)](https://m8ven.ai/mcp/authzerodotdev-claude-plugin-d9spu3?s=readme)
