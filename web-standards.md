# Web Standards — Build Spec for Static Sites

Instructions for an AI agent building or auditing a static website (plain HTML/CSS/JS,
no build step, deployed to Vercel or Netlify).

Every rule here comes from a defect found on a real production site, not from generic
SEO advice. Each section states the rule, why it exists, the code, and a command that
proves it works. **Run the verification commands. Do not assume.**

Replace `example.com` with the real domain throughout.

---

## 0. How to use this file

At the start of a project, read this whole file, then work through §16 (Launch
checklist). When auditing an existing site, run §17 (Verification script) first — it
finds most of what is broken in about ten seconds.

Two rules that override everything else:

1. **Verify with a command, never by reasoning.** Most defects below looked correct in
   the source and were only exposed by `curl` or a browser check.
2. **An attribute that points at a missing file is worse than no attribute.** The page
   claims something it cannot deliver, and nothing warns you.

---

## 1. Non-negotiables

A site is not finished until all of these are true:

- [ ] One canonical URL form; every other form 301/308 redirects to it
- [ ] Every page has a self-referencing `<link rel="canonical">`
- [ ] Every page has a unique `<title>` and `<meta name="description">`
- [ ] `sitemap.xml` lists only canonical URLs that return **200**, with real `lastmod`
- [ ] `robots.txt` references the sitemap by absolute URL
- [ ] Sitemap **submitted in Search Console** (robots.txt alone is not submission)
- [ ] All primary content is in the HTML source, not injected by JavaScript
- [ ] Every `src`, `href` and `poster` resolves — no 404s
- [ ] Structured data (JSON-LD) on every page type
- [ ] `llms.txt` at the root
- [ ] Immutable cache headers on static assets, **never** on data files
- [ ] No analytics tag before a consent mechanism exists

---

## 2. URL canonicalization

**RULE:** Pick one canonical form and redirect everything else to it with a permanent
redirect. Recommended: `https://example.com/path/` — https, no `www`, trailing slash.

**WHY:** Without this, Google sees `http://`, `https://`, `www.`, non-`www`, and
with/without trailing slash as up to eight different URLs for one page, splitting
ranking signals.

**CODE** — `vercel.json`:

```json
{
  "trailingSlash": true,
  "redirects": [
    { "source": "/index.html", "destination": "/", "permanent": true }
  ]
}
```

Set the `www` → non-`www` redirect in the Vercel dashboard (Domains → set the non-`www`
domain as primary). Vercel handles `http` → `https` automatically.

**VERIFY** — every line must end at the same canonical URL with `200`:

```bash
for u in https://example.com/ https://www.example.com/ http://example.com/ \
         http://www.example.com/ https://example.com/index.html; do
  printf "%-36s " "$u"
  curl -s -o /dev/null -L -m 15 -w "%{num_redirects} hop -> %{http_code} %{url_effective}\n" "$u"
done
```

Chains of 2–3 hops are fine. Google follows up to ~10.

---

## 3. Redirects when restructuring

**RULE:** When a URL changes or a page is removed, decide deliberately between a
redirect and a 404:

| Situation | Do this |
|---|---|
| Page moved to a new URL | 301/308 redirect to the new URL |
| Page merged into another | 301/308 to the closest equivalent |
| Page deleted, no equivalent | **Let it 404** |
| Draft/internal page that was never meant to be public | **Let it 404** |

**WHY:** Redirecting unrelated deleted pages to the homepage is a soft-404 pattern that
Google explicitly penalizes. A clean 404 tells Google to drop the URL, which is what you
want. Only redirect when there is a genuine equivalent.

**Real case:** A site had seven design-draft pages deployed by accident. The instinct was
to redirect them to the homepage. Correct answer: leave them 404 — they had no
equivalent, and they dropped out of the index on their own.

**CODE** — legacy URLs that *do* have equivalents:

```json
{
  "redirects": [
    { "source": "/portfolio.html", "destination": "/portfolio/", "permanent": true },
    { "source": "/contact/",       "destination": "/kontakt/",   "permanent": true },
    { "source": "/old-path/:slug*", "destination": "/new-path/:slug*", "permanent": true }
  ]
}
```

