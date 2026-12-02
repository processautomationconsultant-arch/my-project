# SEO Audit: rulife.in

**Date:** 2 December 2026 · **Scope:** full audit · **Market:** e-commerce sales across India
**Data sources:** live crawl of all 144 sitemap URLs (raw HTML), robots.txt / sitemaps / llms.txt, HTTP header and redirect tests, WooCommerce and WordPress REST (read-only), DataForSEO Labs (Google India rankings, competitors, SERP snapshots). **Not available:** Google Search Console, field Core Web Vitals (PageSpeed API rate-limited; DataForSEO Lighthouse got a 403 from the CDN), backlink profile.

---

## 1. Summary

| | |
|---|---|
| **SEO health score** | **71 / 100** (moderate–strong; performance is provisional, see §2.5) |
| **Business type** | E-commerce (D2C food staples): WooCommerce, 8 products, 5 collections, 116 blog posts/recipes. Rank Math SEO, LiteSpeed Cache, Hostinger CDN. Migrated from Shopify (URL patterns `/products/`, `/collections/`, `/blogs/` kept). |
| **Single highest-leverage constraint** | **The site ranks for information, not for anything it sells.** Of 149 keywords Rulife ranks for in Google India, 145 point to blog posts. The product and collection pages rank for 4 keywords, the best at #19 ("super seed mix"). Head commercial terms (a2 ghee, bilona ghee, cold pressed mustard oil, wood pressed groundnut oil) are absent from the dataset entirely. Estimated organic traffic is about 535 visits/month, and almost none of it lands on a page with a buy button. |

**What's already good (keep it):** clean HTTPS with HSTS. Single-hop 301s from apex to www and from http to https. Shopify→WooCommerce redirects mostly in place. Every page returns 200 with a self-referencing canonical. Valid robots.txt and a Rank Math sitemap index. Pages are server-rendered, so AI crawlers can read them. GPTBot, ClaudeBot, PerplexityBot, OAI-SearchBot and Googlebot all get 200. Unique titles and descriptions on nearly every page. Exactly one H1 per page. Blog posts link into products consistently: every one of the 116 posts links to at least one product or collection.

### Weighted scorecard

| Category | Weight | Score | Main reason |
|---|---|---|---|
| Technical | 22% | 80 | Migration done well. Sitemap includes noindex pages, honey URLs soft-redirect, some nested Shopify URLs 404 |
| Content quality | 23% | 62 | Health (YMYL) topics published under "Rulife Team" with no named expert and no citations; thin collection pages |
| On-page | 20% | 78 | 11 titles over 60 characters, ~30 meta descriptions outside 120–160, a 38-character About description |
| Schema | 10% | 70 | Wide coverage, but Product is missing shipping/return data and reviews were lost |
| Performance / CWV | 10% | 70* | *Not measured. TTFB 0.77 s on a cache hit, hero image has `fetchpriority="high"`, 19 script tags |
| AI search readiness | 10% | 65 | Server-rendered and crawlable, but llms.txt points to the staging host and authorship signals are weak |
| Images | 5% | 60 | 982 of 2,071 `<img>` tags have empty alt text; 148 have no width/height |

---

## 2. Findings by category

### 2.1 Technical: crawl, index, migration *(source: crawl + curl)*

