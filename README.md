<p align="center">
  <img src="https://cportz.com/cportz-icon-512.png" alt="CPortz logo" width="84" height="84" />
</p>

# CPortz Workspace — Gemini CLI Extension

Manage your B2B customer and partner portals powered by **[CPortz](https://cportz.com)** directly from [Gemini CLI](https://geminicli.com) via keyless **OAuth 2.1 + PKCE** (`https://cportz.com/api/mcp`).

Built for workspace owners and operations administrators to inspect portal health, triage attention queues, manage negotiated SKU pricing and catalogs, review AI-extracted purchase orders, fulfill compliance document requests, coordinate project proofs, and monitor two-way CRM syncs without leaving the terminal.

## Installation

```bash
gemini extensions install https://github.com/cportz/gemini-workspace
```

## Connect via OAuth 2.1

After installing and restarting Gemini CLI, authenticate with your CPortz owner/admin account:

```text
/mcp auth cportz-workspace
```

Gemini CLI automatically discovers CPortz's RFC 9728 / RFC 8414 OAuth 2.1 metadata, opens your browser to CPortz's workspace consent screen, lets you select your workspace and granular scopes, and stores rotating tokens securely.

## What You Can Do

- **Workspace Triage:** Pull live workspace overview metrics and attention queues (open quotes, pending POs, overdue shipments, compliance doc requests, awaiting-review proofs, unread messages).
- **Customer Portals & Pricing:** Look up full Customer 360 views, create or update portals, invite client stakeholders, manage multi-brand catalogs, set negotiated per-customer SKU offers, and check YoY sales-velocity forecasts.
- **Orders, POs & Freight:** Create or update orders/quotes, attach shipment tracking (UPS, FedEx, USPS, DHL, R+L Carriers LTL), and review AI-extracted Purchase Orders with SKU alias mappings.
- **Documents, Proofs & Milestones:** Fulfill COA/SDS/CoC/TDS/BOL/Invoice requests, manage project phases/tasks, and review encrypted Amazon S3 proofs.
- **Messaging, Alerts & Integrations:** Preview notification audiences, publish targeted restock/promo alerts, check Zoho/HubSpot/Salesforce/Pipedrive/storefront sync logs, and manage Agent Access settings.

## Example Prompts

- *"Call `get_workspace_overview` and `get_attention_queue` to summarize everything needing attention today."*
- *"List active customer portals with recent orders and open compliance document requests."*
- *"Run `get_product_sales_forecast` and flag SKUs with low inventory or upcoming restock risks."*
- *"Check `list_connected_systems` and recent `list_sync_logs` to verify CRM sync health."*

## Security & Scope Isolation

- Keyless **OAuth 2.1 + PKCE (`S256`)** with rotating 30-day refresh tokens and immediate workspace revocation.
- Granular read/write scopes; sensitive scopes (`purchase_orders:approve`, `agent_access:write`) remain opt-in during consent, and destructive account/billing actions are excluded from MCP.

## Links

- **Website:** https://cportz.com
- **MCP Documentation:** https://cportz.com/mcp
- **CRM & API Integrations:** https://cportz.com/crm-integrations
- **Interactive Demo (No Login):** https://cportz.com/demo
- **Buyer Portal Extension:** Looking to connect as an invited B2B buyer? Install [`cportz/gemini-client-portal`](https://github.com/cportz/gemini-client-portal) (`https://cportz.com/api/portal/mcp`).
- **Privacy Policy:** https://cportz.com/privacy
- **Terms of Service:** https://cportz.com/terms
- **Support:** support@cportz.com