**VERIFY:**

```bash
for u in /portfolio.html /contact/ /old-path/thing; do
  printf "%-24s " "$u"
  curl -s -o /dev/null -L -m 15 -w "%{http_code} -> %{url_effective}\n" "https://example.com$u"
done
```

---

## 4. robots.txt

**RULE:** Place at the root. Reference the sitemap by **absolute** URL. Allow AI crawlers
deliberately.

**CODE:**

```
User-agent: *
Allow: /

Sitemap: https://example.com/sitemap.xml

# AI crawlers — allow deliberately
User-agent: GPTBot
Allow: /

User-agent: ChatGPT-User
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: Claude-Web
Allow: /

User-agent: anthropic-ai
Allow: /

User-agent: CCBot
Allow: /

User-agent: Google-Extended
Allow: /
```

**NOTES:**

- A bot with its own `User-agent:` block **ignores the `*` block entirely**. If you give
  a bot a block, that block must be complete.
- `Google-Extended` controls Gemini training, **not** Google Search indexing. Disallowing
  it does not affect ranking.
- Never `Disallow` a page you also want deindexed — Google cannot read a `noindex` tag on
  a page it is not allowed to crawl. Use `noindex` **and** leave it crawlable.

**VERIFY:**

```bash
curl -s https://example.com/robots.txt | grep -i sitemap
curl -s -o /dev/null -w "%{http_code}\n" https://example.com/robots.txt
```

---

## 5. sitemap.xml

**RULE:** List only canonical URLs that return **200**. Never include redirects, 404s,
`noindex` pages, or non-canonical variants. `lastmod` must reflect reality.

**WHY — real case:** A site's sitemap claimed `lastmod` of `2025-05-25` while git showed
the pages last changed in `2026`. A year-stale `lastmod` tells Google there is nothing
worth re-crawling, and the pages were deprioritized. Google ignores the field entirely if
it learns you cannot be trusted with it.

**CODE:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/</loc>
    <lastmod>2026-06-09</lastmod>
    <changefreq>monthly</changefreq>
    <priority>1.0</priority>
  </url>
</urlset>
```

A **sitemap index** (`sitemap_index.xml`) is only needed above 50,000 URLs or when
splitting by type. A small site does not need one; its absence is not a defect.

**Derive `lastmod` from git** rather than typing dates:

```bash
git log -1 --format=%ad --date=short -- path/to/index.html
```

**VERIFY** — well-formed, correct namespace, no BOM, every URL 200:

```bash
curl -s https://example.com/sitemap.xml -o /tmp/sm.xml
head -c 3 /tmp/sm.xml | xxd | grep -q 'efbb bf' && echo "FAIL: BOM present"
python3 -c "
import xml.etree.ElementTree as ET
r = ET.parse('/tmp/sm.xml').getroot()
print('valid,', len(r), 'urls')
"
for u in $(grep -oE '<loc>[^<]+' /tmp/sm.xml | sed 's/<loc>//'); do
  printf "  %-44s " "$u"; curl -s -o /dev/null -L -m 15 -w "%{num_redirects} hop %{http_code}\n" "$u"
done
```

Any line showing `1 hop` or more means a non-canonical URL is in the sitemap. Fix it.

**SUBMIT IT.** A `Sitemap:` line in robots.txt lets Google *discover* the sitemap. It does
not submit it. Search Console → **Sitemaps** → enter `sitemap.xml` → Submit. Without this,
the Sitemaps report stays empty and you lose its diagnostics.

---

## 6. llms.txt

**RULE:** Markdown file at the root describing the site for AI assistants. Facts, not
marketing.

**WHY:** LLM-driven search increasingly answers questions about businesses. `llms.txt`
gives assistants clean, structured facts instead of making them infer from rendered HTML.

**STRUCTURE:**

```markdown
# Company Name — one-line positioning

> One-paragraph summary: what the company does, where, what makes it distinct.

