> **Audit checklist — reference only. Read `docs/ai/checklists/README.md` before using it.**
> The rule files in `docs/ai/*.md` and `AGENTS.md` **override** anything in this file.
> - Commands here that touch a database, production, cloud resources or user data **MUST NOT** be run without the user's permission (`SECURITY.md` §1).
> - "Read every file" means every file **relevant to the audit scope** the user approved.
> - Findings are **reported**, not fixed, unless the user asks for fixes.
> - Tool, framework and version names are examples, not facts about this project.

# Universal SEO Audit Checklist

A comprehensive, framework-agnostic SEO audit checklist for web applications. Designed to be used by developers, QA engineers, or fed directly to a local LLM for automated auditing.

## How to Use

1. Work through each section, checking off items as you verify them.
2. Mark items as `[x]` when passing, `[ ]` when not yet checked, and `[!]` for failures needing attention.
3. Sections marked "(if applicable)" can be skipped if they do not apply to your project.
4. See **Appendix B** for a ready-made prompt template you can paste into a local LLM along with your page HTML/URL to get an automated audit.

---

## 1. Meta Tags

### Title Tag
- [ ] Every page has a unique `<title>` tag
- [ ] Title is between 50-60 characters
- [ ] Primary keyword appears near the beginning of the title
- [ ] Title accurately describes the page content
- [ ] Title does not duplicate another page's title
- [ ] Title uses a consistent format (e.g., "Page Title | Brand")
- [ ] Title avoids keyword stuffing
- [ ] Title is compelling and encourages clicks

### Meta Description
- [ ] Every page has a unique `<meta name="description">` tag
- [ ] Description is between 150-160 characters
- [ ] Description contains the primary keyword naturally
- [ ] Description includes a clear call-to-action or value proposition
- [ ] Description does not duplicate another page's description
- [ ] Description accurately summarizes the page content

### Viewport & Charset
- [ ] `<meta name="viewport" content="width=device-width, initial-scale=1">` is present
- [ ] `<meta charset="UTF-8">` (or equivalent) is present and appears before `<title>`
- [ ] Viewport does not disable user scaling (`maximum-scale=1` or `user-scalable=no` are avoided)

### Canonical Tag
- [ ] Every page has a `<link rel="canonical">` tag
- [ ] Canonical URL is an absolute URL (not relative)
- [ ] Canonical URL uses the preferred protocol (HTTPS)
- [ ] Canonical URL uses the preferred domain (www vs non-www)
- [ ] Self-referencing canonicals are present on non-duplicate pages
- [ ] Canonical does not point to a redirected URL
- [ ] Canonical does not point to a 404 page
- [ ] Paginated pages have correct canonical handling

### Robots Meta Tag
- [ ] `<meta name="robots">` is set appropriately per page
- [ ] Pages that should not be indexed use `noindex`
- [ ] Pages with links that should not pass equity use `nofollow`
- [ ] No accidental `noindex` on important pages
- [ ] `X-Robots-Tag` HTTP header is used correctly where needed

### Open Graph Tags
- [ ] `og:title` is present and descriptive
- [ ] `og:description` is present and compelling
- [ ] `og:image` is present and points to a valid image
- [ ] `og:image` dimensions are at least 1200x630 pixels
- [ ] `og:url` matches the canonical URL
- [ ] `og:type` is set (e.g., `website`, `article`)
- [ ] `og:site_name` is present
- [ ] `og:locale` is set correctly

### Twitter Card Tags
- [ ] `twitter:card` is set (e.g., `summary_large_image`)
- [ ] `twitter:title` is present (or falls back to `og:title`)
- [ ] `twitter:description` is present (or falls back to `og:description`)
- [ ] `twitter:image` is present (or falls back to `og:image`)
- [ ] `twitter:site` contains the brand's Twitter handle
- [ ] `twitter:creator` is set where appropriate

---

## 2. Structured Data

### JSON-LD Implementation
- [ ] Structured data uses JSON-LD format (recommended by Google)
- [ ] JSON-LD script is placed in `<head>` or `<body>`
- [ ] JSON-LD is valid according to Google's Rich Results Test
- [ ] JSON-LD is valid according to Schema.org validator
- [ ] No duplicate structured data blocks for the same entity
- [ ] `@context` is set to `https://schema.org`

