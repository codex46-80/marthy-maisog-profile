# Marthy Gee Maisog — Personal Web Profile

A single-page static profile site generated from the resume. No build step, no dependencies —
just three files plus your photo.

## Files

| File | Purpose |
|---|---|
| `index.html` | All content and markup |
| `styles.css` | Styling, light/dark themes, responsive + print styles |
| `script.js` | Theme toggle (remembers choice), footer year |
| `profile.jpg` | **You must add this** — your headshot |

## Add your photo

Save your headshot as `profile.jpg` in this same folder (square crop works best, ~600×600px).
If the file is missing the site still renders — the avatar just falls back to a soft gradient.

## Preview locally

Open `index.html` in a browser, or run a tiny server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to Cloudflare (no build needed)

1. Go to **Workers & Pages → Create application → Upload your static files**.
2. Drag this whole folder in (including `profile.jpg`).
3. It goes live at `https://<worker-name>.<your-subdomain>.workers.dev` over HTTPS.
4. Optional: attach a custom domain from the Worker's **Domains** tab.

Re-uploading replaces the assets. If you plan to edit often, put the folder in a GitHub repo and
use **Import a repository** instead — every push rebuilds automatically.

## Editing content

Everything is plain HTML in `index.html`, organised by section:

- `#top` — hero (name, role, summary, contact buttons)
- `#about` — summary + stat cards
- `#skills` — competency cards
- `#experience` — job timeline and earlier roles
- `#credentials` — certifications and education
- `#contact` — contact cards

Colours live at the top of `styles.css` as CSS variables (`--accent`, `--bg`, `--text`, …).
Change `--accent` to re-skin the whole site.

## Before you publish

- Update the `canonical` URL and `og:image` in `index.html` once you know your final domain.
- The phone number and email are published in plain text — remove them if you'd rather not have
  them scraped.
