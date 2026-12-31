# Technical SEO Checklist

A practical checklist for technical SEO audits, with copy-and-edit JSON-LD schema templates and `robots.txt` examples.

**Priority:** 🔴 fix first · 🟡 important · 🟢 improvement

## 1. Crawling

- [ ] 🔴 `robots.txt` does not block important pages, CSS or JavaScript
- [ ] 🔴 Important pages return HTTP 200
- [ ] 🔴 No widespread server errors (5xx) in Search Console crawl stats
- [ ] 🟡 Internal links point to final URLs, not redirects or 404s
- [ ] 🟡 Redirect chains and loops are removed
- [ ] 🟡 Important pages have at least one internal link (no orphans)
- [ ] 🟢 Filter, sort and internal search URLs do not create endless crawl paths

## 2. Indexing

- [ ] 🔴 No accidental `noindex` in meta robots or the `X-Robots-Tag` header
- [ ] 🔴 Pages with `noindex` are not also blocked in `robots.txt` (Google must crawl them to see it)
- [ ] 🔴 One preferred version: HTTPS, and either www or non-www, with 301s from the rest
- [ ] 🟡 Indexable pages have a self-referencing canonical
- [ ] 🟡 Canonical URLs return 200 and are indexable
- [ ] 🟡 Missing pages return a real 404 or 410, not a soft 404
- [ ] 🟡 Search Console "Page indexing" report reviewed

## 3. XML sitemap

- [ ] 🟡 Contains only canonical, indexable, 200-status URLs
- [ ] 🟡 Submitted in Search Console and listed in `robots.txt`
- [ ] 🟡 Each file is within 50,000 URLs and 50 MB uncompressed
- [ ] 🟢 `lastmod` changes only when the page really changes

## 4. Core Web Vitals

Measured at the 75th percentile of real visits.

| Metric | Good | Poor |
|---|---|---|
| LCP (loading) | ≤ 2.5 s | > 4 s |
| INP (responsiveness) | ≤ 200 ms | > 500 ms |
| CLS (visual stability) | ≤ 0.1 | > 0.25 |

- [ ] 🟡 Field data checked, not only a Lighthouse lab score
- [ ] 🟡 The LCP image is not lazy-loaded
- [ ] 🟡 Images and video have width and height set
- [ ] 🟡 Unused or heavy third-party scripts removed or deferred
- [ ] 🟢 Images served in WebP or AVIF at the right size

## 5. Mobile and rendering

- [ ] 🔴 Mobile pages have the same main content, links and structured data as desktop
- [ ] 🔴 Main content appears in the rendered HTML (check with URL Inspection)
- [ ] 🔴 Navigation uses real `<a href>` links
- [ ] 🟡 Viewport meta tag is set

## 6. On-page

- [ ] 🟡 Every indexable page has a unique, descriptive title
- [ ] 🟡 Key pages have a useful, unique meta description
- [ ] 🟡 Clear main heading and logical heading order
- [ ] 🟡 Descriptive anchor text on internal links
- [ ] 🟡 Informative images have alt text; decorative ones use `alt=""`

## 7. Structured data

- [ ] 🟡 Markup matches content that visitors can see
- [ ] 🟡 Passes the [Rich Results Test](https://search.google.com/test/rich-results) or [Schema Markup Validator](https://validator.schema.org/)
- [ ] 🟡 Ratings and reviews are real

Templates are in [`schema/`](schema). Replace every placeholder and remove properties you cannot fill in truthfully. Valid markup does not guarantee a rich result.

## 8. International (if relevant)

- [ ] 🔴 `hreflang` tags are reciprocal and include a self-reference
- [ ] 🔴 Valid codes, such as `en-GB` (not `en-UK`)
- [ ] 🟢 `x-default` set for the fallback page

## 9. Security

- [ ] 🔴 Valid HTTPS certificate on every used hostname
- [ ] 🟡 No mixed content
- [ ] 🟡 No issues in Search Console "Security issues" or "Manual actions"

## robots.txt examples

- [`robots/wordpress.txt`](robots/wordpress.txt)
- [`robots/block-staging.txt`](robots/block-staging.txt): staging sites only, never the live site

`robots.txt` controls crawling, not indexing. It also gives no privacy, so protect staging sites with a password.

## Related

[Technical SEO Audit Tool](https://github.com/asad6345/technical-seo-audit-tool): a Python crawler that automates several of these checks.

## Author

Designed by **Asad Sharif**, technical SEO specialist.