## Basic information
- **Legal name:** Example s.r.o.
- **Location:** Prague, Czech Republic
- **Web:** https://example.com
- **Contact:** hello@example.com | +420 000 000 000

## Services
- **Service A:** one line on what it is and who it is for.
- **Service B:** …

## Process / how we work
Short, factual.

## Clients and references
Named clients, grouped by sector.

## Contact and social
- **Email:** …
- **LinkedIn:** …
```

**NOTES:**

- Keep it in sync with the site. A stale `llms.txt` produces confidently wrong answers.
- Do not keyword-stuff. Assistants quote it; it should read like a fact sheet.
- Add `# llms.txt: https://example.com/llms.txt` as a comment in robots.txt so it is
  discoverable.

---

## 7. Per-page `<head>`

**RULE:** Every page carries all of the following, each pointing at **its own** URL.

**CODE:**

```html
<!DOCTYPE html>
<html lang="cs">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Page topic | Brand</title>
  <meta name="description" content="140–160 characters, specific to this page.">

  <link rel="canonical" href="https://example.com/this-page/">

  <meta property="og:type" content="website">
  <meta property="og:locale" content="cs_CZ">
  <meta property="og:site_name" content="Brand">
  <meta property="og:url" content="https://example.com/this-page/">
  <meta property="og:title" content="Page topic | Brand">
  <meta property="og:description" content="…">
  <meta property="og:image" content="https://example.com/assets/images/og-image.png">
  <meta property="og:image:width" content="1200">
  <meta property="og:image:height" content="630">

  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="Page topic | Brand">
  <meta name="twitter:description" content="…">
  <meta name="twitter:image" content="https://example.com/assets/images/og-image.png">

  <link rel="stylesheet" href="/styles.css">
</head>
```

**THE MOST COMMON BUG:** copying a page to create a new one and forgetting to update
`canonical` and `og:url`. The new page then declares the old page as canonical and will
never be indexed. **When duplicating a page, update these first, before touching content.**

`og:image` must be an **absolute** URL. Relative paths break on every social platform.

**VERIFY:**

```bash
for p in "" about/ contact/; do
  echo "--- /$p"
  curl -s "https://example.com/$p" | grep -oE '<link rel="canonical"[^>]*>|<meta property="og:url"[^>]*>'
done
```

Each page must print **its own** URL. A page printing another page's URL is the bug above.

> Caveat: `grep` is line-based and will miss a tag split across lines. If a tag seems
> absent, check the raw source before concluding it is missing.

---

## 8. Structured data (JSON-LD)

**RULE:** Every page gets JSON-LD matching its type. Minimum: `Organization` or
`LocalBusiness` on the homepage and contact page, `BreadcrumbList` on every sub-page.

**WHY:** Structured data drives rich results and feeds knowledge panels. On a real site,
the contact page (348 characters of visible text) stayed indexed while a richer page was
dropped — the difference was that the contact page had `LocalBusiness` schema and the
other had none.

**CODE** — LocalBusiness, homepage and contact:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": ["LocalBusiness", "ProfessionalService"],
  "name": "Example s.r.o.",
  "url": "https://example.com",
  "logo": "https://example.com/assets/images/logo.png",
  "image": "https://example.com/assets/images/og-image.png",
  "telephone": "+420000000000",
  "email": "hello@example.com",
  "priceRange": "50000 - 250000 CZK",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "Street 1",
    "addressLocality": "Praha",
    "postalCode": "16000",
    "addressCountry": "CZ"
  },
  "geo": { "@type": "GeoCoordinates", "latitude": 50.0, "longitude": 14.0 },
  "areaServed": ["Praha", "Česká republika"],
  "sameAs": ["https://www.linkedin.com/company/…", "https://www.facebook.com/…"]
}
</script>
```

**BreadcrumbList** — every page below the root:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Domů", "item": "https://example.com/" },
    { "@type": "ListItem", "position": 2, "name": "Služby", "item": "https://example.com/sluzby/" }
  ]
}
</script>
```