| # | Finding | Severity | Evidence |
|---|---|---|---|
| T1 | **Honey URLs from the old site 301 to /shop/.** `/products/wild-forest-honey` and `/collections/honey` → `/shop/`, which sells no honey. Google usually treats a redirect to an irrelevant page as a soft 404, so whatever equity those URLs had is lost. `/products/raw-wild-forest-honey` returns 404. | High | redirect test |
| T2 | **Cart, checkout and my-account are in `page-sitemap.xml` but carry `noindex`.** The sitemap says "index this" and the page says "don't". `/checkout/` also redirects to `/cart/` (empty session), so it shares the title "Cart \| Rulife". | Medium | crawl |
| T3 | **Nested Shopify product URLs 404**, e.g. `/collections/oil/products/cold-pressed-mustard-oil`. Shopify linked these internally by default, so external links and old index entries may point at them. | Medium | redirect test |
| T4 | **llms.txt lists all 137 URLs on the staging host** `lightslategrey-kingfisher-126907.hostingersite.com`. The staging host 301s to www, so nothing breaks, but any AI tool reading the file gets the wrong domain. Low priority because Google ignores llms.txt. | Low | /llms.txt |
| T5 | **The CDN returned 403 to DataForSEO's Lighthouse crawler.** Googlebot, Bingbot and the AI-bot user agents all got 200 from this environment, so this is most likely datacenter-IP bot protection in Hostinger's CDN. Confirm Googlebot is never blocked with Search Console → URL Inspection → *Test live URL* and the Crawl Stats "host status" report. | Medium (verify) | DataForSEO Lighthouse error |
| T6 | Google still showed old Shopify-era titles in the Nov 15 SERP snapshot, e.g. homepage "Your shop for pure ghee, oils and honey" and `/collections/oil`. The redirects exist; this is re-crawl lag, and 124 of 149 rankings are flagged "new". Submit the sitemap and request indexing for the key pages. | Info | DataForSEO SERP |
| ✔ | apex→www and http→https 301 (1 hop), HSTS, X-Frame-Options, nosniff and Referrer-Policy all present. Internal search `/?s=` is `noindex, follow`. `/wp-admin/` disallowed, `add-to-cart` parameters disallowed. | — | headers |

### 2.2 Content quality and E-E-A-T *(source: crawl)*

Rulife writes about **health claims** (cholesterol, diabetes, pregnancy, babies, weight loss, acid reflux). Under the Quality Rater Guidelines that is YMYL content, which is held to the highest trust bar.

| # | Finding | Severity |
|---|---|---|
| C1 | **No identifiable expert.** All 116 posts are by "Rulife Team", whose schema `Person` points to `/about-us/`. No post has a "reviewed by" credit, and posts carry no outbound citations (the sample checked, `a2-ghee-vs-a1-ghee`, has 0 external references). Posts such as *Is ghee good for diabetes*, *Ghee for babies – dosage* and *Is honey good during pregnancy* need a qualified reviewer and sources more than anything else on the site. | High |
| C2 | **Honey content with nothing to buy.** 20 honey posts rank, e.g. *Which honey is best in India* at #18 for "best honey in india" (6,600/mo) and #19–25 for several "honey brand" variants. The store has no honey product (WooCommerce lists 8 products, none honey). That traffic cannot convert. | High (business decision) |
| C3 | **Thin category pages.** `/shop/` 160 words, `/collections/instant-delivery-on-blinkit/` 247, the other collections 441–564. Products are fine (522–2,658). For "buy X online" queries, Google mostly ranks category pages from strong marketplaces, so a D2C collection page needs real buying-guide depth to compete. | Medium |
| C4 | **Three URLs for the same ghee.** `/products/a2-desi-cow-ghee/` (main, 1,288 words, 110 ml/500 ml/1 L variants) plus `/products/a2-desi-cow-ghee-blinkit-110/` and `-blinkit-500/` (about 522 words each, near-identical copy, separate SKUs in "Instant Delivery on Blinkit"). All three self-canonicalise and compete with each other for "a2 ghee 500ml"-type queries. | High |
| C5 | 29 of 83 health posts are under 1,200 words (shortest: *Cow ghee vs buffalo ghee*, 842). Word count is not a ranking factor in itself, but most of these target competitive comparison queries where healthline, 1mg and Two Brothers go deeper. Expand only where the SERP rewards depth. | Low |
| C6 | `dateModified` equals `datePublished` on posts. Recency strongly affects AI-citation eligibility (third-party studies), so a refresh programme that genuinely updates content and dates is cheap leverage. | Low |

**E-E-A-T estimate: ~55/100 (moderate).** Trust is decent: FSSAI licence number on /quality/, policies, contact page, Razorpay, a lab-testing claim. Experience and Expertise are the weak links: no named people, no original lab reports linked, no process photos credited.

