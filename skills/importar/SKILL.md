---
description: Help import data from Excel or CSV files. Use when the user wants to upload data, migrate from a spreadsheet, or bulk import records.
---

# Data Import

Guide the user through importing data into Runik from Excel or CSV files.

## Steps

1. **Understand the data** — Ask what data they want to import (clients, products, sales, etc.)
2. **Check existing tables** — Use `tables_list` to see if a matching table already exists.
3. **Guide the upload** — Tell the user to:
   - Go to their Runik desktop at https://runikapp.com/app/
   - Open the chat and type: "Import Excel" or drag the file into the chat
   - The AI will automatically detect columns and map them to the table
4. **Verify** — After import, query the table to confirm the data was imported correctly.

## Important

- Excel import is done through the Runik web interface, not through MCP tools directly.
- The AI auto-detects column types (text, number, date, email, etc.)
- If no matching table exists, the AI creates one automatically from the Excel structure.
- Supported formats: .xlsx, .xls, .csv