### Schema.org Types
- [ ] **Organization** schema on homepage (name, logo, URL, contact, social profiles)
- [ ] **WebSite** schema with `SearchAction` if site has search
- [ ] **WebPage** schema on all pages
- [ ] **BreadcrumbList** schema on pages with breadcrumb navigation
- [ ] **Article** / **BlogPosting** schema on blog/news content
- [ ] **Product** schema on product pages (name, image, price, availability, reviews)
- [ ] **FAQ** schema on FAQ pages or sections
- [ ] **HowTo** schema on instructional content
- [ ] **Event** schema on event pages
- [ ] **LocalBusiness** schema if applicable (address, hours, phone)
- [ ] **Person** schema on author/team pages
- [ ] **VideoObject** schema on pages with video content
- [ ] **ImageObject** schema where rich image results are desired
- [ ] **Review** / **AggregateRating** schema where reviews exist
- [ ] **SiteNavigationElement** for main navigation
- [ ] **ContactPage** schema on the contact page

### Structured Data Quality
- [ ] All required properties are present for each schema type
- [ ] All recommended properties are present where data is available
- [ ] No warnings in Google's Rich Results Test
- [ ] Image URLs in structured data are absolute and accessible
- [ ] Prices and currency are formatted correctly
- [ ] Dates use ISO 8601 format
- [ ] Structured data reflects visible page content (no hidden/misleading data)

---

## 3. URL Structure

### Clean URLs
- [ ] URLs are human-readable and descriptive
- [ ] URLs do not contain query parameters for primary content pages
- [ ] URLs use hyphens (`-`) as word separators, not underscores (`_`)
- [ ] URLs are entirely lowercase
- [ ] URLs do not contain special characters or encoded spaces
- [ ] URLs do not contain unnecessary IDs or session parameters
- [ ] URLs are as short as practical while remaining descriptive

### Trailing Slashes
- [ ] Trailing slash usage is consistent across the entire site
- [ ] Both versions (with and without trailing slash) do not coexist as separate URLs
- [ ] One version redirects to the other via 301

### URL Hierarchy
- [ ] URL structure reflects the site hierarchy (e.g., `/category/subcategory/page`)
- [ ] Category and subcategory slugs are meaningful
- [ ] No more than 3-4 levels of nesting in URL paths
- [ ] URL path matches breadcrumb structure

### URL Hygiene
- [ ] No broken internal links (404 errors)
- [ ] No redirect chains (more than one hop)
- [ ] No redirect loops
- [ ] Old URLs redirect to new URLs via 301 (not 302)
- [ ] Parameter-based URLs are canonicalized or blocked from indexing
- [ ] Fragment identifiers (`#`) are not used for unique content
- [ ] URL does not exceed 2048 characters

---

## 4. Headings & Content

### Heading Structure
- [ ] Every page has exactly one `<h1>` tag
- [ ] `<h1>` contains the primary keyword for the page
- [ ] `<h1>` is unique across the site (no duplicate H1s on different pages)
- [ ] Heading hierarchy is logical (`<h1>` > `<h2>` > `<h3>`, no skipped levels)
- [ ] Headings are used for structure, not styling
- [ ] Subheadings (`<h2>`, `<h3>`) contain relevant secondary keywords
- [ ] No empty heading tags

### Content Quality
- [ ] Primary keyword appears in the first 100 words
- [ ] Keyword density is natural (1-2%, not stuffed)
- [ ] Content is at least 300 words for standard pages
- [ ] Long-form content pages are 1000+ words where appropriate
- [ ] Content is original and not duplicated from other pages or sites
- [ ] Content is up to date and accurate
- [ ] Content answers user intent for target search queries
- [ ] Content is written at an appropriate reading level (Flesch-Kincaid)
- [ ] Paragraphs are short (2-4 sentences) for readability
- [ ] Bullet points and numbered lists are used where appropriate
- [ ] Bold and italic formatting is used to highlight key points

### Internal Linking
- [ ] Every page is reachable within 3 clicks from the homepage
- [ ] Important pages have the most internal links pointing to them
- [ ] Anchor text is descriptive and keyword-relevant
- [ ] No orphan pages (pages with zero internal links pointing to them)
- [ ] Internal links use relative paths or absolute URLs consistently
- [ ] Internal links do not use `nofollow`
- [ ] Related content is cross-linked contextually
- [ ] Navigation includes links to all key category/section pages

