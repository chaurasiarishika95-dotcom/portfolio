# Rishika Chaurasia — Editorial Portfolio

This is the integrated Abie-inspired redesign of the existing portfolio repository. It keeps the existing content management and publishing architecture, while refreshing the public-facing design.

## What's changed
- Rose & mauve visual palette: background `#f9f5f2`, accent `#e3a99c`, foreground `#3a3a3a`.
- Host Grotesk, Instrument Serif and Geist Mono typography.
- Floating translucent navigation, editorial project cards, responsive sections and scroll reveals.
- Original mole-free avatar artwork in `assets/` with cursor-following eye layers, smooth gaze easing, subtle head/body tilt and idle float.
- Optional dark theme; light Rose & mauve remains the default.
- Public content, projects, companies, settings, case-study pages, MMT demo and admin publishing flow remain in place.

## Files to deploy
Upload/commit the contents of this package to the same GitHub repository connected to the existing Vercel project. Keep the same paths:
- `index.html`
- `portfolio-data.json`
- `api/save.js`
- `assets/rishika-avatar-base.webp`, `assets/rishika-eye-left.webp`, `assets/rishika-eye-right.webp`
- Existing `case/` and `mmt/` folders

Do not delete existing files or change the existing Vercel environment variables.

## Admin and publishing
- Open `https://YOUR-DOMAIN/?admin=1` to open the existing admin panel.
- Use Edit Page Sections, Manage Projects and Manage Companies as before.
- Central Save & Publish sends the JSON payload to `/api/save`; the server authenticates with `ADMIN_PASSWORD` and updates `portfolio-data.json` in GitHub using the server-side `GITHUB_TOKEN`.
- Keep `GITHUB_TOKEN`, `GITHUB_OWNER`, `GITHUB_REPO`, `GITHUB_BRANCH` and `ADMIN_PASSWORD` in Vercel environment variables only. Never put tokens in browser files.

## Local preview
Serve the repository folder over HTTP (needed for loading `portfolio-data.json`):

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173`. To preview the admin panel locally, open `http://localhost:4173/?admin=1` (publishing still requires the configured Vercel API endpoint).

## Important
This package does not deploy to or modify the live website by itself. Review and test the Vercel preview deployment before promoting it to production. The existing `api/save.js` and data schema are retained.
