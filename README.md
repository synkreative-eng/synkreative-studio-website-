# SynKreative Studio — Website

Static website for SynKreative Studio: event branding & experience studio.
Beyond design. We create experiences.

## Deploy to Vercel (recommended)

Option A — from GitHub (auto-deploys on every push):
1. Push this folder to a GitHub repository (see below).
2. Go to vercel.com → Add New → Project → Import the repository.
3. Framework preset: **Other**. No build command. Output directory: leave empty / root.
4. Deploy. Vercel gives you a `*.vercel.app` URL; add your custom domain in Project → Settings → Domains.

Option B — direct upload:
1. Go to vercel.com → Add New → Project.
2. Drag this folder (or the zip) into the upload area, or run `npx vercel` inside this folder.
3. Deploy.

## Deploy to GitHub

1. Create a new repository, e.g. `synkreative-studio-website`.
2. Upload `index.html`, `vercel.json` and this `README.md` (web upload works), or push with git:

   ```bash
   git init
   git add .
   git commit -m "SynKreative Studio website"
   git branch -M main
   git remote add origin https://github.com/<your-username>/synkreative-studio-website.git
   git push -u origin main
   ```

3. Optional GitHub Pages: repo → Settings → Pages → Deploy from branch `main`, folder `/ (root)`.

## Notes before public launch

- Portfolio images, testimonials, contact details and the founder portrait are placeholders — replace with real assets.
- Forms prepare a copyable/downloadable request; Tally/Fillout, Calendly, Airtable and payment integrations are not connected yet.
- NGN and USD prices are configured separately; do not auto-convert.