**DO NOT** emit a type whose required fields you cannot fill. An incomplete `VideoObject`
(missing `uploadDate`, `thumbnailUrl`) produces errors in Search Console and no rich
result. Use `CollectionPage` + `ItemList` when you only have names.

Keep the address **identical** in JSON-LD and in the visible footer. A real site had
`2359/20` in the visible text and `2356/20` in the schema — the page contradicted the data
Google reads for the business listing.

**VERIFY:**

```bash
curl -s https://example.com/ | python3 -c "
import sys, re, json
for b in re.findall(r'<script type=\"application/ld\+json\">(.*?)</script>', sys.stdin.read(), re.S):
    print('valid:', json.loads(b)['@type'])
"
```

Then confirm with Google's Rich Results Test.

---

## 9. Content must exist without JavaScript

**THE MOST IMPORTANT RULE IN THIS DOCUMENT.**

**RULE:** Primary content — anything a visitor comes for, anything you want ranked — must
be present in the HTML the server returns. JavaScript may enhance it. It must not be the
only way the content exists.

**WHY — real case:** A portfolio page built its grid client-side: `fetch()` a manifest,
`fetch()` a text file per project, then build the DOM. The HTML source contained:

```html
<div id="portfolio-page-grid"><!-- Cards injected dynamically by script.js --></div>
```

Result: **583 characters** of crawlable text on the site's most commercially important
page. Every client name — Škoda, Vodafone, Notino, Yamaha — existed only after JS ran.
Google dropped the page from the index with *"Discovered – currently not indexed"* and
never even crawled it.

Fix: pre-render the cards into the HTML at build time, with JS clearing and re-rendering
them for interactivity. Crawlable text went 583 → 1447 characters and the page returned to
the index within days.

**PATTERN** — pre-render with a generator script:

```python
#!/usr/bin/env python3
"""Pre-render data-driven cards into the HTML between marker comments."""
START = "<!-- GENERATED_START - do not edit by hand -->"
END = "<!-- GENERATED_END -->"
# read the same data source the JS uses, emit matching static markup,
# replace everything between the markers.
```

Then in the JS, clear the static markup only once you have data to replace it with:

```js
// Static cards exist so crawlers and no-JS visitors see the content.
// Drop them before appending the interactive versions.
if (items.length) grid.innerHTML = '';
items.forEach(item => { /* build interactive card */ });
```

And in the error path, **do not** wipe the static content:

```js
.catch(err => {
  if (!grid.querySelector('.card')) grid.innerHTML = '<p>Could not load.</p>';
});
```

**VERIFY** — measure crawlable text with JS disabled:

```bash
curl -s https://example.com/page/ -o /tmp/p.html
python3 -c "
import re, html
s = open('/tmp/p.html', encoding='utf-8').read()
s = re.sub(r'<script.*?</script>|<style.*?</style>', '', s, flags=re.S|re.I)
t = ' '.join(html.unescape(re.sub(r'<[^>]+>', ' ', s)).split())
print('crawlable text:', len(t), 'chars')
print(t[:300])
"
```

Under ~500 characters on a content page is a red flag. Confirm what Google sees with
Search Console → URL Inspection → **View crawled page → HTML**.

---

## 10. Images

**RULE:** Right-sized, modern format, lazy below the fold, `alt` on everything meaningful.

- Convert photographs to WebP or AVIF. A 2.27 MB JPEG becomes ~200 KB with no visible loss.
- `loading="lazy"` on every image below the fold. **Not** on the LCP image — that delays it.
- Always set `width` and `height` (or `aspect-ratio`) to prevent layout shift.
- `alt` describes the image. Decorative images get `alt=""`.

**Real case:** A 1.36 MB JPEG without `loading="lazy"` started downloading at **111 ms**,
competing with the hero video for bandwidth during the critical window.

**VERIFY** — find oversized images:

