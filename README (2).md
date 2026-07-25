# Test Prep Plus LLC — Website

A single-file static website (HTML/CSS/JS, no build step, no dependencies to install).

## Files
- `index.html` — the entire site (must keep this exact filename for GitHub Pages to find it)

## How to upload to GitHub

1. Go to [github.com](https://github.com) and click **New repository**.
   - Name it whatever you like, e.g. `test-prep-plus-website`
   - Set it to **Public** (required for free GitHub Pages)
   - Do NOT add a README/gitignore from GitHub's template picker — you already have your own.
2. On the new repo's page, click **uploading an existing file** (or drag-and-drop).
3. Drag `index.html` into the upload box, then click **Commit changes**.

## Turn it into a live website (GitHub Pages)

1. In your repo, go to **Settings → Pages** (left sidebar).
2. Under "Build and deployment" → **Source**, choose **Deploy from a branch**.
3. Branch: `main`, Folder: `/ (root)` → **Save**.
4. Wait 1–2 minutes, then refresh the page — GitHub will show your live URL, something like:
   `https://yourusername.github.io/test-prep-plus-website/`

## Using a real domain (e.g. testprepplusllc.com)

1. Buy the domain from any registrar (GoDaddy, Namecheap, Google Domains, etc.).
2. In the registrar's DNS settings, add:
   - Four **A records** for the root domain pointing to GitHub's IPs:
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - A **CNAME record** for `www` pointing to `yourusername.github.io`
3. Back in your repo's **Settings → Pages**, enter your custom domain in the "Custom domain" field and save.
4. Wait for DNS to propagate (can take up to 24 hrs, often much faster).

## Making edits later
Any time you want to change text, prices, or images, just edit `index.html` directly in GitHub (click the file → pencil/edit icon → Commit changes) and the live site updates automatically within a minute or two.

## Note on payments
The cart/checkout on this site collects orders but does not process real payments yet. To accept cards, you'll want to connect a payment processor (e.g. Stripe Checkout or Square) — that requires a small backend or a hosted checkout link, which isn't something GitHub Pages alone can run since it only serves static files.
