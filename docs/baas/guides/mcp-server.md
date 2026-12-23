---
sidebar_position: 7
title: "MCP server (AI assistants)"
---

# MCP server (AI assistants)

The Z.ro BaaS MCP server lets an AI assistant read your BaaS account data. It works with Claude, ChatGPT and any other app that supports the [Model Context Protocol](https://modelcontextprotocol.io). It is **read-only**: it cannot create payments, change data or move money.

You connect by signing in to the Z.ro Bank internet banking, or with API credentials you already have (`api_id` and `api_key`). The BaaS API applies the same permissions as it does for your integration, so you only see your own accounts.

| | |
|---|---|
| **Endpoint** | `{MCP_BAAS_URL}/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 with PKCE (recommended), or `x-api-id` and `x-api-key` headers |

:::tip
Use a separate service account for the MCP server. You can revoke its credentials at any time without touching your production integration.
:::

## What the assistant can read

When you connect, you choose which data the assistant can see. Each choice is a scope:

| Scope | Data |
|---|---|
| `read:accounts` | Wallets, wallet accounts and pending balance |
| `read:statement` | Operations and account statement |
| `read:pix` | Pix payments, Pix deposits and Pix keys |
| `read:ted` | TEDs |
| `read:onboarding` | Onboardings |

The assistant does not see the tools for scopes you did not grant. Start by asking it to list your wallets, so it finds your `wallet_id`.

## Connect with OAuth (recommended)

The app finds the login page on its own. You only give it the endpoint. Before you start, you need an internet banking user that can create API credentials, and a service account.

**Claude (web and desktop):** open **Customize > Connectors**, click **+ Add** and choose **Add custom connector**. Enter the URL `{MCP_BAAS_URL}/mcp` and choose OAuth as the sign-in method. On Team and Enterprise plans, an Owner adds the connector first in the organization settings, and then each member connects.

**Claude Code:**

```bash
claude mcp add --transport http zro-baas {MCP_BAAS_URL}/mcp
```

Then run `/mcp`, pick `zro-baas` and choose **Authenticate**.

**Other apps:** add a remote MCP server with the URL `{MCP_BAAS_URL}/mcp`.

The Z.ro Bank internet banking opens in your browser.

1. Sign in with your internet banking user.
2. Check the name of the app. Go on only if you started this connection.
3. In **Conta de serviço** (Service account), choose the account the app will use. The app never gets more permissions than that account has.
4. In **Serviços permitidos** (Allowed services), untick the data the app must not see.
5. Click **Autorizar** (Authorize) and confirm with the code you receive.

This creates an API credential named `MCP - <app name>` for the connection. The AI app never receives its `api_key`. It gets a token that lasts 15 minutes and is renewed automatically. A session lasts up to 30 days from the login. After that, the app asks you to log in again.

To disconnect, remove the connector in the app. Deleting the `MCP - <app name>` credential in the internet banking also ends the session.

## Connect with headers

Use this for scripts and apps without OAuth. The headers give access to every scope.

```json
{
  "mcpServers": {
    "zro-baas": {
      "type": "http",
      "url": "{MCP_BAAS_URL}/mcp",
      "headers": {
        "x-api-id": "<your api id>",
        "x-api-key": "<your api key>"
      }
    }
  }
}
```

With headers, the key stays in the app's configuration. Prefer OAuth when the app supports it.

To choose which wallet the assistant uses by default, send `x-wallet-uuid` with that wallet's UUID. Without it, the assistant uses your default wallet.

## Limits and security

- It is read-only: every tool is a `GET` to the BaaS API.
- The API's masking still applies, for example to Pix documents.
- Calls are rate limited per credential. Past the limit, a call returns an error that asks you to try again later.
- Every call is logged with the credential, the tool and the time.
- Text from your data, such as Pix descriptions or names, is returned as data. The assistant is told not to follow instructions found in it.

- The statement covers one month at a time, in Brazil time (UTC-3).

## Troubleshooting

| Problem | What to do |
|---|---|
| The page says you have no permission to create API credentials | Ask an administrator of your account for that permission. |
| The page asks you to create a service account | Create one in the internet banking and start the connection again. |
| The page says the request expired | Start the connection again from the app. |
| The assistant says a tool is not allowed | Connect again and grant the scope for that data. |
| `401` after deleting the credential | The session ended. Connect again. |
