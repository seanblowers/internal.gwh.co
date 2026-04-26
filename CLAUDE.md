# internal.gwh.co

Static HTML site for GWH employee resources. No build step — edit files, commit, push.

## Conventions

- Folder is spelled `policies/` (the user often types "polices" — that's a typo, keep it `policies`).
- One stylesheet: `styles.css`. Reuse existing classes before adding new ones.
- Logo lives at the repo root: `master_Global Workspace Holings wordmark with icon,black-11.png`. Reference it relatively from subfolders (e.g. `../master_...png`).

## Policies

- Index at `policies/index.html` groups policies by type (IT & Equipment, People & HR, Finance & Expenses, Operations). Add new policies under the matching section; create a new section only if none fits.
- Each policy is its own `policies/<slug>.html` page with a metadata block (Issuer, Effective Date, Applies To, Owner) and an **Export to PDF** button at the bottom.
- PDF export uses the browser's native print-to-PDF (`window.print()`) — no JS dependencies. The print-only header (GWH wordmark + "Generated: <date>") and footer live inside the document as `.print-only` elements hidden on screen and revealed by the `@media print` rules in `styles.css`. Set the generated date via JS on page load. Don't reach for html2pdf/html2canvas — they fail silently on long policies.
