---
description: Set up a complete business management system from scratch. Use when the user describes their business, wants to create a new system, or needs a template installed.
---

# Business Setup

Help the user set up their business management system in Runik AI.

## Steps

1. **Ask about their business** — What industry? How many employees? What do they need to manage?
2. **Find the right template** — Use `template_list` to show available templates (26 industries: CRM, restaurant, clinic, hotel, school, dairy farm, real estate, etc.)
3. **Install the template** — Use `template_install` with the chosen template. This creates all tables, views, and sample data automatically.
4. **Customize** — Ask if they need extra tables, columns, or views beyond the template.

## Important

- Always start with a template — don't build from scratch unless the user explicitly asks.
- One template per company. If they need a different business, suggest the Modeler at https://runikapp.com/diagrammer/
- After install, show them what was created: tables, views, and how to access their data.

## Example conversation

User: "I have a small restaurant"
You: Use `template_list` to find "restaurant", then `template_install` to set it up. Explain what tables were created (menu, orders, reservations, staff, etc.)
