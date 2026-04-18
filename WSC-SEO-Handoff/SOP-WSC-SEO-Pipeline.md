# Workspaceco SEO Pipeline — Standard Operating Procedure (SOP)

**Version:** 1.0
**Last Updated:** 2026-04-16
**System:** Claude Code / Cowork with Claude in Chrome MCP

---

## Table of Contents

1. [Overview — What This System Does](#1-overview)
2. [Prerequisites and Setup](#2-prerequisites-and-setup)
3. [Phase 1: Content Planning (SEO1)](#3-phase-1-content-planning)
4. [Phase 2: Content Drafting (SEO1)](#4-phase-2-content-drafting)
5. [Phase 3: Publishing to WordPress (SEO2-A)](#5-phase-3-publishing)
6. [Phase 4: Schema Validation (SEO2-B)](#6-phase-4-schema-validation)
7. [Phase 5: AI Citation Monitoring (SEO3)](#7-phase-5-citation-monitoring)
8. [Standing Rules — Never Break These](#8-standing-rules)
9. [Troubleshooting](#9-troubleshooting)
10. [Published Article Registry](#10-article-registry)
11. [Monitoring Schedule](#11-monitoring-schedule)

---

## 1. Overview

This is a 4-agent SEO automation pipeline that runs entirely in Claude Code / Cowork. It produces, publishes, validates, and monitors SEO content for Workspaceco (workspacecooutsourcing.com).

**The pipeline:**

```
SEO1 (Content Engine)      →  Drafts articles, briefs, HTML, LinkedIn mirrors
        ↓
SEO2-A (WP Publisher)      →  Publishes to WordPress via REST API + Rank Math
        ↓
SEO2-B (Rich Results)      →  Validates FAQPage JSON-LD passes Google's test
        ↓
SEO3 (Citation Monitor)    →  Tracks AI citations across ChatGPT, Perplexity, Google
```

Each agent is a Claude Code **skill** that you invoke with a slash command or natural language. They are self-contained — each knows its job and its rules.

---

## 2. Prerequisites and Setup

### What You Need Before Starting

- [ ] **Claude Code / Cowork** installed and running
- [ ] **Claude in Chrome** MCP extension installed ([see setup guide](setup/MCP-SETUP-GUIDE.md))
- [ ] **WordPress admin account** on workspacecooutsourcing.com (Administrator role)
- [ ] **Skills installed** — all 4 skill folders placed in your project's `.claude/skills/` directory
- [ ] **Project folder** — a working directory for your SEO content files

### Installing the Skills

1. Copy the entire `skills/` folder from this handoff package
2. Place it at: `[your-project-folder]/.claude/skills/`
3. Your folder structure should look like:

```
[your-project-folder]/
├── .claude/
│   └── skills/
│       ├── seo1-content-engine/
│       │   ├── SKILL.md
│       │   └── references/
│       │       └── html-patterns.md
│       ├── seo2a-wp-publisher/
│       │   └── SKILL.md
│       ├── seo-rich-results-tester/
│       │   └── SKILL.md
│       ├── seo-citation-monitor/
│       │   ├── SKILL.md
│       │   └── references/
│       │       └── day-1-baseline-summary.md
│       └── seo-sop/
│           └── SKILL.md
├── WSC-SEO/
│   ├── content-drafts/     ← Article drafts go here
│   ├── linkedin/           ← LinkedIn mirrors go here
│   └── monitoring/         ← Citation reports go here
└── templates/              ← Blank templates for reference
```

4. **Update SEO2-A credentials:** Open `skills/seo2a-wp-publisher/SKILL.md` and replace the `[YOUR_...]` placeholders with your WordPress username and Application Password

### Verify Installation

Open Claude Code / Cowork in your project folder and type:
```
/seo-sop
```
If the interactive SOP skill responds, your skills are installed correctly.

---

## 3. Phase 1: Content Planning

**Agent:** SEO1 (Content Engine)
**Purpose:** Plan a sprint of new articles with detailed briefs before drafting

### When to Use
- Starting a new batch of articles
- Planning the next sprint
- Need to define topics, keywords, and outlines before writing

### How to Run

**Option A — Ask naturally:**
> "Plan the next sprint of 3 articles targeting [topic area]. Create content briefs."

**Option B — Invoke the skill directly:**
> "/seo1 Create Sprint 3 content briefs for 3 new articles targeting [topics]"

### What SEO1 Produces

For each article brief:
- Slug and focus keyword
- Meta title (under 60 chars) and meta description (under 155 chars)
- AEO angle (the AI query the article will answer)
- H2 heading outline with section descriptions
- 5 FAQ questions for the schema
- Target word count

### What You Do Next

1. Review each brief
2. Approve, modify, or reject
3. Once approved, move to Phase 2 (Drafting)

### Example Prompt

> "Create content briefs for 3 new articles:
> - Article 16: Virtual assistant for landscaping businesses Australia
> - Article 17: How to manage a remote VA for your trades business
> - Article 18: Virtual assistant vs hiring a local office admin for tradies
>
> Follow the Sprint brief format. Include AEO angles, H2 outlines, and FAQ questions."

---

## 4. Phase 2: Content Drafting

**Agent:** SEO1 (Content Engine)
**Purpose:** Draft full articles, convert to HTML, create LinkedIn mirrors

### Step 2A: Draft the Article

**Prompt:**
> "Draft Article [N] based on the approved brief. Full article with FAQ section and FAQPage JSON-LD."

**What SEO1 produces:**
- 2,000-3,600 word article in markdown
- Answer-first opening
- 6-10 H2 sections with substantive content
- 5+ FAQ Q&A pairs with full paragraph answers
- FAQPage JSON-LD (minified, single-line)
- CTA with link to /bookcall

**Review checklist before proceeding:**
- [ ] Content is accurate and on-brand
- [ ] FAQ answers are substantive (not one-liners)
- [ ] Australian English spelling
- [ ] Word count meets minimum (2,000+)

### Step 2B: Convert to HTML for WordPress

**Prompt:**
> "Convert Article [N] to HTML for WordPress publishing. Include the Rank Math meta section and SEO2-A notes."

**What SEO1 produces:**
- `[RANK MATH META]` section (title, description, focus keyword)
- `[FULL ARTICLE HTML]` — production-ready HTML
- `[NOTES FOR SEO2-A]` — Post ID target, slug, category, flags

### Step 2C: Create LinkedIn Mirror (Optional — New Articles Only)

**Note on current status:** LinkedIn mirrors for Articles 1–12 are already written and compiled at `WSC-SEO/linkedin/linkedin-all-articles-handoff.md`. They have NOT been posted to LinkedIn yet. That is a manual copy-paste step (see below). The WordPress publishing pipeline does NOT depend on LinkedIn — proceed with new articles regardless of LinkedIn status.

**For new articles (13+), prompt:**
> "Create a LinkedIn article mirror for Article [N]. 900-1,200 words."

**To post any LinkedIn mirror:**
LinkedIn articles are a manual step — Claude cannot post to LinkedIn on your behalf.
1. Open `WSC-SEO/linkedin/linkedin-all-articles-handoff.md`
2. Find the article section (marked `## ARTICLE N`)
3. Go to linkedin.com → Write article
4. Copy-paste the content
5. Publish

**Format reminder:** LinkedIn mirrors are 900–1,200 words, first-person tone, H2 subheadings, no JSON-LD schema, CTA at the end linking to /bookcall.

---

## 5. Phase 3: Publishing

**Agent:** SEO2-A (WordPress Publisher)
**Purpose:** Publish the HTML to workspacecooutsourcing.com and set Rank Math meta

### Before You Start

- [ ] Make sure you're logged into `workspacecooutsourcing.com/wp-admin` in Chrome
- [ ] Have the HTML-converted article ready (from Phase 2)

### How to Run

**Prompt:**
> "Publish Article [N] to WordPress. The content is in [file path]."

Or if the content was just produced in the same session:
> "Now publish that article to WordPress."

### What SEO2-A Does (Automatically)

1. Reads and parses the article content
2. Converts markdown to WordPress HTML (if not already converted)
3. Checks for slug conflicts
4. Validates the JSON-LD
5. Publishes via WordPress REST API (Category ID 6)
6. Sets Rank Math meta (title, description, focus keyword)
7. Verifies the live page (title, meta, JSON-LD integrity, no BR corruption)
8. Reports: Post ID, URL, status, verification results

### What You Do

1. Review the publish report
2. Confirm the live URL loads correctly in your browser
3. Note the Post ID for the article registry
4. Move to Phase 4 (Validation)

### Updating an Existing Post

> "Update Article [N] (Post ID [XXXX]) with the revised content."

SEO2-A will PATCH the existing post without changing the URL.

---

## 6. Phase 4: Schema Validation

**Agent:** SEO2-B (Rich Results Tester)
**Purpose:** Confirm FAQPage JSON-LD passes Google's Rich Results Test

### How to Run

**Single article:**
> "Run the Rich Results Test on Article [N] at [URL]."

**Batch test:**
> "Test all 12 articles for Rich Results. Report pass/fail for each."

### What SEO2-B Does

1. Navigates to Google's Rich Results Test tool
2. Enters the article URL and runs the test
3. Extracts the FAQPage JSON-LD from the live page
4. Checks for BR-tag corruption
5. Reports: PASS/FAIL, FAQ count, any errors

### Reading the Results

- **PASS:** FAQPage detected, correct Q/A count, no errors, no BR corruption
- **FAIL:** Something is wrong — SEO2-B will diagnose and tell you what to fix

### If a Test Fails

SEO2-B will provide the diagnosis. Common fixes:
1. **BR corruption:** The JSON-LD wasn't minified — go back to SEO1 to fix, then republish with SEO2-A
2. **FAQPage missing:** Publishing error — use SEO2-A to update the post
3. **Wrong Q/A count:** Content mismatch — check the source markdown

### Completion Record

> "Produce the Rich Results completion record as an Excel file."

SEO2-B will generate a branded `.xlsx` with pass/fail status for every article.

---

## 7. Phase 5: Citation Monitoring

**Agent:** SEO3 (Citation Monitor)
**Purpose:** Track whether Workspaceco appears in AI-generated answers

### Monitoring Types

| Type | Queries | Frequency |
|------|---------|-----------|
| **Quick check** | Tier 1 only (Q5, Q7-Q10) | Weekly |
| **Full sweep** | All 10 queries | Monthly |
| **Spot check** | Specific queries | As needed |

### How to Run

**Weekly quick check:**
> "Run a quick citation check — Tier 1 queries."

**Monthly full sweep:**
> "Run a full citation sweep — all 10 queries across all 3 tools."

**Spot check specific query:**
> "Check if we're showing up for 'ServiceM8 virtual assistant Australia' on all 3 tools."

### What SEO3 Checks

For each query, across all 3 tools (ChatGPT, Perplexity, Google AI Overviews):
- Is Workspaceco mentioned?
- Is Workspaceco linked/cited as a source?
- Which competitors appear instead?
- Does a Google AI Overview appear?

### Understanding the Report

**Citation score:** X/30 — how many of the 30 total checks (10 queries x 3 tools) mention Workspaceco
- **Baseline (April 3, 2026):** 4/30 (13%)
- **Goal:** See this number increase over 30, 60, and 90 days

**WINS:** New citations since last check
**LOSSES:** Citations that disappeared since last check

### The 10 Standard Queries

1. virtual assistant for Australian trades businesses
2. VA for plumbers Australia
3. VA for electricians Australia
4. VA for builders Australia
5. ServiceM8 virtual assistant Australia
6. Tradify virtual assistant Australia
7. SimPRO virtual assistant Australia
8. how much does a VA cost in Australia
9. how to onboard a virtual assistant for a trades business
10. best virtual assistant company for Australian trades businesses

### Reports Are Saved To

`/WSC-SEO/monitoring/` with naming:
- Weekly: `week-X-citation-check-YYYY-MM-DD.md`
- Monthly: `monthly-report-X-YYYY-MM-DD.md`
- Spot checks: `spot-check-YYYY-MM-DD.md`

---

## 8. Standing Rules

These rules apply across ALL agents. They exist because of hard-won lessons from production issues.

### JSON-LD Rules
1. **FAQPage JSON-LD must be minified to a SINGLE LINE** — no line breaks, no indentation. WordPress's `wpautop` filter inserts `<br>` tags into multi-line JSON and corrupts the schema.
2. **No HowTo schema** — Google deprecated it in September 2023. Never include it.
3. **JSON-LD placement:** Between the last FAQ answer and the final CTA heading. Not in `<head>`, not at the end.
4. **Escape characters:** Use `\u2019` for curly apostrophes, `\u2014` for em dashes in JSON-LD strings.

### Content Rules
5. **Australian English** — specialisation, organisation, colour, licence (not American spelling)
6. **Answer-first openings** — first 2 sentences directly answer the searcher's query
7. **5+ FAQ questions** with full paragraph answers (not one-liners)
8. **CTA always links to** `https://workspacecooutsourcing.com/bookcall`
9. **Clean semantic HTML only** — `<p>`, `<h2>`, `<h3>`, `<strong>`, `<a>`, `<table>`, `<ul>`, `<ol>`. No inline styles, no Gutenberg blocks, no shortcodes.

### WordPress Rules
10. **Category ID 6** = "Virtual Assistant Tips" — all content goes here
11. **Never delete and republish** — always update in place (URL stability)
12. **PATCH, not PUT** — when updating posts, to avoid overwriting unintended fields
13. **Check slug conflicts** before every new post

### Monitoring Rules
14. **Non-critical "missing image" warning** on articles is expected — not an error
15. **Use the 10 standard queries verbatim** — consistency matters for longitudinal comparison

---

## 9. Troubleshooting

### Publishing Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| 403 "Cookie check failed" | WordPress nonce expired | Navigate to any wp-admin page in Chrome to refresh the session |
| Slug gets `-2` appended | Another post uses that slug | Have SEO2-A check for and trash conflicting posts first |
| JSON-LD has `<br>` tags | Multi-line JSON-LD processed by wpautop | Ensure the `<script>` block is on a single line — no line breaks |
| `wpApiSettings undefined` | Chrome not on wp-admin page | Navigate to a post editor page first |
| fetch() returns undefined | Async promise not awaited | SEO2-A handles this — it stores results in window variables |
| Rank Math meta not saving | Wrong nonce or endpoint | Use `rankMath.restNonce` (not `wpApiSettings.nonce`) for Rank Math calls |

### Rich Results Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| FAQPage not detected | JSON-LD corrupted or missing | Check page source for the `<script>` block — fix and republish |
| Test shows "HowTo missing" | HowTo is deprecated | Ignore — this is expected |
| Test page won't load | Google rate limiting | Wait 30 seconds and retry, or use the direct URL method |

### Citation Monitoring Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| ChatGPT gives generic response | Free tier, no web search | Record as "None named (generic)" — this is expected behavior |
| Perplexity autocomplete interferes | Typing in search box | Use direct URL: `perplexity.ai/search?q=...` |
| Google AI Overview not appearing | Google varies AIO display | Record as "AIO: No" — check again next cycle |

---

## 10. Published Article Registry

| # | Article Title | Post ID | Slug | WordPress | LinkedIn |
|---|--------------|---------|------|-----------|----------|
| 1 | VA for Australian Trades | 1784 | va-for-australian-trades-business | Published | Mirror written — not posted |
| 2 | ServiceM8 VA | 1787 | servicem8-virtual-assistant | Published | Mirror written — not posted |
| 3 | VA for Plumbers | 1788 | virtual-assistant-plumbers-australia | Published | Mirror written — not posted |
| 4 | VA Cost vs Local Hire | 1789 | va-cost-vs-local-hire-australia | Published | Mirror written — not posted |
| 5 | VA for Electricians | 1801 | virtual-assistant-electricians-australia | Published | Mirror written — not posted |
| 6 | VA for Builders | 1803 | virtual-assistant-builders-australia | Published | Mirror written — not posted |
| 7 | Tradify VA | 1805 | tradify-virtual-assistant-australia | Published | Mirror written — not posted |
| 8 | SimPRO VA | 1843 | simpro-virtual-assistant-australia | Published | Mirror written — not posted |
| 9 | VA for HVAC | 1808 | virtual-assistant-hvac-australia | Published | Mirror written — not posted |
| 10 | Onboarding a VA | 1810 | how-to-onboard-virtual-assistant-trades-business | Published | Mirror written — not posted |
| 11 | Filipino VA Safe? | 1813 | hiring-filipino-va-safe-australian-businesses | Published | Mirror written — not posted |
| 12 | WSC vs Competitors | 1819 | workspaceco-vs-competitors-virtual-assistant-australia | Published | Mirror written — not posted |

**Base URL:** `https://workspacecooutsourcing.com/[slug]/`

**LinkedIn mirrors:** All 12 are written and compiled in `WSC-SEO/linkedin/linkedin-all-articles-handoff.md`. They have NOT been posted to LinkedIn yet. Posting is a manual step — see Phase 2, Step 2C for instructions. LinkedIn is independent of the WordPress pipeline; you can continue with new articles without waiting for LinkedIn.

When new articles are published, add them to this table with their Post ID and update both status columns.

---

## 11. Monitoring Schedule

### Weekly (Every Monday)
- Run Tier 1 citation check (Q5, Q7, Q8, Q9, Q10 across all 3 tools = 15 checks)
- Save to `/WSC-SEO/monitoring/week-X-citation-check-YYYY-MM-DD.md`

### Biweekly (1st and 15th)
- Run Tier 2 queries (Q1, Q6) in addition to Tier 1

### Monthly (1st of each month)
- Run full sweep — all 10 queries across all 3 tools (30 checks)
- Compare against baseline (4/30) and previous month
- Save to `/WSC-SEO/monitoring/monthly-report-X-YYYY-MM-DD.md`

### After Publishing New Articles
- Wait 7-14 days for indexing
- Run Rich Results Test (SEO2-B) on new articles
- Run spot citation check for queries the new article targets

---

*This SOP covers the complete Workspaceco SEO pipeline. For interactive guidance, use the `/seo-sop` skill in Claude Code / Cowork.*
