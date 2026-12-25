# Sudhir Karmarkar — Astrology Website

A static website with no server and no dependencies. It is served by GitHub Pages from the `main` branch.

| Page | Edit this |
| --- | --- |
| `/` (English home page, and the shared design) | `index.html` |
| `/hi/` and `/mr/` (Hindi and Marathi home pages) | `_tools/translations.mjs` |
| `/kundli-making/`, `/kundli-milan/`, `/astrology-consultation/` | `_tools/pages.mjs` |

After any edit, run `node _tools/build.mjs` and commit everything it changes. It regenerates the pages above (other than `index.html`) and `sitemap.xml`, so do not edit those by hand.

Each language has its own address so that Google can index it. Keep `googlea931117d2553e495.html`: it proves ownership to Google Search Console.

## Before you deploy
The site is already set up with the real contact number: **+91 77988 48859**. If it ever changes, replace both `917798848859` and `77988 48859` in `index.html` and everything in `_tools/`, then run the build.

## Deploy options

### Vercel
1. Go to vercel.com → **Add New Project** → **Deploy without Git** (or drag-and-drop).
2. Drag the folder containing `index.html` into the upload area.
3. Deploy — you'll get a `*.vercel.app` URL instantly. Add a custom domain under Project → Settings → Domains if you have one.

### GitHub Pages
1. Create a new GitHub repo, upload all the files to the root.
2. Go to **Settings → Pages** → set Source to the `main` branch, root folder.
3. Your site goes live at `https://<username>.github.io/<repo-name>/`.

### GoDaddy (or any shared hosting / cPanel)
1. Log in to GoDaddy hosting → **File Manager** (or connect via FTP).
2. Upload all the files and folders into the `public_html` folder (this is your domain's root).
3. Visit your domain — it will load automatically since `index.html` is the default file name.

### Azure Static Web Apps
1. In the Azure Portal, create a **Static Web App** resource.
2. Choose "Other" as the deployment source (no GitHub needed) and use the Azure CLI or Static Web Apps CLI (`swa deploy`) pointing at the folder with `index.html`.
3. Alternatively, push the file to a GitHub repo and connect it during Static Web App creation for automatic deploys.

### Netlify (bonus option)
Drag the folder onto app.netlify.com/drop — same as Vercel, live in seconds.

## Notes
- Links start with `/`, so the site must sit at the root of its domain, not in a subfolder.
- The page is fully responsive and works without JavaScript frameworks, so it will load fast on any plan, including the cheapest shared hosting.
- If you want a custom domain (e.g. `sudhirkarmarkar.com`), buy it from GoDaddy or any registrar and point its DNS/nameservers to whichever host you choose above — each platform's dashboard has a "Domains" section with exact instructions.
