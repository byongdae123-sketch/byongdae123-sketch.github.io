# Byeongdae Bae — Academic Website

Independent, English-language academic homepage for **Byeongdae Bae**, Associate Professor of Ethics Education at Kangwon National University.

## Contents

- `index.html` — homepage and overview
- `research.html` — research interests
- `publications.html` — books, journal publications (only verified bibliographic details)
- `academic-service.html` — editorial roles
- `cv.html` — academic profile and contact
- `404.html` — error page
- `assets/style.css` — responsive design
- `assets/main.js` — mobile navigation and dynamic footer year
- `assets/favicon.svg` — monogram favicon
- `robots.txt`, `sitemap.xml` — indexing

No installation, build tool, external JavaScript library, or paid subscription is required.

## Primary site: Cloudflare Pages

- Public address: https://byeongdae-bae.pages.dev/
- Cloudflare project: `byeongdae-bae`, connected to this GitHub repository, production branch `main`.
- Edit the GitHub repository, then Cloudflare Pages automatically redeploys the latest commit.
- The former GitHub Pages address remains an alternate host; canonical links and XML sitemap now point to Cloudflare Pages.
- See `CLOUDFLARE_PAGES_SETUP.md` for deployment settings.

## Legacy GitHub Pages deployment (alternate)

1. Create a **public** repository named `byongdae123-sketch.github.io` on your GitHub account. Initialize with a README to create the `main` branch.
2. Upload the **contents of this folder** (not the folder itself) into the repository root using `Add file > Upload files`, or use the connected ChatGPT GitHub tools to add them after the repository exists.
3. Open repository `Settings > Pages > Build and deployment`.
4. Set **Source: Deploy from a branch**, **Branch: main**, **Folder: /(root)** and save.
5. Visit `https://byeongdae-bae.pages.dev/` after GitHub finishes deploying.

## Before promoting the URL

- Check your academic affiliation, rank, degree, book title, and professional email.
- The journal-article list is intentionally provisional; insert complete verified bibliographic references and DOI links before claiming a complete publication record.
- Optionally add a professional photo, CV PDF, ORCID, and Google Scholar link when those are confirmed.
- If the primary website domain changes, update canonical and sitemap URLs accordingly.

## Editing

Open the appropriate `.html` file in GitHub, click the pencil icon, edit, and commit. The site will automatically refresh following deployment. All pages use the same `assets/style.css` stylesheet.

Generated in November 2026. Independent academic website, original design inspired by the clean hierarchy of modern faculty webpages (not copied from the Academic Pages Jekyll template).