```bash
curl -s https://example.com/ | grep -oE 'src="[^"]*\.(jpg|jpeg|png|webp)"' | \
  sed 's/src="//;s/"//' | sort -u | while read -r i; do
    case "$i" in /*) u="https://example.com$i";; http*) u="$i";; *) u="https://example.com/$i";; esac
    printf "  %-52s " "$i"; curl -s -o /dev/null -m 20 -w "%{size_download}" "$u" | \
      awk '{printf "%7.1f KB%s\n", $1/1024, ($1>300000 ? "  <-- too big" : "")}'
  done
```

---

## 11. Video backgrounds

**RULE:** A background video needs a **poster frame that exists**, and a bitrate matched to
how it is actually displayed.

**WHY — real case:** A hero declared `poster="assets/images/hero-poster.jpg"`. The file was
not in the repo and returned **404** in production. The hero was blank until a 6.7–10.3 MB
video decoded its first frame. Two of the three clips were **4K**, rendered at
`opacity: 0.5` under a black gradient — a resolution no visitor could perceive.

**RULES:**

1. **The poster must exist.** Cut it from the video's own frame 0 so the handover is
   invisible. Verify it returns 200.
2. **Do not pre-darken the poster** if CSS applies opacity or a gradient — the poster is
   inside the `<video>` element and inherits them. Darkening it applies the effect twice.
3. **Set the poster in JS alongside `src`** when the clip is chosen at runtime, and omit the
   static `poster` attribute, so the wrong orientation is never fetched.
4. **`preload="metadata"` does nothing when `autoplay` is set** — play forces a progressive
   download regardless. To genuinely defer, start the fetch on `load` or
   `requestIdleCallback` and fade the video in.
5. **Judge compression on the brightest, most detailed clip**, at the opacity the page
   actually uses. A dark scene hides artifacts that ruin a bright one.
6. **Serve the right orientation** — 16:9 for desktop, 9:16 for mobile, chosen by
   `matchMedia`.

**CODE:**

```html
<video autoplay muted playsinline loop class="hero-video" id="hero-video"></video>
<script>
  (function () {
    var mobile = window.matchMedia('(max-width: 768px)').matches;
    var name = mobile ? 'hero-9x16' : 'hero-16x9';
    var v = document.getElementById('hero-video');
    v.poster = '/assets/images/' + name + '.webp';
    v.src = '/assets/video/' + name + '.webm';
    v.play().catch(function () {});   // autoplay can be blocked; do not throw
  })();
</script>
```

Generate the poster from frame 0:

```bash
ffmpeg -y -i hero.webm -frames:v 1 -vf scale=1920:-2 \
  -c:v libwebp -quality 82 -compression_level 6 hero.webp
```

**VERIFY** — the poster must not 404, and the video must not be absurdly oversized:

```bash
curl -s -o /dev/null -w "poster: %{http_code}\n" https://example.com/assets/images/hero.webp
ffprobe -v error -select_streams v:0 -show_entries stream=width,height \
  -show_entries format=duration,size,bit_rate -of default=nw=1:nk=1 hero.webm
```

---

## 12. Cache headers

**RULE:** Long immutable cache on static assets. **Never** on files whose contents change
under a stable filename.

**WHY:** Vercel's default is `public, max-age=0, must-revalidate` — a multi-megabyte video
is revalidated on every visit.

**CODE** — `vercel.json`:

```json
{
  "headers": [
    {
      "source": "/assets/video/(.*)",
      "headers": [{ "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }]
    },
    {
      "source": "/assets/images/(.*)",
      "headers": [{ "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }]
    }
  ]
}
```

**THE TRAP:** Do **not** extend this to a directory holding data files. A real site nearly
shipped an immutable rule over a folder containing `manifest.json` and per-item `info.txt`
— files that change whenever an item is added. A year-long immutable cache would have
hidden all new content from returning visitors.

Immutable means **you cannot bust it**. Change the filename when you change the file.

**VERIFY:**

```bash
curl -sI https://example.com/assets/images/hero.webp | grep -i cache-control   # immutable
curl -sI https://example.com/data/manifest.json       | grep -i cache-control   # must NOT be
```

---

## 13. Forms

