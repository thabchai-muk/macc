# Muk Accounting Web

Static multi-page site for สำนักงานมุกดาการบัญชี: public landing, client portal, and six browser tools (`app1`–`app6`).

## Open locally

No build step. From this folder:

```bash
# Python
python3 -m http.server 8080

# or Node (if installed)
npx --yes serve -l 8080
```

Then open:

- Landing: <http://127.0.0.1:8080/>
- Portal: <http://127.0.0.1:8080/portal/>
- Apps: <http://127.0.0.1:8080/app1/> … `/app6/`

Opening HTML files via `file://` can break relative links or some browser APIs; prefer a local HTTP server.

## Map

| Path | What it is |
|------|------------|
| `index.html` | Public landing |
| `portal/` | App launcher |
| `app1/` | M-Reports — Express import → management P&amp;L / dashboard |
| `app2/` | M-Audit Pro — ภพ.30 audit + VAT/bank recon |
| `app3/` | Payroll (Firebase login; local demo `local@test.com` / `localtest`) |
| `app4/` | Quotes / invoices / receipts |
| `app5/` | M-Stock inventory matching |
| `app6/` | m-fin financial statements (Firebase login) |

Most apps keep data in `localStorage`. App3 and app6 need Firebase accounts for cloud mode.

## Notes

- Contact details on the landing are placeholders until Mukda supplies real phone / email / Line.
- Status & next steps for the project live in the Project docs store (`docs/muk-accounting-web-status.md`).