### Duplicate Content
- [ ] No substantial duplicate content across pages
- [ ] Pagination does not create duplicate content issues
- [ ] Print-friendly versions are canonicalized or blocked
- [ ] URL parameters do not generate duplicate content
- [ ] WWW and non-WWW versions resolve to one (301 redirect)
- [ ] HTTP and HTTPS versions resolve to one (301 redirect)

---

## 5. Technical SEO

### Sitemap
- [ ] `sitemap.xml` exists at the root of the site
- [ ] Sitemap is referenced in `robots.txt`
- [ ] Sitemap is submitted to Google Search Console
- [ ] Sitemap contains only canonical, indexable URLs (200 status)
- [ ] Sitemap does not contain URLs blocked by `robots.txt`
- [ ] Sitemap does not contain `noindex` pages
- [ ] Sitemap does not exceed 50,000 URLs per file
- [ ] Sitemap file size does not exceed 50MB uncompressed
- [ ] Sitemap index file is used if multiple sitemaps exist
- [ ] `<lastmod>` dates are accurate and updated when content changes
- [ ] Image sitemap is present if images are important for search
- [ ] Video sitemap is present if video content exists
- [ ] Sitemap is generated automatically when content changes

### Robots.txt
- [ ] `robots.txt` exists at the root of the site
- [ ] `robots.txt` does not block important pages or resources
- [ ] `robots.txt` blocks admin, login, and private areas
- [ ] `robots.txt` does not block CSS or JavaScript files needed for rendering
- [ ] `robots.txt` references the sitemap location
- [ ] `robots.txt` uses correct syntax with no errors
- [ ] `robots.txt` file is accessible (returns 200 status)
- [ ] Crawl-delay directive is used only if necessary

### Redirects
- [ ] All redirects use 301 (permanent), not 302, unless temporary is intentional
- [ ] No redirect chains exist (A -> B -> C)
- [ ] No redirect loops exist
- [ ] Old/moved content URLs redirect to the most relevant current page
- [ ] Redirects preserve query parameters where needed
- [ ] HTTP to HTTPS redirect is in place site-wide
- [ ] Non-www to www (or vice versa) redirect is in place

### Error Handling
- [ ] Custom 404 page exists with helpful navigation
- [ ] 404 page returns a proper 404 HTTP status code (not a soft 404)
- [ ] 404 page includes search functionality
- [ ] 404 page links back to the homepage and key pages
- [ ] 410 status is used for permanently removed content
- [ ] 5xx errors are monitored and resolved promptly
- [ ] No soft 404s (pages returning 200 but showing error content)

### Pagination
- [ ] Paginated content uses `rel="next"` and `rel="prev"` (or equivalent)
- [ ] Each paginated page has a unique canonical URL
- [ ] "View All" page exists and is canonicalized if appropriate
- [ ] Paginated pages are accessible to crawlers
- [ ] Infinite scroll has crawlable paginated fallback

### Hreflang
- [ ] `hreflang` tags are present on all multilingual/multi-region pages
- [ ] `hreflang` values use correct ISO 639-1 language codes
- [ ] `hreflang` values use correct ISO 3166-1 Alpha 2 country codes where needed
- [ ] `x-default` hreflang is set for the default/fallback page
- [ ] Hreflang annotations are reciprocal (page A references page B and vice versa)
- [ ] Hreflang URLs are absolute
- [ ] Hreflang tags point to canonical URLs

### Crawl Budget
- [ ] Faceted navigation URLs are blocked or canonicalized
- [ ] Internal search result pages are blocked from crawling
- [ ] Low-value pages (tag archives, date archives) are managed
- [ ] Server response times are under 200ms for crawlers
- [ ] No excessive URL parameters generating infinite crawl paths

---

## 6. Performance & Core Web Vitals

