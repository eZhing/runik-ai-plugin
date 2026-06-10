# Runik AI Plugin for Claude

Business management by conversation. Describe your business and get a complete CRM, ERP, dashboards, kanban, and reports in 2 minutes.

## What it does

This plugin connects Claude to your [Runik AI](https://runikapp.com) account, giving you:

- **26 industry templates** — Restaurant, hotel, clinic, CRM, inventory, HR, dairy farm, real estate, and more
- **14 interactive widgets** — Table, kanban, calendar, pipeline, dashboard, financial statement, Gantt, and more
- **Natural language management** — Ask Claude to manage your clients, sales, inventory, and tasks

## Skills included

| Skill | Description |
|---|---|
| `/runik-ai:setup` | Set up a new business system from a template |
| `/runik-ai:reporte` | Generate an executive business report |
| `/runik-ai:ventas` | Analyze sales, revenue, and pipeline |
| `/runik-ai:clientes` | Search, add, and manage clients |
| `/runik-ai:importar` | Import data from Excel or CSV |

## Installation

### From Claude Code

```bash
claude plugin install eZhing/runik-ai-plugin
```

### Manual

Add to your Claude Desktop config:

```json
{
  "mcpServers": {
    "runik-ai": {
      "url": "https://runikapp.com/mcp"
    }
  }
}
```

## Authentication

On first use, Claude will open a browser window for OAuth authentication. Sign in with your Runik account (Google or email) and authorize access.

## Examples

```
> Set up a system for my restaurant
> How is my business doing?
> Show me this month's sales
> Add a new client: Juan Pérez, juan@email.com
> I want to import my Excel with products
```

## Free

Runik AI is free. No credit card, no trial period. Your data is yours.

## Support

- Web: https://runikapp.com/support.html
- Email: admin@runikapp.com
- Guide: https://runikapp.com/guide.html (100+ screenshots)

## License

BSL-1.1 — Allware SpA, Valdivia, Chile

Made from Chile with AI.
