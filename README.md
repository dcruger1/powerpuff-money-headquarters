# Powerpuff Money Headquarters

A mobile-friendly, static finance dashboard with editable paychecks, bills, savings goals, debt balances and spending entries.

## Run locally
Open `index.html` in a browser. Data autosaves in browser localStorage under `powerpuff_money_headquarters_v1`.

## Deploy free with Vercel
1. Create a new GitHub repository and upload `index.html`.
2. In Vercel, import that repository.
3. Choose Other as the framework preset (or leave framework detection blank), with no build command and `.` as output directory.
4. Deploy. A custom domain is not required.

## Persistence note
This starter persists on the same browser/device. It does not provide cross-device sync or server-side backups. To enable that, create a free Supabase project, add an authenticated finance table and configure Supabase URL/anon key in a future connected version. Export JSON backups from Settings & Export.

The default seed amounts are starting placeholders based on prior budget notes; review and edit before relying on them. Monthly income is calculated from paycheck entries and is not a guaranteed income figure.