**RULE:** Native semantics, real validation, no PII in analytics.

- Use real `<input>`, `<select>`, `<textarea>` elements. If you hide one for styling,
  **give it real dimensions** (see below).
- A `required` control that is visually hidden with `width: 0; height: 0` **cannot be
  focused**. Chrome then refuses to submit and shows its validation message nowhere — the
  form appears dead with no error. Keep a real box, `opacity: 0`, positioned over your
  custom marker.
- A custom dropdown must keep the value in a hidden input so `FormData` and
  `form.elements['name'].value` behave natively.
- A link inside a `<label>` toggles the control on click. Stop propagation.
- **Never send names, emails, or message bodies to analytics.** It violates GA4's terms.
  Send categorical fields only.

**CODE** — a visually hidden but focusable required control:

```css
.consent-option { position: relative; }
.consent-option input {
  position: absolute;
  left: 1rem; top: 1rem;
  width: 14px; height: 14px;   /* real box: required controls must be focusable */
  opacity: 0;
  margin: 0;
  cursor: pointer;
}
```

**VERIFY** — in the browser console:

```js
const cb = document.querySelector('input[required]');
cb.focus();
console.log('focusable:', document.activeElement === cb);        // must be true
console.log('form valid:', document.forms[0].checkValidity());   // false while empty
```

---

## 14. Accessibility essentials

Not optional, and overlaps with SEO more than people expect.

- One `<h1>` per page; headings in order, no skipped levels.
- `lang` on `<html>`.
- Every interactive element reachable by keyboard, with a visible focus state.
- Custom widgets carry ARIA: `role="listbox"`/`option`, `aria-expanded`, `aria-selected`.
- Contrast at least 4.5:1 for body text.
- `alt` on meaningful images, `alt=""` on decorative ones.

**VERIFY:**

```bash
curl -s https://example.com/ | grep -c '<h1'          # must be 1
curl -s https://example.com/ | grep -oE '<html[^>]*>' # must contain lang
```

---

## 15. Analytics and consent — order matters

**RULE:** The consent mechanism ships **before** the analytics tag. Never the reverse.

In the EU, analytics cookies are not strictly necessary, so they require **prior opt-in**
(ePrivacy; Czech §89 of Act 127/2005 has been opt-in since 2022). A banner that merely
informs is not enough — it must block the tag until the visitor accepts.

**ORDER:**

1. Privacy policy page covering GDPR Art. 13 (controller, purposes, legal basis per
   purpose, processors and third-country transfers, retention, rights, supervisory
   authority).
2. Consent banner with Google Consent Mode v2, `analytics_storage: denied` by default.
3. The GA4 tag, gated behind that consent state.

**Write instrumentation that is inert until a tag exists:**

```js
function trackEvent(name, params) {
  params = params || {};
  try {
    if (typeof window.gtag === 'function') { window.gtag('event', name, params); return; }
    window.dataLayer = window.dataLayer || [];
    window.dataLayer.push(Object.assign({ event: name }, params));
  } catch (err) {
    /* analytics must never break the page */
  }
}
```

This is a no-op before GA4 exists and starts reporting the moment it does, with no code
change. Use GA4's recommended event names (`generate_lead`, `form_start`) so they work as
key events without custom setup.

**If a privacy policy claims the site sets no analytics cookies, installing GA4 makes that
a false statement in a legal document.** Update the policy in the same change.

---

## 16. Launch checklist

Run in order. Do not skip verification.

**Structure**
- [ ] Canonical URL form chosen; all variants redirect (§2 verify)
- [ ] Legacy URLs redirected; deleted pages left to 404 (§3)
- [ ] No internal link points at a redirect or a 404

**Discovery**
- [ ] `robots.txt` with absolute sitemap URL (§4)
- [ ] `sitemap.xml`: canonical 200 URLs only, real `lastmod` (§5)
- [ ] `llms.txt` present and accurate (§6)

