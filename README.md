# email-assets
Logo and icon images for Neem email, plus the Gmail signature generator.

Two business lines, each with its own team file and signature folder:

| Business line | People file | Generated pages | Logo |
|---|---|---|---|
| Neem | `people/neem.json` | `signatures/neem/` | `neem-logo-keyline.png` |
| Neem Paymenow | `people/paymenow.json` | `signatures/paymenow/` | `paymenow-logo-keyline.png` |

The file name sets the brand, so there is no `brand` field on a person.

## Signatures
1. Add or edit a person in the right file under `people/` (`name`, `title`, `phone`, `email`; `phone` is optional and can be a list).
2. Run `python3 generate.py` (everyone) or `python3 generate.py "Name"` (one person).
3. Open `signatures/<brand>/<name>.html` in a browser, click **Copy signature**, paste into Gmail
   (Settings → See all settings → General → Signature).

The signature loads its images from this repo's `main` branch, so keep the repo public and **don't rename or move the PNGs**: every signature already pasted into Gmail points at these root paths.

### Old links
Before the business-line folders, pages lived at `signatures/<name>.html`. Those paths are kept as tiny redirect stubs (they send the browser to `signatures/<brand>/<name>.html`) so links already shared with the team keep working. New people don't need a stub. Don't delete them while old links are in use.

### Index page
`index.html` lists everyone by business line with a search box, linking to each signature page. `generate.py` rebuilds it on every run, so it stays in sync with `people/*.json`. Commit it along with the signature pages.

### Stacked brand signature
For shared mailboxes (support@, info@): add an entry with `"layout": "stacked"`, `"tagline"` and optional `"instagram"` handle, e.g. `Neem Team` in `people/neem.json`. It shows logo, tagline, then website | LinkedIn | Instagram. It uses the logo of the file it is in.