### Largest Contentful Paint (LCP)
- [ ] LCP is under 2.5 seconds on mobile
- [ ] LCP is under 2.5 seconds on desktop
- [ ] LCP element is identified and optimized
- [ ] Hero images are preloaded with `<link rel="preload">`
- [ ] Above-the-fold images are not lazy-loaded
- [ ] Server response time (TTFB) is under 800ms
- [ ] Critical CSS is inlined or loaded with high priority
- [ ] Web fonts do not block LCP (use `font-display: swap` or `optional`)
- [ ] CDN is used for static assets
- [ ] Image CDN with automatic format negotiation is in place

### First Input Delay (FID) / Interaction to Next Paint (INP)
- [ ] FID is under 100ms
- [ ] INP is under 200ms
- [ ] JavaScript bundles are code-split and loaded on demand
- [ ] Long tasks (>50ms) on the main thread are broken up
- [ ] Third-party scripts are deferred or loaded asynchronously
- [ ] Event handlers are optimized and debounced where appropriate
- [ ] Web workers are used for heavy computation
- [ ] No layout thrashing from JavaScript DOM reads/writes

### Cumulative Layout Shift (CLS)
- [ ] CLS is under 0.1
- [ ] Images and videos have explicit `width` and `height` attributes
- [ ] Ad slots have reserved space
- [ ] Web fonts do not cause layout shifts (FOUT/FOIT managed)
- [ ] Dynamic content injected above the fold has reserved space
- [ ] No content shifts from late-loading CSS or JavaScript
- [ ] Skeleton screens or placeholders are used for async content

### Time to First Byte (TTFB)
- [ ] TTFB is under 800ms (ideally under 200ms)
- [ ] Server-side caching is in place
- [ ] Database queries are optimized
- [ ] CDN is configured for dynamic content where possible
- [ ] HTTP/2 or HTTP/3 is enabled
- [ ] Connection reuse (keep-alive) is enabled

### General Performance
- [ ] HTML is minified
- [ ] CSS is minified and unused CSS is removed
- [ ] JavaScript is minified, tree-shaken, and dead code is eliminated
- [ ] Gzip or Brotli compression is enabled for text-based assets
- [ ] Browser caching headers are set (`Cache-Control`, `ETag`)
- [ ] Critical rendering path is optimized
- [ ] Total page weight is under 3MB (ideally under 1.5MB)
- [ ] Number of HTTP requests is minimized
- [ ] DNS prefetch is used for external domains (`<link rel="dns-prefetch">`)
- [ ] Preconnect is used for critical third-party origins (`<link rel="preconnect">`)
- [ ] Resource hints (`prefetch`, `prerender`) are used for likely next navigations
- [ ] No render-blocking resources in `<head>` (CSS/JS deferred or async)
- [ ] Lighthouse performance score is 90+ on mobile

---

## 7. Mobile SEO

### Mobile-First Indexing
- [ ] Mobile version has the same content as desktop version
- [ ] Mobile version has the same structured data as desktop
- [ ] Mobile version has the same meta tags as desktop
- [ ] Mobile version has the same internal links as desktop
- [ ] Mobile version has the same alt text on images

### Responsive Design
- [ ] Site uses responsive design (single URL for all devices)
- [ ] Viewport meta tag is correctly configured
- [ ] No horizontal scrolling on any mobile viewport
- [ ] Content is fully readable without zooming
- [ ] Tables are scrollable or reformatted for mobile
- [ ] Modals and popups are usable on mobile

### Touch & Interaction
- [ ] Tap targets are at least 48x48 CSS pixels
- [ ] Tap targets have at least 8px spacing between them
- [ ] Form inputs are large enough for touch interaction
- [ ] No hover-only interactions (everything is tap-accessible)
- [ ] Phone numbers are clickable (`tel:` links)
- [ ] Addresses link to maps

### Typography & Readability
- [ ] Base font size is at least 16px
- [ ] Line height is at least 1.5 for body text
- [ ] Text contrast ratio meets WCAG AA (4.5:1 for body text)
- [ ] No text is embedded in images
- [ ] Content width does not exceed the viewport

### Mobile Performance
- [ ] Mobile page load time is under 3 seconds on 3G
- [ ] Mobile Lighthouse score is 90+
- [ ] Touch interactions respond within 100ms
- [ ] Interstitials and popups comply with Google's guidelines
- [ ] App install banners do not cover content

---

## 8. Images

