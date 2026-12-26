# SMART DESIGN — GitHub Pages Deployment

Free static hosting with Google AdSense placeholders already prepared.

## Step 1: Upload to GitHub Pages (2 Minutes)
1. Create a free account at https://github.com if you don't have one.
2. Click **New repository** → name it `smart-design` → set visibility to **Public** → click **Create repository**.
3. Click **uploading an existing file** → drag and drop all files from this folder (`index.html`, `ads.txt`, `.nojekyll`, `README.md`) → click **Commit changes**.
4. Go to **Settings → Pages**.
5. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
6. After ~1 minute, your free website will be live at:
   `https://<your-username>.github.io/smart-design/`

## Step 2: Connect a Custom Domain (Recommended for AdSense)
1. Buy a domain (`.com` or `.in`).
2. In **Settings → Pages → Custom domain**, enter your domain and enable **Enforce HTTPS**.
3. Point your domain's DNS records to GitHub Pages (A records or CNAME).

## Step 3: Activate Google AdSense
1. Apply at https://www.google.com/adsense/ with your live domain.
2. Replace `pub-XXXXXXXXXXXXXXXX` in **`ads.txt`** with your real Publisher ID.
3. In **`index.html`**, uncomment the `<script async src="https://pagead2.googlesyndication.com/...">` tag inside `<head>` and replace `ca-pub-XXXXXXXXXXXXXXXX` with your Publisher ID.
4. After approval, replace the `Advertisement Space` div with your responsive AdSense `<ins class="adsbygoogle">` unit.
