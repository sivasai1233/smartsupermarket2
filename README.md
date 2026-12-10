# FreshPulse Smart Supermarket — Deployment Package

This package contains everything needed to deploy the **FreshPulse Smart Supermarket** prototype to any static web host (Netlify, Vercel, GitHub Pages, Cloudflare Pages).

## Included Files
- `index.html`: Self-contained web application (HTML, CSS, and JavaScript).
- `vercel.json`: Clean routing and cache headers for Vercel deployment.
- `netlify.toml`: Redirect and header configuration for Netlify deployment.

## Quick Deployment Steps

### Option 1: Netlify Drop (Fastest — No CLI Required)
1. Extract this ZIP archive.
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop).
3. Drag and drop the extracted folder onto the page to get a live URL immediately.

### Option 2: Vercel CLI
1. Extract this ZIP archive and open a terminal inside the folder.
2. Run `npx vercel --prod`.

### Option 3: GitHub Pages
1. Push the extracted files (`index.html`, `vercel.json`, `netlify.toml`, `README.md`) to a GitHub repository.
2. Open **Settings → Pages**, select the `main` branch and `/ (root)` folder, and click **Save**.
