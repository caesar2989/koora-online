# Deployment Guide — Publish `index.html` as a Website

**Short answer:** the page is a single self-contained static HTML file. You do not need a build step, database, or server code. Upload `index.html` to any static host as the site's root page and it works.

## What the file depends on
- Local assets: **none** (no images, fonts, CSS or JS files).
- External references:
  - `https://cdn.jsdelivr.net/npm/hls.js@latest` — HLS player library (line 8).
  - Demo stream URLs (lines 274–275, 286, 297) — third-party test streams.
- The `docs/` folder is test evidence only; **do not upload it** (optional).

## Option A — Netlify Drop (fastest, free)
1. Go to `https://app.netlify.com/drop`.
2. Drag the folder that contains `index.html` (or just the file) onto the page.
3. Netlify returns a public URL such as `https://random-name.netlify.app` — that is your live site.
4. Optional custom domain: Site settings → Domain management → Add a domain, then point your DNS as instructed. HTTPS is automatic.

## Option B — GitHub Pages (free, versioned)
1. Create a repository and put `index.html` at the repository root.
2. Push it: `git init`, `git add index.html`, `git commit -m "Initial site"`, add the remote, push.
3. Repository → Settings → Pages → Source: "Deploy from a branch" → Branch `main`, folder `/ (root)` → Save.
4. The site appears at `https://<username>.github.io/<repo>/` within a minute or two.

## Option C — Cloudflare Pages / Vercel (free)
- Create a project, connect the repo (or drag-drop/upload), framework preset "None"/"Static", output directory `/`. Both give a public URL and free HTTPS.

## Option D — Traditional hosting (cPanel / FTP)
1. Open File Manager or connect via FTP.
2. Upload `index.html` into `public_html/` (or the domain's document root).
3. Keep the exact name `index.html` so it loads at the domain root.
4. Enable SSL/HTTPS in the hosting panel.

## Optional: preview locally before publishing
Run a tiny local server instead of opening the file directly:
```
python -m http.server 8000
```
Then open `http://localhost:8000/`. (Double-clicking the file also works in most browsers, but a local server better matches hosting behavior.)

## Before going live — required cleanup
1. **Replace the demo streams.** The current URLs are public test streams, not your content:
   - Match 1 server 2, line 275: `https://bitdash-a.akamaihd.net/...` currently returns **HTTP 403** and will not play.
   - Use streams you own or are licensed to distribute, served over **HTTPS** with CORS enabled for your domain.
2. **Fix data wording** (optional quality): line 281 `"ليفر كوب"` and line 286 `"سيرفر التفاصيل الرئيسية"` look like machine-translation leftovers.
3. **Keep HTTPS.** Your page is served over HTTPS and the streams are HTTPS, so there is no mixed-content problem as long as you keep HTTPS on.
4. **Pin hls.js (recommended).** Line 8 uses `hls.js@latest`; pin a version (e.g. `hls.js@1.5.20`) so future updates cannot break the player unexpectedly. The CDN remains a runtime dependency — the page needs internet access to it.
5. **Rights check.** Only stream match content you have the legal right to broadcast.

## After publishing — smoke test
- Page loads at the domain root with Arabic RTL layout and a dark theme.
- 3 match cards appear; match 1 is selected; title and "مباشر" badge show.
- Click a server button; the video area loads the stream (press play if the browser blocks autoplay).
- Resize to phone width (< 650px) and confirm cards stack vertically.
- Open the browser console and confirm there are no errors.

## Note on automation
I have not deployed anything. Publishing to a host or custom domain requires your account and explicit authorization; tell me which platform you want and I can prepare the exact repository/files or commands for it.