### 2.3 On-page *(source: crawl)*

- **Titles:** 11 over 60 characters (worst: `mustard-oil-price-1-litre` at 69, `a2-desi-cow-ghee-oil-combo` at 68, `which-oil-is-best-for-cooking` at 67). Collection titles are very short and miss buyer modifiers, e.g. "Ghee \| Rulife" → "Buy A2 Desi Cow Ghee Online – Bilona, Lab Tested \| Rulife".
- **Meta descriptions:** about 30 outside 120–160 characters. Worst: About (38 characters), Blinkit products (188–196), homepage (206).
- **H1:** one per page everywhere except `/my-account/` (2; noindexed, so ignore).
- **Duplicates:** only Cart/Checkout (T2).

### 2.4 Schema *(source: JSON-LD extracted from every page)*

Types present: Organization and WebSite (all pages), BlogPosting (116), Recipe (32), Product (8), CollectionPage (8), FAQPage (123), Person, ImageObject.

| # | Finding | Severity |
|---|---|---|
| S1 | **Reviews lost in the migration.** In Google's results (DataForSEO snapshot dated 2026-11-15) the seed mix showed **4.0★ from 105 votes**. The live page has **no reviews and no AggregateRating**. Ghee shows 1 review and mustard oil 2. The other products have none. The old Shopify review app's data (probably Judge.me, Loox or similar) was not imported. Star ratings drive click-through on commercial queries, so importing them is likely the cheapest commercial win on this list. | **High** |
| S2 | **Product is missing merchant-listing fields:** `shippingDetails` (OfferShippingDetails: free shipping over ₹599, delivery times), `hasMerchantReturnPolicy` (`returnPolicyCountry: "IN"` is required) and `gtin`/`mpn` if barcodes exist. "Google for WooCommerce" is active, so align these with the Merchant Center feed. | High |
| S3 | `Product.name` and `BlogPosting.headline` include the title-tag suffix ("… \| Rulife"). Use the plain product or article name. | Low |
| S4 | Review `datePublished` is "2026-06-09 23:03:25", which is not ISO 8601 (needs `T` and a timezone). | Low |
| S5 | Organization has no `sameAs` (Instagram, Facebook, YouTube, Amazon/Blinkit store pages), no `contactPoint` and no address. This weakens entity recognition for AI answers and the knowledge panel. | Medium |
| S6 | 81 of 83 health posts use the generic `rulife-share-image.png` as the BlogPosting/OG image. Use each post's own hero image so Discover, image search and AI previews show something relevant. | Medium |
| S7 | FAQPage on 123 pages. FAQ rich results were retired for all sites in 2026. The markup is harmless, so leave it, but don't expect a SERP benefit or add more for that purpose. | Info |

### 2.5 Performance / Core Web Vitals *(partial: lab test blocked, no field data)*

- TTFB 0.77 s on the homepage (LiteSpeed cache **hit**), and about 1.06 s on average across 144 URLs fetched cold from this environment. Fine.
- Good: hero image is WebP with width, height and `fetchpriority="high"`. The font is preloaded. No base64 images. Largest HTML is 211 KB, well under Googlebot's 2 MB fetch cap.
- Watch: 19 external `<script>` tags on the homepage (Razorpay, Klaviyo, Meta, Google Analytics/Ads, Hostinger Reach, Nextend). These are the usual INP risk. 148 images have no width/height (a CLS risk).
- **Action:** run PageSpeed Insights manually (mobile) for the homepage, `/products/a2-desi-cow-ghee/` and one blog post, and check whether CrUX field data exists. A new domain with low traffic probably has none yet.

### 2.6 AI search readiness (GEO) *(source: crawl + robots + DataForSEO)*

