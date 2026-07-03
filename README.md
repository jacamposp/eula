# EULA

A single-page, static End-User License Agreement (EULA) for the **CP Consultores App**, published as a hosted HTML page (e.g. for linking from an app store listing).

## Contents

- `index.html` — the EULA page. Self-contained (inline CSS, no dependencies).

## Usage

This is a static site with no build step. To preview locally, just open `index.html` in a browser, or serve the directory:

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

To publish, host `index.html` anywhere that serves static files (GitHub Pages, Netlify, S3, etc.) and link to it from your app.

## Before publishing

The template still has a few placeholders to fill in:

- `[Insert Date]` — last-updated date
- `[Insert Privacy Policy URL]` — link to your privacy policy
- `[Insert Country or Jurisdiction, e.g., Costa Rica]` — governing law jurisdiction

## License

All rights reserved.
