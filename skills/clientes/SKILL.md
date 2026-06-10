---
description: Manage clients and contacts — search, add, update, list. Use when the user asks about clients, contacts, customers, leads, or people.
---

# Client Management

Help the user manage their clients and contacts in Runik.

## Capabilities

- **Search**: Find a client by name, email, or phone
- **Add**: Create a new client record
- **Update**: Modify client information
- **List**: Show all clients or filter by criteria
- **Analyze**: Client distribution, recent additions, activity

## Steps

1. **Find the clients table** — Use `tables_list` and look for tables named clients, contacts, customers, patients, or similar.
2. **Understand the intent** — Is the user searching, adding, updating, or analyzing?
3. **Execute** — Use the appropriate tool (read, create, update) on the correct table.
4. **Confirm** — Show the result and ask if they need anything else.

## Important

- Client tables may have different names depending on the template (pacientes, clientes, contactos, huéspedes, etc.)
- When adding a client, ask for the minimum required fields first, then offer to add more.
- When searching, try partial matches if exact match fails.
