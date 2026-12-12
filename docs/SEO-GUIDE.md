# SEO: what's done and what to do after launch

## Done in the site
- **A real page for every service.** Each one has its own address, so Google can list them separately:
  - `/websites/`
  - `/software/`
  - `/apps/`
  - `/care/`
  - `/prices/`
  - `/contact/`

  Every page loads with its own content already in the HTML. The doors, the walk-through and the Back button work exactly as before. Old `#websites`-style links still work and switch to the new address.
- **Search titles and descriptions.** Each page has its own title and description, written around what people search for. For example, "Website design and development in Sri Lanka" and "Mobile app development in Sri Lanka".
- **Business details for Google (structured data).**
  - Every page describes Forvanta as a professional service in Sri Lanka, with the phone, email, WhatsApp, services and starting price.
  - Each service page adds a service description, a breadcrumb and its questions and answers.
- **Link previews.** Each page has its own title, description, address and preview picture when shared on WhatsApp, Facebook or LinkedIn.
- **Finding the pages.**
  - `sitemap.xml` lists all 7 pages.
  - `robots.txt` lets every search engine in and points to the sitemap.
  - `llms.txt` gives AI assistants a plain summary of the business and its pages.
- **Headings and labels.** Every page has one main heading. The contact page got one, and the "Back to the doors" button now has a label for screen readers on phones.
- **Speed.** Lighthouse, mobile, tested before going live:

  | Page | Performance | SEO | Best practices | Accessibility |
  |---|---|---|---|---|
  | Home | 94 | 100 | 100 | 96 |
  | Mobile apps | 89 | 100 | 100 | 96 |

  Netlify compresses the files, so the live site should load faster than the local test did.

## After the site is live (needs the real address)
1. **Google Search Console** (search.google.com/search-console).
   1. Add the domain and verify it with the DNS record it gives you.
   2. Submit `https://forvanta.lk/sitemap.xml`.
   3. Use "URL inspection" to request indexing for each of the 7 pages.
2. **Bing Webmaster Tools** (bing.com/webmasters): sign in and import the site from Search Console. It takes one click and also covers DuckDuckGo and Yahoo.
3. **Google Business Profile** (business.google.com). This is the biggest win for "near me" searches.
   1. Create the profile as a *service-area business*, so no shop address is shown.
   2. Pick a category such as "Software company" or "Website designer".
   3. Add the WhatsApp number, the website, your services and a few photos.
   4. Ask real clients for reviews.
4. **Check the results.**
   - Run each page through the Rich Results Test (search.google.com/test/rich-results) and PageSpeed Insights (pagespeed.web.dev).
   - Share a page link on WhatsApp to see the preview.
5. **Social profiles.** Send me the links to your Instagram, Facebook and LinkedIn pages. I'll add them to the site's business details, so Google connects them to Forvanta.
6. **Keep adding real work.** When a project finishes, replace the "Open slot" card with a short case study. Real projects are what make the pages rank and convert.

## If the domain isn't forvanta.lk
Every address assumes `https://forvanta.lk`. If you buy a different domain, tell me and I'll rebuild with that address. Otherwise, change `SITE` in the build and redeploy.

## Note
Google now shows FAQ rich results only for a few government and health sites. The questions-and-answers markup still helps Google and AI assistants understand the pages, but don't expect a FAQ dropdown in results.
