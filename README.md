# Kashan Alyas — Portfolio

A static one-page portfolio. No build step required.

## Files
- `index.html` — the whole site
- `profile.jpg` — your profile photo
- `og-image.png` — the preview image shown when your link is shared on WhatsApp, LinkedIn, etc.
- `vercel.json` — deployment config

## After you deploy — one important step
Open `index.html`, find these two lines near the top:
```html
<meta property="og:image" content="og-image.png">
...
<meta name="twitter:image" content="og-image.png">
```
Replace `og-image.png` with the **full URL** once you know your live domain, e.g.:
```html
<meta property="og:image" content="https://your-project.vercel.app/og-image.png">
```
Social platforms (WhatsApp, LinkedIn, Facebook) require an absolute URL to render the preview image correctly — a relative path won't reliably show up. Do this after your first deploy, then redeploy.


## Deploy to Vercel (two ways)

### Option A — Vercel CLI (fastest)
```bash
npm install -g vercel
cd portfolio-app
vercel
```
Follow the prompts (log in, confirm project name). It will give you a live URL immediately.
Run `vercel --prod` afterward to push it to your production URL.

### Option B — GitHub + Vercel dashboard
1. Create a new GitHub repo and push these files to it:
   ```bash
   cd portfolio-app
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/kashan1alyas/YOUR-REPO-NAME.git
   git push -u origin main
   ```
2. Go to https://vercel.com/new, import that GitHub repo.
3. Framework preset: **Other** (it's plain HTML, no build command needed).
4. Click **Deploy**.

## Editing later
- Replace the three placeholder project cards in `index.html` (search for "Placeholder Project Title") with your real projects.
- Swap `profile.jpg` with a new photo any time — just keep the same filename, or update the `src="profile.jpg"` reference in `index.html`.
