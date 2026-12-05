# email-assets

- Whenever the user gives a new person (name, title, phone, email), add them to the people file for their business line — `people/neem.json` for Neem, `people/paymenow.json` for Neem Paymenow (ask if it isn't clear which) — and run `python3 generate.py "Name"` to produce `signatures/<brand>/<name>.html`.
- Don't move or rename the root PNGs: live email signatures load them from `raw.githubusercontent.com/.../main/<file>.png`.
