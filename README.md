# Buy with Me — Amazing Deals

Responsive Amazon & Flipkart affiliate deals storefront built with pure HTML, CSS, and JavaScript (no build step or framework required).

## Files Inside

- `index.html` — Main website structure, modals, and SEO metadata
- `styles.css` — Full responsive design system (desktop 3-column grid + mobile layout)
- `deals-data.js` — All products, prices, specs, images, and **Amazon/Flipkart affiliate links**
- `app.js` — Search, store/category filters, sorting, photo gallery modal, saved wishlist, share link, and owner deal manager
- `assets/` — Optimized `.webp` product photos (10 images, ~324 KB total)

## 1. Add Your Real Affiliate Links

Open `deals-data.js` in any editor (VS Code, Notepad, etc.) and replace each `affiliateUrl` with your actual **Amazon Associates** or **Flipkart Affiliate** link:

```js
affiliateUrl: 'https://www.amazon.in/dp/YOUR_ASIN?tag=yourtag-21'
```

You can also click **Manage Deals** in the website footer to add/edit/delete deals in your browser and click **Export JSON** to save a backup.

> **Tip:** To update the default deals permanently for all visitors, edit `deals-data.js` and re-upload it to your hosting.

## 2. Make the Website Live (Free Options)

### Option A: Netlify Drop (Fastest — 30 seconds)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop) and sign in.
2. Drag and drop this folder (or `buy-with-me-website.zip`, which has `index.html` at the root).
3. Your site goes live immediately with a free HTTPS URL. You can connect a custom domain later in **Domain management**.

### Option B: GitHub Pages
1. Create a new public GitHub repository (e.g. `buy-with-me`).
2. Upload all files from this folder (`index.html`, `styles.css`, `deals-data.js`, `app.js`, and `assets/`).
3. Go to **Settings → Pages → Build and deployment → Deploy from a branch** → select `main` and `/ (root)` → **Save**.

### Option C: Vercel
1. Go to [vercel.com/new](https://vercel.com/new).
2. Import your GitHub repository containing these files (Framework Preset: **Other**, no build command).
3. Click **Deploy**.

## 3. Run Locally on Your Computer

Open a terminal inside this folder and run:

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173` in your browser.
