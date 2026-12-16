# Helix MCP Server (`https://mcp.gethelix.es/mcp`)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-liltrickz-helix-mcp-ca7d1ed6/badge.svg)](https://www.tensorblock.co/mcp/servers/github-liltrickz-helix-mcp-ca7d1ed6)

Official hosted remote **Model Context Protocol (MCP)** server for **[Helix](https://gethelix.es/)** — AI Setter, WhatsApp Business API & Instagram DM CRM, native calendar booking, automations, and Meta Ads Conversion API (CAPI) for Spanish-speaking high-ticket businesses, coaches, academies, clinics, and agencies.

> **En español:** Servidor MCP remoto oficial de **[Helix](https://gethelix.es/conecta-tu-ia)** para conectar **Claude**, **Claude Code**, **ChatGPT**, **Cursor** y **VS Code** directamente a tu cuenta de Helix (leads de WhatsApp e Instagram, CRM, bot setter IA, automatizaciones, formularios y webs), con login OAuth y aprobación humana para todo lo que sale hacia tus leads.

---

## Remote Endpoint

```text
https://mcp.gethelix.es/mcp
```

- **Transport:** Streamable HTTP (remote hosted MCP server — no local installation or API keys required).
- **Authentication:** OAuth with your Helix account (`app.gethelix.es`). Passwords and channel credentials are never exposed to the AI client.
- **Permission levels:** Choose **Read-only (`Solo leer`)** or **Read & write (`Leer y cambiar`)** per connection, scoped strictly to your user role and selected business.
- **Pricing:** Included at no extra cost in all Helix plans ([Starter 297 €/mo, Pro 597 €/mo, Agency 1,497 €/mo, VAT included, 7-day free trial, no lock-in](https://gethelix.es/precios)).

---

## Quick Setup

### Claude Code (CLI)

```bash
claude mcp add --transport http helix https://mcp.gethelix.es/mcp
```

Then run `/mcp` inside Claude Code, select `helix`, and sign in with your Helix account.

### Cursor (1-Click Install)

[Install Helix MCP in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=Helix&config=eyJ1cmwiOiJodHRwczovL21jcC5nZXRoZWxpeC5lcy9tY3AifQ%3D%3D)

Or add manually to your Cursor MCP configuration:

```json
{
  "mcpServers": {
    "helix": {
      "url": "https://mcp.gethelix.es/mcp"
    }
  }
}
```

### VS Code (Copilot)

[Install Helix MCP in VS Code](vscode:mcp/install?%7B%22name%22%3A%22helix%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.gethelix.es%2Fmcp%22%7D)

### Claude (Web & Desktop)

1. Open **Settings → Connectors** ([claude.ai/settings/connectors](https://claude.ai/settings/connectors)).
2. Click **Add → Custom connector**.
3. Name it `Helix`, paste `https://mcp.gethelix.es/mcp`, and connect via OAuth.

### ChatGPT (Paid Plans)

1. Open **Settings → Apps / Connectors** ([chatgpt.com/#settings/Connectors](https://chatgpt.com/#settings/Connectors)).
2. Click **Create**, name it `Helix`, paste `https://mcp.gethelix.es/mcp`, and select **OAuth**.
3. Sign in with your Helix account and choose permissions.

---

## What Your AI Can Do

- **Leads & Conversations (WhatsApp & Instagram):** Search leads in natural language, read full WhatsApp Business API and Instagram DM histories, and summarize pipeline, bookings, and campaign performance.
- **CRM & Pipeline:** Move leads across stages, create opportunities and tasks, add notes, and organize tags. Internal changes are undoable for 24 hours.
- **AI Setter Configuration:** Adjust qualification scripts, tone, rules («when leads ask X, answer Y»), and follow-ups with automatic version history.
- **Automations, Forms & Landing Pages:** Draft automation workflows (saved paused until approved) and create or edit lead-capture forms and landing pages.
- **Draft Outbound Lead Messages:** Prepare single or bulk messages for review without ever sending unapproved outreach.

---

## Human-in-the-Loop Safety & Privacy

- **Nothing goes out without human approval:** Outbound messages to leads, bulk lead actions, Meta Ads events, team invitations, publishing a site, enabling an automation, or any action containing external links wait in **«Pendientes de tu IA»** inside the Helix dashboard (auto-expiring after 24 hours if unapproved).
- **Zero credential exposure:** WhatsApp, Instagram, Meta Ads, calendar, and Stripe keys remain inside Helix and are never visible to the connected AI.
- **Audit trail & instant revoke:** Every action is logged in the account audit trail, and connections can be revoked instantly from **Ajustes → Conexiones → Conecta tu IA**.
- **No model training:** Helix does not use account data to train AI models.

---

## Official Links

- **Connector guide:** https://gethelix.es/conecta-tu-ia
- **Website:** https://gethelix.es/
- **Pricing:** https://gethelix.es/precios
- **WhatsApp Business API & AI Setter:** https://gethelix.es/setter-ia
- **Privacy policy:** https://gethelix.es/privacidad#ia-conectadas
- **Contact:** alejandro.b@gethelix.es