**Per page**
- [ ] Unique `<title>` and description
- [ ] Self-referencing canonical and `og:url` — **verify each page prints its own URL** (§7)
- [ ] Absolute `og:image`
- [ ] JSON-LD for the page type (§8)
- [ ] Primary content in the HTML source (§9)

**Performance**
- [ ] Images WebP/AVIF, sized, lazy below the fold (§10)
- [ ] Video posters exist and return 200 (§11)
- [ ] Cache headers set — and **not** on data files (§12)

**Function**
- [ ] Forms submit; required controls focusable (§13)
- [ ] Keyboard navigation works (§14)
- [ ] Consent before analytics (§15)

**Search Console**
- [ ] Domain property verified by DNS TXT (covers all subdomains and protocols)
- [ ] **Sitemap submitted** — not just referenced in robots.txt
- [ ] URL Inspection on the most important page → **View crawled page → HTML** shows real content

---

## 17. Verification script

Save as `verify-site.sh`. First thing to run on any site, new or inherited.

```bash
#!/usr/bin/env bash
# Usage: ./verify-site.sh https://example.com
SITE="${1:?usage: verify-site.sh https://example.com}"
HOST="${SITE#https://}"; HOST="${HOST#http://}"; HOST="${HOST%/}"
fail=0

echo "== Canonicalization =="
for u in "https://$HOST/" "https://www.$HOST/" "http://$HOST/" "http://www.$HOST/"; do
  printf "  %-30s " "$u"
  curl -s -o /dev/null -L -m 15 -w "%{num_redirects} hop -> %{http_code} %{url_effective}\n" "$u"
done

echo; echo "== robots.txt =="
curl -s -m 15 "https://$HOST/robots.txt" | grep -i '^sitemap' | sed 's/^/  /' \
  || { echo "  FAIL: no Sitemap directive"; fail=1; }

echo; echo "== sitemap =="
curl -s -m 20 "https://$HOST/sitemap.xml" -o /tmp/_sm.xml
python3 - <<'PY' || fail=1
import xml.etree.ElementTree as ET
try:
    r = ET.parse('/tmp/_sm.xml').getroot()
    print('  valid XML,', len(r), 'urls')
except Exception as e:
    print('  FAIL:', e); raise SystemExit(1)
PY
for u in $(grep -oE '<loc>[^<]+' /tmp/_sm.xml 2>/dev/null | sed 's/<loc>//'); do
  printf "  %-46s " "$u"
  code=$(curl -s -o /dev/null -L -m 15 -w "%{num_redirects}:%{http_code}" "$u")
  echo "$code"
  [ "${code#*:}" = "200" ] || fail=1
  [ "${code%%:*}" = "0" ] || echo "    WARN: non-canonical URL in sitemap"
done

echo; echo "== llms.txt =="
printf "  "; curl -s -o /dev/null -m 15 -w "%{http_code}\n" "https://$HOST/llms.txt"

echo; echo "== per-page head + crawlable text =="
for u in $(grep -oE '<loc>[^<]+' /tmp/_sm.xml 2>/dev/null | sed 's/<loc>//'); do
  curl -s -m 20 "$u" -o /tmp/_p.html
  python3 - "$u" <<'PY'
import sys, re, html
url = sys.argv[1]
s = open('/tmp/_p.html', encoding='utf-8', errors='replace').read()
can = re.search(r'<link[^>]*rel=["\']canonical["\'][^>]*href=["\']([^"\']+)', s, re.I|re.S)
title = re.search(r'<title>(.*?)</title>', s, re.S)
desc  = re.search(r'name=["\']description["\'][^>]*content=["\']([^"\']{0,20})', s, re.I|re.S)
ld    = len(re.findall(r'application/ld\+json', s))
body  = re.sub(r'<script.*?</script>|<style.*?</style>', '', s, flags=re.S|re.I)
text  = ' '.join(html.unescape(re.sub(r'<[^>]+>', ' ', body)).split())
ok = can and can.group(1).rstrip('/') == url.rstrip('/')
print(f"  {url}")
print(f"    canonical: {'OK' if ok else 'MISMATCH -> ' + (can.group(1) if can else 'MISSING')}")
print(f"    title: {'OK' if title else 'MISSING'}   description: {'OK' if desc else 'MISSING'}"
      f"   json-ld: {ld}   text: {len(text)} chars"
      f"{'   <-- THIN' if len(text) < 500 else ''}")
PY
done

echo; echo "== cache headers =="
printf "  images: "; curl -sI -m 15 "https://$HOST/assets/images/" | grep -i cache-control || echo "n/a"

echo; [ "$fail" = 0 ] && echo "PASS" || echo "FAILURES ABOVE"
exit $fail
```