- ✔ Server-side rendered and all major AI crawlers allowed (robots.txt has no AI-bot blocks; UA tests return 200).
- ✔ Posts have direct-answer structure and FAQ sections. *What are chia seeds called in Hindi* ranks #2–8 for a cluster worth about 18k/mo and is the kind of self-contained answer AI Overviews quote.
- ✘ Authority signals AI engines weigh are thin: no named experts, no citations, no `sameAs` entity links. Third-party studies find brand mentions on YouTube, Reddit and Wikipedia correlate more strongly with AI citation than backlinks; Rulife has no measurable footprint there in this data.
- ✘ llms.txt points to the staging host (T4). Google has said it doesn't use llms.txt, so fixing it is hygiene, not a ranking lever.

### 2.7 Competitive landscape *(source: DataForSEO Labs, Google India)*

Keyword-overlap "competitors" are mostly publishers (healthshots, indiatimes, ndtv, healthline, 1mg). That confirms Rulife is competing as a content site. The real **commercial** competitor in the overlap is **Two Brothers Organic Farms** (twobrothersindiashop.com: ~3,550 ranking keywords, ~91k estimated visits/month, average position 10.6 on the shared keywords against Rulife's 27). Domain strength is the gap: Rulife's main-domain rank is 30, and the collection page that ranks has a single referring domain.

---

## 3. Action plan (ordered by dependency)

```
[1] Merge duplicate ghee URLs ──┐
[2] Import lost reviews ────────┼──► [5] Strengthen collection pages ──► [7] Commercial link/PR push
[3] Product schema completeness ┘                                         ▲
[4] Honey decision (affects 20 posts + redirects) ────────────────────────┤
[6] YMYL author/reviewer + citations (parallel, editorial) ───────────────┘
[8] Hygiene: sitemap noindex pages, nested redirects, llms.txt, alt text, meta lengths (parallel, any time)
```

### High (this week or two)

**1. Merge the Blinkit ghee pages into the main ghee page.**
*Why:* three URLs compete for one product's queries, splitting signals on a domain that can't spare any (C4).
*How:* if the Blinkit SKUs exist only to route to Blinkit, 301 both URLs to `/products/a2-desi-cow-ghee/` and add a "Get it in 10 minutes on Blinkit" block there. If they must stay as products, set their canonical to the main page.
*Unblocks:* #5.
*How we'd know it failed:* in Search Console, impressions for "a2 ghee 500ml / 100ml" queries don't consolidate onto the main URL within 6–8 weeks, or Blinkit-driven orders fall (check Blinkit attribution first).

**2. Import the reviews lost in the Shopify migration.**
*Why:* Google showed 4.0★/105 votes for the seed mix; the live site shows none (S1).
*How:* export reviews from the old Shopify review app (CSV) and import them into WooCommerce product reviews, or into a review plugin that outputs Review/AggregateRating JSON-LD. Only import genuine reviews, matched to the correct product.
*How we'd know it failed:* Rich Results Test shows no AggregateRating, or stars don't reappear in the SERP within about 4 weeks of re-crawl.
*Leading indicator:* CTR on product URLs in Search Console.

**3. Complete the Product structured data.** Add the following through Rank Math's product schema or WooCommerce settings, not hand-coded on each page:
```json
"offers": {
  "@type": "Offer",
  "price": "849.00", "priceCurrency": "INR",
  "availability": "https://schema.org/InStock",
  "shippingDetails": {
    "@type": "OfferShippingDetails",
    "shippingDestination": {"@type": "DefinedRegion", "addressCountry": "IN"},
    "shippingRate": {"@type": "MonetaryAmount", "value": "0", "currency": "INR"},
    "deliveryTime": {"@type": "ShippingDeliveryTime",
      "handlingTime": {"@type": "QuantitativeValue", "minValue": 0, "maxValue": 1, "unitCode": "DAY"},
      "transitTime":  {"@type": "QuantitativeValue", "minValue": 2, "maxValue": 7, "unitCode": "DAY"}}
  },
  "hasMerchantReturnPolicy": {
    "@type": "MerchantReturnPolicy",
    "returnPolicyCountry": "IN",
    "returnPolicyCategory": "https://schema.org/MerchantReturnFiniteReturnWindow",
    "merchantReturnDays": 7,
    "returnMethod": "https://schema.org/ReturnByMail",
    "returnFees": "https://schema.org/FreeReturn"
  }
}
```
⚠️ The shipping-rate condition (free only above ₹599), the delivery window and the return terms above are **placeholders**. Replace them with the real terms from `/shipping-policy/` and `/refund-policy/` before shipping; schema that contradicts the policy pages is a trust problem. Also remove "| Rulife" from `Product.name`.
*How we'd know it failed:* Rich Results Test or Merchant Center flags missing or invalid fields, or the Search Console "Merchant listings" report shows no valid items.

**4. Decide on honey.** Pick one:
- (a) **Relaunching honey soon:** keep the 20 posts. Bring back `/products/wild-forest-honey/` at its old URL (remove the 301 to /shop) and recreate `/collections/honey/`.
- (b) **Honey is discontinued:** change the honey posts' CTAs to "honey alternatives" (seed mix, combos), repoint the two honey redirects to the honey buying guide instead of /shop, and let `raw-wild-forest-honey` stay 404/410.
*How we'd know it failed:* (a) honey product pages get no impressions within 8 weeks; (b) honey posts keep traffic but have zero assisted conversions in GA4.

**6. Add genuine expertise to YMYL posts** (can run in parallel with everything else).
Start with the 10–15 posts that make medical or dosage claims (diabetes, cholesterol, babies, pregnancy, acid reflux, weight loss, testosterone). For each:
- a named reviewer with real credentials (e.g. a registered dietitian or Ayurvedic practitioner) and a bio page with Person schema;
- 3–5 citations to primary sources (PubMed, ICMR, FSSAI);
- an honest "Reviewed on" date.
Replace "Rulife Team" with real founder or author bylines where possible; first-hand experience (sourcing from the farm, the bilona process) is Rulife's natural edge.
*Don't* invent credentials or reviewers. That is worse than having none.
*How we'd know it failed:* these posts' positions don't improve after the next core update, or they lose AI Overview citations.

### Medium (this month)

**5. Turn collection pages into buying guides.** Ghee, Cold Pressed Oils and Seeds collections: about 600–900 words below the product grid (A2 vs A1, bilona vs regular, which oil for which cooking, a comparison table of the Rulife SKUs, price per litre, a lab-report link). Retitle each for "buy … online" intent. `/shop/` (160 words) needs an intro too.
*Depends on:* #1.
*How we'd know it failed:* collection URLs still don't appear in the top 50 for "a2 cow ghee", "cold pressed oil online" or "wood pressed oil" after 8–10 weeks. If so, the gap is authority (#7), not content.

**7. Commercial authority.** The blog wins long-tail informational traffic, but commercial terms need domain strength. Priorities: get listed in "best A2 ghee brands" round-ups and food or health publications (PR); YouTube process videos (bilona churning, wood ghani), which also help AI visibility; Reddit/Quora answers from a named founder account; brand pages on Amazon/Blinkit linked in `sameAs`.
*How we'd know it failed:* referring domains (Search Console Links report) don't grow over 90 days, or commercial rankings don't move.

**8a. Organization schema:** add `sameAs` (all social and marketplace profiles), `contactPoint` (phone, email, customer service) and `address`.
**8b.** Give each post its own BlogPosting/OG image instead of the generic share image (S6).
**8c.** Remove cart, checkout and my-account from the sitemap (Rank Math → Sitemap → Pages → exclude).
**8d.** Add redirects for nested Shopify product URLs: regex `^/collections/[^/]+/products/(.+?)/?$` → `/products/$1/` (Redirection plugin, 301).
**8e.** Ask Hostinger support whether CDN bot protection ever challenges verified Googlebot or Bingbot (T5), and check Search Console Crawl Stats.

### Low (backlog)

- Fix titles over 60 characters and meta descriptions outside 120–160 characters, starting with About, homepage and the Blinkit pages.
- Regenerate llms.txt on the production domain, or delete it.
- Add width/height to the 148 images without them. Review the 982 empty-alt images: product, process and recipe images need descriptive alt text; decorative icons should stay `alt=""`.
- ISO 8601 review dates; remove "| Rulife" from BlogPosting headlines.
- Refresh about 10 high-traffic posts every quarter (Hindi chia name, best ghee, best honey, seeds for weight loss) with real updates.

---

## 4. Monitoring

**Leading indicators (no re-audit needed):**
1. **Search Console → Performance, filtered to pages containing `/products/` or `/collections/`:** impressions and average position for queries containing *a2 ghee, bilona, cold pressed, wood pressed, seed mix*. This is the number that tracks the main constraint.
2. **Product-URL CTR** before and after review stars return (#2).
3. **Search Console Merchant listings and Product snippets reports:** valid item count (#3).
4. GA4 assisted conversions from `/blogs/` landing sessions: is content traffic turning into orders?

**Re-audit:** a lighter check in 6–8 weeks (after #1–#4 are re-crawled); a full audit in about 90 days.

**What this audit could not measure:**
- Actual clicks, impressions and indexed-page counts (no Search Console access), so DataForSEO traffic figures are *estimates*.
- Core Web Vitals field data, and lab data (Lighthouse blocked by the CDN).
- The backlink profile in depth.
- Conversion rates, Blinkit or Amazon sales attribution, offline or brand lift.
- Statistics on AI citations and brand mentions come from third-party studies, not from Google.

**What the next audit should check:** whether Google has dropped the Shopify-era titles; whether review stars are back; whether any commercial keyword has reached the top 20; Search Console Crawl Stats for blocked or 403 responses; and whether the honey decision took effect.

---

## 5. Changes made (2 Dec 2026)

**Correction to finding S1 ("reviews lost in the migration"):** the Shopify reviews were *not* lost. Code Snippet 6 already shows 152 imported Judge.me reviews on the product pages, labelled "Imported review". They are deliberately left out of Google review schema, and 436 reviews that reuse the same text under different names were excluded. That is the right call, because marking up imported or duplicated reviews risks a manual action. The 4.0★ / 105 votes in Google's results came from the old Shopify store's markup. The recommendation becomes: collect new, genuine on-site reviews (e.g. a post-delivery review request email via Klaviyo). Do not mark up the imported ones.

**Honey content removed:**
- 20 honey posts moved to WordPress Trash (recoverable for 30 days): 17 Health & Wellness articles and 3 recipes.
- 20 "410 Gone" rules added in the Redirection plugin (group "Redirections", titled "Honey discontinued – post removed (Dec 2026)"), so Google drops the URLs quickly. Checked live: they return 410.
- Links to these posts appeared only in the automatic "related posts" and blog-list widgets, which no longer show trashed posts. Site cache cleared.
- Not changed: 9 older Shopify honey *product/collection* redirects still 301 to /shop/ (e.g. `/products/wild-forest-honey`). Consider switching them to 410 as well.

**Point 5, collection pages (Code Snippet 32, switch off to undo):**
- Ghee, Cold Pressed Oils, Seeds & Superfoods and Combos: a "Compare sizes and prices" table read live from WooCommerce (price and price per 100 ml or 100 g), plus "how to check quality" and "which size / which oil" sections linking to existing guides and /quality/. Placed between the product grid and the existing buying guide (Snippet 7).
- /shop/: a new "What Rulife makes" intro, links to each collection and an "Every size and price" table.
- New buy-intent titles and meta descriptions on all five collection pages (e.g. "Buy A2 Desi Cow Ghee Online – Bilona, Lab Tested | Rulife"). The /shop/ title changed; its existing meta description was kept.
- Every claim in the new copy comes from the site's existing product pages and guides. Price claims were checked against live prices: larger sizes are cheaper per unit, and each combo is cheaper than buying the ghee and oil separately.
- Checked live: all pages return 200, there is no sideways scroll on a 390 px phone, and product pages and posts are unaffected.

**Point 6 (expert authorship): waiting on details.** See the open questions in the conversation.
