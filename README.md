# Forvanta Solutions website

The Forvanta Solutions portfolio site: a static site (HTML, CSS and JavaScript in `index.html`) with no build step. The files at the root of this repo are ready to deploy as they are.

## What's here
- `index.html`: the whole site
- `404.html`: shown for wrong links, then sends visitors home
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`: browser and home-screen icons
- `og-image.png`: share preview for WhatsApp, Facebook and LinkedIn
- `robots.txt`, `sitemap.xml`: help search engines find the site
- `_headers` (Netlify) and `vercel.json` (Vercel): security headers, applied automatically
- `docs/LAUNCH-GUIDE.md`: hosting, domain and post-launch steps
- `docs/SITE-GUIDE.md`: how the site is organised and how to edit it

## Deploy
- **Netlify:** Add new site > Import from Git > pick this repo. Leave the build command empty and set the publish directory to `/`.
- **Vercel:** Add New > Project > import this repo. Framework preset "Other", no build command, output directory `/`.

Every push to `main` then redeploys the site.

## Domain
Everything assumes **https://forvanta.lk**. If you use a different domain, replace that address in `index.html`, `robots.txt` and `sitemap.xml`.

## Contact form
The form posts to Web3Forms. The `formKey` in the `CONFIG` block of `index.html` is a Web3Forms access key. It is public by design (it ships to every visitor's browser and can only send mail to the owner's inbox), so it is fine in this repo. To stop other sites using it, restrict it to your domain in the Web3Forms dashboard.