### Alt Text
- [ ] All `<img>` tags have an `alt` attribute
- [ ] Alt text is descriptive and concise (under 125 characters)
- [ ] Alt text includes relevant keywords naturally
- [ ] Decorative images use `alt=""` (empty alt)
- [ ] Alt text does not start with "image of" or "picture of"
- [ ] Complex images (charts, infographics) have detailed descriptions

### File Names
- [ ] Image file names are descriptive and keyword-rich
- [ ] File names use hyphens as separators
- [ ] File names are lowercase
- [ ] File names do not contain generic names like `IMG_1234.jpg`

### Compression & Format
- [ ] Images are compressed without visible quality loss
- [ ] WebP format is used with fallbacks for older browsers
- [ ] AVIF format is used where browser support exists
- [ ] SVG is used for icons and simple graphics
- [ ] Thumbnails are generated at correct dimensions (not scaled via CSS)
- [ ] No images are served at a resolution higher than displayed size

### Lazy Loading
- [ ] Images below the fold use `loading="lazy"`
- [ ] Above-the-fold images do NOT use `loading="lazy"`
- [ ] LCP image explicitly uses `loading="eager"` or no loading attribute
- [ ] `fetchpriority="high"` is set on the LCP image
- [ ] Lazy loading works correctly (images load before they enter viewport)

### Responsive Images
- [ ] `srcset` attribute is used for different screen densities
- [ ] `sizes` attribute is set correctly for responsive images
- [ ] `<picture>` element is used for art direction where needed
- [ ] Images serve appropriate sizes for mobile vs desktop

### Image Sitemap
- [ ] Important images are included in the image sitemap
- [ ] Image sitemap URLs are accessible
- [ ] Image captions and titles are included where available

---

## 9. Social Sharing

### Open Graph Completeness
- [ ] `og:title` is present on all shareable pages
- [ ] `og:description` is present on all shareable pages
- [ ] `og:image` is present on all shareable pages
- [ ] `og:url` is present and matches canonical
- [ ] `og:type` is set correctly per page type
- [ ] `og:site_name` is consistent across pages
- [ ] `og:locale` is set to the correct language/region
- [ ] `og:image:width` and `og:image:height` are specified
- [ ] `og:image:alt` is specified for accessibility

### Twitter Cards
- [ ] `twitter:card` type is appropriate (`summary_large_image` for most content)
- [ ] `twitter:site` is set to the brand account
- [ ] `twitter:creator` is set for authored content
- [ ] Twitter Card is validated using Twitter Card Validator
- [ ] Images meet Twitter's minimum dimensions (300x157 for summary_large_image)

### Share Images
- [ ] Default share image exists (1200x630 pixels)
- [ ] Share images are unique per page where possible
- [ ] Share images are compelling and include branding
- [ ] Share images have readable text (if text is included)
- [ ] Share images do not have important content in the outer 10% (safe zone)
- [ ] Images are under 5MB for Facebook, under 5MB for Twitter

### Social Preview Testing
- [ ] Facebook sharing debugger shows correct preview
- [ ] Twitter Card Validator shows correct preview
- [ ] LinkedIn Post Inspector shows correct preview
- [ ] Share previews are tested after cache clearing
- [ ] Dynamic pages generate correct OG tags for each URL

---

## 10. Indexing & Crawlability

### Google Search Console
- [ ] Site is verified in Google Search Console
- [ ] All site variants are verified (www, non-www, HTTP, HTTPS)
- [ ] Preferred domain is set
- [ ] Sitemap is submitted
- [ ] No manual actions or security issues flagged
- [ ] Index coverage report shows no unexpected errors
- [ ] Mobile Usability report shows no errors

### Index Coverage
- [ ] All important pages are indexed (check `site:` query)
- [ ] No important pages excluded from index unexpectedly
- [ ] "Discovered - currently not indexed" pages are investigated
- [ ] "Crawled - currently not indexed" pages are investigated
- [ ] Excluded pages are intentionally excluded
- [ ] Index bloat is minimized (no low-value pages indexed)

### Crawl Errors
- [ ] No 5xx server errors in crawl reports
- [ ] 404 errors are reviewed and resolved (redirect or remove links)
- [ ] DNS errors are resolved
- [ ] Crawl rate is not throttled unnecessarily
- [ ] Crawl stats show healthy crawl patterns

