# Launching forvanta's website

## What's in the zip
`forvanta-site.zip` has everything ready to upload:
- `index.html`, the site
- `favicon.svg`, `favicon-32.png` and `apple-touch-icon.png`: the browser tab and phone home-screen icons
- `og-image.png`: the picture shown when the link is shared on WhatsApp, Facebook or LinkedIn
- `robots.txt` and `sitemap.xml`: help Google find the site
- `404.html`: shown for wrong links, then sends visitors back home
- `_headers` (Netlify) and `vercel.json` (Vercel): security settings that are applied automatically

Everything assumes the address will be **https://forvanta.lk**. If you pick a different domain, replace that address in `index.html`, `robots.txt` and `sitemap.xml`. It takes a minute, or I can do it for you.

## Step 1: put it online for free (Netlify, about 5 minutes)
1. Unzip `forvanta-site.zip` on your laptop. You'll get a folder called `forvanta-site`.
2. Go to https://app.netlify.com/drop and sign up with your Google account (forvanta.solutions@gmail.com).
3. Drag the `forvanta-site` **folder** onto the page.
4. You get a free address ending in `.netlify.app`. Open it and check the site.
5. Under **Project configuration > Change project name**, rename it to something like `forvanta` so the address is `forvanta.netlify.app`.

To update the site later, open the project, go to **Deploys**, and drag the new folder onto the page again.

## Step 2: get a domain
| Option | Price | Where |
|---|---|---|
| **forvanta.lk** | LKR 5,000 for 1 year, LKR 20,000 for 5 years (includes VAT) | LK Domain Registry, domains.lk |
| forvanta.com.lk | LKR 1,000 for 1 year | domains.lk |
| forvanta.com | about USD 10 to 15 a year (rough figure, check before buying) | Cloudflare Registrar, Namecheap, Porkbun |

**My suggestion:** use **forvanta.lk**. It tells Sri Lankan customers straight away that you're local. Buy the .com too if it's free and you can afford it, and point it at the same site, because exporters' overseas buyers often type .com.

## Step 3: connect the domain to Netlify
1. In Netlify, open the project, go to **Domain management**, choose **Add a domain**, and type `forvanta.lk`.
2. Netlify shows the DNS records to add. Usually that's an `A` record pointing to Netlify's address and a `CNAME` for `www` pointing to `forvanta.netlify.app`.
3. Add those records in your domain's DNS settings at the registrar (domains.lk or wherever you bought it).
4. The domain can take a few minutes to a day to start working. Netlify turns on the secure padlock (HTTPS) by itself.

## Step 4: after it's live
- **Web3Forms:** log in at web3forms.com with the account that owns the form key, and look for the setting that allows only your domain. This stops other sites from using your key. If the setting needs a paid plan, the key is still safe, because it can only send to your inbox.
- **Test the contact form** once on the live site. It should arrive in your Gmail.
- **Google:** add the site in Google Search Console (search.google.com/search-console) and submit `https://forvanta.lk/sitemap.xml`. Also link the website from your Google Business Profile.
- **Share test:** paste the link into WhatsApp and check that the preview picture appears.

## Vercel instead of Netlify
Go to https://vercel.com, sign up, choose **Add New > Project**, and upload the folder. `vercel.json` adds the same security settings.

Sources: [LK Domain Registry prices](https://www.domains.lk/domain-name-registration/domain-payments/), [Netlify Drop quickstart](https://docs.netlify.com/start/quickstarts/netlify-drop-quickstart/)
