# Keryx Marketing MCP server

Keryx Marketing is an AI ad generator. Connect it to the AI app you already
use, share a product link or describe your business, and ask for an ad. Your
app creates image, carousel, short video and text ads and social posts through
Keryx, and the finished work is saved in your Keryx workspace.

This repository holds the connection guide for the hosted server. The server
is not open source and there is nothing to install.

```
https://app.keryxmarketing.com/mcp
```

Remote MCP server, Streamable HTTP, OAuth 2.1 sign-in with dynamic client
registration and PKCE. There is no API key to copy: your app opens Keryx so you
can sign in or create an account with Google or email, then approve the
connection. Your password and verification code stay on Keryx.

## Connect your app

Every app uses the same server URL.

### Claude (web, desktop and mobile)

1. Open **Customize**, then **Connectors**. Select **+**, then **Add custom connector**.
2. Enter Keryx as the name and paste the server URL. Leave the OAuth client ID and secret blank.
3. Select **Add**. If Claude asks how to sign in, choose **Sign in now** and **Register automatically**.
4. Select **Connect**, sign in to Keryx, and approve the connection.

Free plans can add one custom connector. On Team and Enterprise plans, an Owner
adds Keryx under **Organization settings**, then members select **Connect**.

### Claude Code

```sh
claude mcp add --transport http keryx https://app.keryxmarketing.com/mcp
```

Then run `/mcp` in Claude Code, choose `keryx`, and select **Authenticate**.

### Codex

```sh
codex mcp add keryx --url https://app.keryxmarketing.com/mcp
```

Codex opens Keryx in your browser so you can sign in. To sign in again later,
run `codex mcp login keryx`.

### OpenClaw

```sh
openclaw mcp set keryx '{"url":"https://app.keryxmarketing.com/mcp","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login keryx
```

The second command opens Keryx in your browser so you can sign in.

### VS Code (GitHub Copilot)

Add Keryx to `.vscode/mcp.json` in your project:

```json
{
  "servers": {
    "keryx": {
      "type": "http",
      "url": "https://app.keryxmarketing.com/mcp"
    }
  }
}
```

Start the server from that file, then sign in to Keryx when VS Code asks.
Works with Copilot Free, Pro and Pro+. On Copilot Business and Enterprise, an
admin must allow MCP servers first.

### ChatGPT (web, with developer mode)

1. In ChatGPT on the web, open **Plugins**, select **+**, then **Add custom MCP server**.
2. Paste the server URL, choose **OAuth** without client credentials, and confirm that you want to continue.
3. Create it as a plugin, install it, and sign in to Keryx when asked.
4. In a chat, type `@Keryx` and ask for an ad.

Available in Business, Enterprise and Edu workspaces after an admin turns on
developer mode. On Pro, ChatGPT can only use read tools, so it can review your
saved work but not create ads.

### Another MCP client

Add a remote MCP server that uses Streamable HTTP, and paste the server URL.
Your app should open Keryx so you can sign in. Keryx returns to an https or
localhost address. Cursor and Gemini CLI can't connect yet.

Back in your chat, ask "Show my Keryx workspace" to check the connection for
free.

## Example requests

Your app chooses the Keryx tools for each request.

- "Create an ad for my product at [website or store link]. Choose an approach and show me the finished ad."
- "Add my app's App Store link to Keryx and suggest three ad ideas."
- "Turn the second idea into an image ad and a carousel."
- "Revise the image: use a shorter headline and show the editing screen."

The full tool list is on the [connection guide](https://keryxmarketing.com/mcp#developers).

## What it costs

Connecting is free, and reading your saved work is free. Creating uses your
Keryx account credit at the same prices as the website:

| Item | Price |
|---|---|
| Ad ideas | $0.25 |
| Image ad | $0.50 |
| Carousel | $1.50 |
| Short video | $2.00 |
| Ad text | $0.10 |

A revision costs the same as a new ad in that format. Every new account starts with $25 in
credit. There is no subscription. If a response is lost, repeating the exact
request and its request key keeps the same work without charging twice. Your
AI app's own plan is separate.

## What it does not do

- It does not launch campaigns or spend ad budget. You choose budgets and launch campaigns in Keryx.
- It does not sell credit or subscriptions. There is no checkout in the chat.
- Organic research and draft tools do not post or engage on social accounts by themselves. Publishing a saved image and caption to your connected Instagram account happens only when you grant that permission and ask for it.
- A connection sees only your own workspace.

You can see or remove connected apps in Keryx: open your account menu and
choose **Connections**.

## Links

- [Connection guide](https://keryxmarketing.com/mcp)
- [Glama MCP connector](https://glama.ai/mcp/connectors/com.keryxmarketing/keryx)
- [Pricing](https://keryxmarketing.com/pricing)
- [Compare Keryx with other AI ad tools](https://keryxmarketing.com/compare)
- [Examples](https://keryxmarketing.com/examples)
- [Privacy](https://keryxmarketing.com/privacy)
- [API and first-ad guide](https://app.keryxmarketing.com/developers)
- Help: [hello@keryxmarketing.com](mailto:hello@keryxmarketing.com). Include the app name, the approximate time and any request identifier shown with the error. Never send passwords, access tokens or verification codes.
