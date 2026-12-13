# Priyank Sen — Portfolio

A static portfolio with no build step or runtime dependencies. Open `index.html`
in a browser, or serve this directory with any static web server.

- `index.html` — page content, base styles, and interactions
- `assets/refinements.css` — visual refinements and responsive layouts
- `profile-cutout.webp` — primary hero portrait
- `profile.jpeg` — portrait fallback
- `assets/` — project logos and site mark
- `assets/projects/` — archived generated alternatives and prompts; project cards use HTML/CSS interface previews

“How I work” uses scrolling chapters and a sticky visual on desktop, with
a simple timeline on mobile. Motion respects the reduced-motion setting.

The page supports direct section links, keyboard navigation, reduced motion,
and readable content when JavaScript is disabled. Deploy the complete directory
so the stylesheet and image assets are included.

## Search visibility

The page includes a descriptive title and meta description, a single main heading,
structured `ProfilePage`, `Person`, and `WebSite` data, social sharing metadata
and a portrait preview, and a crawlable favicon. The project descriptions and core skills
are present in the HTML, including when JavaScript is disabled. `robots.txt`
allows crawling and points to `sitemap.xml`.

### Production configuration

The canonical address is **https://priyank-sen.vercel.app/**. Search metadata is
focused on recruiters looking for a React and Django full-stack developer.
If the production address changes, update these together:

- The `rel="canonical"` link and `og:url` in `index.html`.
- Absolute `url` and `@id` values in the JSON-LD and the `Person` image URL.
- `og:image` and `twitter:image`, currently the public `profile.jpeg` URL.
- The root `sitemap.xml` containing the canonical home page URL. This is a
  single-page site: section fragments such as `#work` are not separate pages.
- The `Sitemap:` line in the root `robots.txt` pointing to that sitemap.

`vercel.json` permanently redirects `/index.html` to `/` on Vercel. Keep the
production page publicly accessible without login or a `noindex` header. Deploy
the changed files to the existing Vercel project before requesting indexing;
the local server does not update the public site.

### After deployment

1. Add **https://priyank-sen.vercel.app/** as a **URL-prefix property** in
   [Google Search Console](https://search.google.com/search-console/about).
   The verification file supplied in Search Console is
   `google6258aa1bb57791c8.html`; it is included at the site root. Once it is live,
   click **Verify** in Search Console and keep the file deployed afterward. If you
   later use a custom domain, DNS verification is also available.
2. Open the live home page, `robots.txt`, and `sitemap.xml`; confirm they return
   successfully and identify the same canonical address.
3. Submit **https://priyank-sen.vercel.app/sitemap.xml** in Search Console, then inspect the canonical home page,
   test the live URL, and request indexing.
4. Check the live structured data with Google's [Rich Results Test](https://search.google.com/test/rich-results)
   and mobile performance with [PageSpeed Insights](https://pagespeed.web.dev/).
5. Link the portfolio from your GitHub profile, LinkedIn profile, and other
   relevant profiles you control. Add substantial project case studies as you
   develop them: explain the problem, your contribution, technical decisions,
   and verified outcomes. Give each future case study its own URL and metadata.
6. Monitor indexing and search queries in Search Console. Use actual impressions
   and clicks to guide future content changes.

Google's [SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
explains these practices. Technical SEO helps search engines understand the site;
it does not guarantee a ranking. [Crawling can take days to weeks](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl),
and requesting indexing does not guarantee inclusion.
