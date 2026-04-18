# HTML Patterns and WordPress Publishing Reference

This file documents the exact patterns SEO2 uses to publish content to WordPress. Understanding these patterns helps SEO1 produce output that works on the first push.

## Table of Contents

1. WordPress REST API Post Creation
2. Rank Math Meta API
3. Slug Conflict Resolution
4. FAQPage JSON-LD Embedding
5. Live Page Verification
6. HTML Table Pattern
7. Common Failures and Why They Happen

---

## 1. WordPress REST API Post Creation

SEO2 creates posts using the WordPress REST API. The `content` field receives the full HTML that SEO1 produces — verbatim, no modifications.

```javascript
(async () => {
  const nonce = wpApiSettings.nonce;
  const categoryId = 6; // "Virtual Assistant Tips"

  const result = await fetch('/wp-json/wp/v2/posts', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-WP-Nonce': nonce
    },
    body: JSON.stringify({
      title: 'Article Title Here',
      content: contentHtml, // SEO1's full HTML output goes here
      status: 'publish',
      slug: 'desired-slug-here',
      categories: [categoryId]
    })
  });
  const post = await result.json();
})()
```

Key points for SEO1:
- The `content` value is your full HTML from opening `<p>` to closing `</p>`, including the embedded `<script type="application/ld+json">` block
- WordPress processes this through `wpautop`, which adds `<p>` tags around bare text and `<br>` tags where it finds line breaks — this is why JSON-LD must be single-line
- The title is set separately via the `title` field, not via an `<h1>` in the content (though including `<h1>` in the HTML is fine for the article structure)

## 2. Rank Math Meta API

After creating the post, SEO2 sets Rank Math meta using:

```javascript
await fetch('/wp-json/rankmath/v1/updateMeta', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-WP-Nonce': nonce
  },
  body: JSON.stringify({
    objectID: post.id,
    objectType: 'post',
    meta: {
      rank_math_focus_keyword: 'exact focus keyword',
      rank_math_title: 'Meta Title Here (60 chars max)',
      rank_math_description: 'Meta description here (155 chars max)'
    }
  })
});
```

SEO1 must provide these three values exactly in the `[RANK MATH META]` section of the handoff.

## 3. Slug Conflict Resolution

Before creating or updating a post, SEO2 checks for existing posts with the target slug:

```javascript
const check = await fetch(
  '/wp-json/wp/v2/posts?slug=target-slug&status=publish,draft,pending,private,trash',
  { headers: { 'X-WP-Nonce': nonce } }
);
const existing = await check.json();
if (Array.isArray(existing)) {
  for (let i = 0; i < existing.length; i++) {
    await fetch('/wp-json/wp/v2/posts/' + existing[i].id, {
      method: 'DELETE',
      headers: { 'Content-Type': 'application/json', 'X-WP-Nonce': nonce }
    });
  }
}
```

SEO1 should always specify the exact slug. If updating an existing post, include the Post ID in the SEO2-A notes.

## 4. FAQPage JSON-LD Embedding

The JSON-LD block is embedded directly in the HTML content. SEO2 does not use the Rank Math schema builder — it returned empty arrays and never saved in testing.

**Correct (minified, single-line):**
```html
<script type="application/ld+json">{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[{"@type":"Question","name":"Question?","acceptedAnswer":{"@type":"Answer","text":"Answer."}}]}</script>
```

**Incorrect (will be corrupted by wpautop):**
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      ...
```

The JSON-LD block goes immediately before the final CTA heading in the HTML. Example placement:

```html
... last FAQ answer paragraph ...

</p>

<script type="application/ld+json">{...minified...}</script>

<h2>Ready to See Why Trades Businesses Choose Workspaceco?</h2>

<p>CTA paragraph with link...</p>
```

### Character escaping in JSON-LD

Use Unicode escapes for special characters inside JSON string values:
- Curly apostrophe (') → `\u2019`
- Em dash (—) → `\u2014`
- Closing script tag → `<\/script>` (escape the forward slash to prevent HTML parser issues)

## 5. Live Page Verification

After publishing, SEO2 verifies the live page:

```javascript
(async () => {
  const r = await fetch('https://workspacecooutsourcing.com/slug/');
  const h = await r.text();
  return JSON.stringify({
    status: r.status,
    hasFAQPage: h.includes('"FAQPage"'),
    ldJsonBlocks: (h.match(/application\/ld\+json/g) || []).length,
    jsonLdMinified: !h.match(/<script type="application\/ld\+json">[^<]*\n/),
    titleFound: h.includes('Expected Title Text')
  });
})()
```

A successful verification returns: status 200, hasFAQPage true, jsonLdMinified true.

## 6. HTML Table Pattern

For comparison articles, use semantic HTML tables with no inline styles:

```html
<table>
<thead>
<tr>
<th>Column 1</th>
<th>Column 2</th>
</tr>
</thead>
<tbody>
<tr>
<td>Data</td>
<td>Data</td>
</tr>
</tbody>
</table>
```

The WordPress theme handles table styling. Inline styles on tables can conflict with responsive themes and create maintenance problems.

## 7. Common Failures and Why They Happen

| Failure | Cause | Prevention |
|---------|-------|------------|
| JSON-LD corrupted with `<br>` tags | Pretty-printed JSON-LD processed by wpautop | Always minify to single line |
| Slug gets `-2` suffix | Another post (draft/trash) uses the same slug | SEO2 checks and clears conflicts before publishing |
| 403 cookie nonce invalid | WordPress nonce expired | SEO2 navigates to wp-admin to refresh before publishing |
| Rank Math schema empty | Used Rank Math schema API instead of inline JSON-LD | Always embed JSON-LD in post HTML content |
| `wpApiSettings undefined` | Browser not on wp-admin page | Navigate to wp-admin first |
| Markdown table not rendering | Used pipe tables instead of HTML | Always use `<table>` HTML for WordPress |

---

## Published Article Registry

For reference, here are the articles published so far with their Post IDs:

| Article | Post ID | Slug |
|---------|---------|------|
| 1 — VA for Australian Trades | 1784 | va-for-australian-trades-business |
| 2 — ServiceM8 VA | 1787 | servicem8-virtual-assistant |
| 3 — VA for Plumbers | 1788 | virtual-assistant-plumbers-australia |
| 4 — VA Cost vs Local Hire | 1789 | va-cost-vs-local-hire-australia |
| 5 — VA for Electricians | 1801 | virtual-assistant-electricians-australia |
| 6 — VA for Builders | 1803 | virtual-assistant-builders-australia |
| 7 — Tradify VA | 1805 | tradify-virtual-assistant-australia |
| 8 — SimPRO VA | 1843 | simpro-virtual-assistant-australia |
| 9 — VA for HVAC | 1808 | virtual-assistant-hvac-australia |
| 10 — Onboarding a VA | 1810 | how-to-onboard-virtual-assistant-trades-business |
| 11 — Filipino VA Safe? | 1813 | hiring-filipino-va-safe-australian-businesses |
| 12 — Workspaceco vs Competitors | 1819 | workspaceco-vs-competitors-virtual-assistant-australia |
