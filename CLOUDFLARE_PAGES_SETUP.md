# Deploy through Cloudflare Pages

1. Sign in to https://dash.cloudflare.com/ and open **Workers & Pages**.
2. Select **Create application** → **Continue to Pages** → **Import an existing Git repository**.
3. Authorize your own GitHub account and choose `byongdae123-sketch/byongdae123-sketch.github.io`.
4. **Production branch:** `main`; **Framework preset:** None; **Build command:** `exit 0` (or blank); **Build output directory:** `.`; **Root:** repository root.
5. Deploy to the available `<project-name>.pages.dev` address.
6. Check the home page, CV, research, publications, service, images, and links. Once the new address is live, replace the former GitHub canonical URLs and sitemap with the confirmed Cloudflare address.

No Cloudflare connection or active deployment is implied by these instructions. Existing GitHub Pages continues during the transition.
Official instructions: https://developers.cloudflare.com/pages/get-started/git-integration/