### JavaScript Rendering
- [ ] Critical content is present in server-rendered HTML (SSR/SSG)
- [ ] JavaScript-rendered content is indexed by Google (test with URL Inspection)
- [ ] Content is accessible with JavaScript disabled (or SSR fallback exists)
- [ ] Client-side routing provides unique URLs for each page
- [ ] Single-page app implements proper history API navigation
- [ ] Pre-rendering or dynamic rendering is configured for JS-heavy pages
- [ ] Google can access all JavaScript and CSS resources

### Dynamic Rendering
- [ ] Dynamic rendering serves pre-rendered HTML to bot user agents (if used)
- [ ] Dynamic rendering output matches client-side rendered output
- [ ] Cloaking is avoided (same content for users and bots)

---

## 11. Security & Trust

### HTTPS
- [ ] Site is served entirely over HTTPS
- [ ] SSL/TLS certificate is valid and not expired
- [ ] Certificate covers all subdomains (wildcard or individual)
- [ ] HTTP to HTTPS redirect is in place (301)
- [ ] No mixed content warnings (HTTP resources on HTTPS pages)
- [ ] HSTS header is set (`Strict-Transport-Security`)
- [ ] HSTS includes `max-age` of at least 1 year (31536000)
- [ ] HSTS includes `includeSubDomains` directive
- [ ] Site is added to the HSTS preload list (optional but recommended)

### Security Headers
- [ ] `Content-Security-Policy` header is set
- [ ] `X-Content-Type-Options: nosniff` header is set
- [ ] `X-Frame-Options: DENY` or `SAMEORIGIN` header is set
- [ ] `Referrer-Policy` header is set appropriately
- [ ] `Permissions-Policy` header restricts unnecessary browser features
- [ ] `X-XSS-Protection` header is set (for legacy browser support)

### Trust Signals
- [ ] Privacy policy page exists and is linked from footer
- [ ] Terms of service page exists and is linked from footer
- [ ] Contact information is easily accessible
- [ ] About page provides author/company credentials
- [ ] Physical address is listed where applicable
- [ ] Cookie consent banner is present where legally required
- [ ] GDPR/CCPA compliance is implemented where required

---

## 12. Local SEO (if applicable)

### Google Business Profile
- [ ] Google Business Profile is claimed and verified
- [ ] Business name is accurate and consistent
- [ ] Address is complete and accurate
- [ ] Phone number is correct and uses local format
- [ ] Business hours are set and kept up to date
- [ ] Business category is correctly selected
- [ ] Business description is complete and keyword-optimized
- [ ] Photos are uploaded (logo, cover, interior, exterior, products)
- [ ] Posts are published regularly
- [ ] Q&A section is monitored and answered

### NAP Consistency
- [ ] Name, Address, Phone (NAP) is identical across all listings
- [ ] NAP on website matches Google Business Profile exactly
- [ ] NAP is crawlable text, not embedded in images
- [ ] NAP appears on every page (usually in footer)
- [ ] NAP is marked up with LocalBusiness schema

### Local Citations
- [ ] Business is listed on major directories (Yelp, Yellow Pages, etc.)
- [ ] All directory listings have consistent NAP
- [ ] Industry-specific directories are targeted
- [ ] Duplicate listings are merged or removed

### Reviews
- [ ] Google reviews are monitored and responded to
- [ ] Review schema markup displays aggregate ratings
- [ ] Review acquisition strategy is in place
- [ ] Negative reviews are addressed professionally
- [ ] Review count and rating are competitive for the market

---

## 13. International SEO (if applicable)

### Hreflang Implementation
- [ ] `hreflang` tags are present on all multilingual pages
- [ ] Language codes are correct (ISO 639-1)
- [ ] Country codes are correct where used (ISO 3166-1 Alpha 2)
- [ ] `x-default` is set for the default/fallback version
- [ ] Hreflang annotations are reciprocal between all language versions
- [ ] Hreflang is implemented consistently (HTML tags, HTTP headers, or sitemap)
- [ ] All hreflang URLs return 200 status codes
- [ ] Hreflang URLs point to canonical versions

