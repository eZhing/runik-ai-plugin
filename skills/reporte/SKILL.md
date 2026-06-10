---
description: Generate a business status report. Use when the user asks "how is my business?", wants a summary, executive report, weekly report, or KPIs.
---

# Business Report

Generate a concise executive report of the user's business data.

## Steps

1. **Get the schema** — Use `tables_list` to see all tables and their columns.
2. **Read key data** — Query the most important tables (sales, clients, tasks, inventory — whatever the business has).
3. **Analyze** — Calculate key metrics:
   - Total records per table
   - Recent activity (last 7 days)
   - Status distribution (if there are status columns)
   - Financial totals (if there are amount/price columns)
4. **Present** — Format as a clear executive summary with:
   - Key numbers at the top
   - Trends (growing/declining)
   - Action items or alerts

## Important

- Use ONLY real data from the user's tables. Never invent numbers.
- Keep it concise — max 10-15 lines.
- If the user has no data yet, tell them and suggest adding records.
- Highlight anything that needs attention (overdue tasks, low inventory, etc.)