---

## 18. Reading Search Console

Most rows under **Not indexed** are not errors. Misreading this wastes weeks.

| Row | Meaning | Action |
|---|---|---|
| **Page with redirect** | Old URLs correctly redirecting | **None. Permanent and harmless.** |
| **Alternate page with canonical tag** | A variant correctly deferring to its canonical | **None. Correct behaviour.** |
| **Crawled – currently not indexed** | Often `sitemap.xml` itself, or a thin page | None if it is the sitemap |
| **Discovered – currently not indexed** | Google knows the URL but has not crawled it | **Real signal.** Usually thin or JS-only content (§9) |
| **Not found (404)** | A real 404 | **Real error.** Redirect if an equivalent exists, else let it age out |
| **Redirect error** | Google could not follow the chain | **Real error.** Check for loops and chain length |
| **Soft 404** | Returns 200 but looks empty | **Real error.** Usually JS-only content (§9) |

**Two things that confuse everyone:**

1. **Never run "Validate fix" on "Page with redirect".** Validation checks whether the URL
   *stopped* redirecting. It has not, and should not. The validation will always fail, and
   the failure means nothing.
2. **"Not indexed" is not an error count.** The meaningful metric is: *are all the URLs in
   my sitemap indexed?* A site with 6/6 sitemap URLs indexed and 16 informational rows is
   perfectly healthy.

**Verification is asynchronous.** After clicking Validate fix, the overview table can keep
showing the old state for a while. The real state is in the row's detail page.

---

## 19. Repeated-markup trap

On a static site with no templating, navigation and footers are **copied into every HTML
file**. Changing a menu means editing every page.

Before shipping a nav change:

```bash
grep -rln 'class="main-nav"' --include="*.html" .   # every file that needs the edit
```

Two failure modes seen in production:

- A dropdown linked to five pages; **four did not exist**. Every page on the site carried
  four 404 links.
- One page had been built from a different template and had **no nav at all** — invisible
  until someone looked.

**After any nav change, verify every link resolves:**

```bash
grep -rhoE 'href="/[^"#?]*"' --include="*.html" . | sed 's/href="//;s/"//' | sort -u | \
  while read -r p; do
    printf "  %-34s " "$p"; curl -s -o /dev/null -m 10 -w "%{http_code}\n" "http://127.0.0.1:8000$p"
  done
```

Serve locally first: `python3 -m http.server 8000 --bind 127.0.0.1`

> Note: a local static server resolves a directory without `index.html` to a listing (200),
> while Vercel returns 404. A directory that "works" locally may still 404 in production —
> check that an `index.html` exists.

---

## 20. Verify in a real browser

Some defects are invisible to `curl`:

- JS-rendered content and duplicate rendering
- Layout and overflow at 375 px
- Keyboard navigation
- Whether an element is actually focusable

Minimum browser checks before launch:

```js
// Duplicate rendering after pre-render + JS hydration
document.querySelectorAll('.card').length          // must equal the expected count

// Horizontal overflow on mobile
document.documentElement.scrollWidth > window.innerWidth   // must be false

// Real transfer sizes (hard reload with cache disabled)
performance.getEntriesByType('resource')
  .map(r => [r.name.split('/').pop(), Math.round(r.transferSize/1024) + ' KB'])
  .sort((a, b) => parseInt(b[1]) - parseInt(a[1])).slice(0, 10)
```

Also run Lighthouse and watch **LCP** and **Total Byte Weight**.