### Language & Region Targeting
- [ ] Language subdirectories (`/en/`, `/fr/`) or subdomains (`en.example.com`) are used
- [ ] Google Search Console has correct international targeting settings
- [ ] `Content-Language` HTTP header is set correctly
- [ ] `<html lang="xx">` attribute is set correctly per page

### Content Localization
- [ ] Content is professionally translated (not machine-translated only)
- [ ] Currency, date formats, and units are localized
- [ ] Images and media are culturally appropriate for each market
- [ ] Local phone numbers and addresses are provided per region
- [ ] Legal content (privacy policy, terms) is localized
- [ ] Right-to-left (RTL) layout is supported for RTL languages
- [ ] Translated URLs/slugs are used where possible
- [ ] Internal links point to the same language version

---

## Appendix A: Essential Tools

| Tool | Purpose | URL |
|------|---------|-----|
| Google Search Console | Index coverage, crawl errors, performance | https://search.google.com/search-console |
| Google Lighthouse | Performance, accessibility, SEO audit | Built into Chrome DevTools |
| PageSpeed Insights | Core Web Vitals field + lab data | https://pagespeed.web.dev |
| Google Rich Results Test | Validate structured data | https://search.google.com/test/rich-results |
| Schema.org Validator | Validate Schema.org markup | https://validator.schema.org |
| Facebook Sharing Debugger | Test Open Graph tags | https://developers.facebook.com/tools/debug |
| Twitter Card Validator | Test Twitter Card tags | https://cards-dev.twitter.com/validator |
| LinkedIn Post Inspector | Test LinkedIn share preview | https://www.linkedin.com/post-inspector |
| Screaming Frog SEO Spider | Crawl site for technical issues | https://www.screamingfrog.co.uk/seo-spider |
| Ahrefs Webmaster Tools | Backlinks, site audit (free tier) | https://ahrefs.com/webmaster-tools |
| Web.dev Measure | Core Web Vitals lab testing | https://web.dev/measure |
| Chrome UX Report (CrUX) | Real-world Core Web Vitals data | https://developer.chrome.com/docs/crux |
| Robots.txt Tester | Validate robots.txt rules | Google Search Console > robots.txt Tester |
| Mobile-Friendly Test | Check mobile usability | https://search.google.com/test/mobile-friendly |
| HSTS Preload | Check and submit HSTS preload status | https://hstspreload.org |
| Security Headers | Scan HTTP security headers | https://securityheaders.com |
| SSL Labs | Test SSL/TLS configuration | https://www.ssllabs.com/ssltest |

---

## Appendix B: Local LLM Prompt Template for SEO Audit

Use the following prompt template to feed your page source or URL to a local LLM for an automated audit. Adjust the sections as needed for your project.

```
You are an SEO auditor. Analyze the following web page and provide a detailed audit report.

PAGE URL: [paste URL here]
PAGE HTML: [paste full HTML source here, or provide a summary of key elements]

Audit the page against the following checklist and report:
1. PASS/FAIL status for each item
2. Specific issues found
3. Priority (Critical / High / Medium / Low) for each issue
4. Recommended fix for each issue

CHECKLIST SECTIONS:
- Meta Tags: title, description, viewport, charset, canonical, robots, OG tags, Twitter cards
- Structured Data: JSON-LD presence, Schema.org types, validity
- URL Structure: clean URLs, hyphens, lowercase, trailing slashes
- Headings & Content: H1 count, heading hierarchy, keyword placement, internal links
- Technical SEO: sitemap, robots.txt, redirects, 404 handling
- Performance: image optimization, lazy loading, render-blocking resources
- Mobile SEO: responsive design, tap targets, font size, viewport
- Images: alt text, file names, compression, formats, srcset
- Social Sharing: OG tags, Twitter cards, share images
- Indexing: JavaScript rendering, crawlability, canonical consistency
- Security: HTTPS, mixed content, security headers
- Local SEO (if applicable): LocalBusiness schema, NAP consistency
- International SEO (if applicable): hreflang, language targeting

OUTPUT FORMAT:
For each section, provide:
### [Section Name]
| # | Check | Status | Issue | Priority | Fix |
|---|-------|--------|-------|----------|-----|

End with a summary:
- Total checks: X
- Passed: X
- Failed: X
- Top 5 critical fixes

Be specific, actionable, and reference line numbers or element selectors where possible.
```
