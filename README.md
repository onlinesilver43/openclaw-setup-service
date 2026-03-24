# Mintforge OpenClaw Setup Landing Site

Single-page GitHub Pages site for the OpenClaw setup service.

## Deploy
Deployment is fully automated via GitHub Actions on push to `main`.

The workflow publishes the site to GitHub Pages using the official Pages actions. No manual deployment step is required.

## Files
- `index.html` — landing page
- `.github/workflows/deploy-pages.yml` — automatic Pages deployment

## Notes
- Default contact form uses Formspree endpoint `https://formspree.io/f/xblyyqjq`
- If you want a different inbox, replace the form action in `index.html`
