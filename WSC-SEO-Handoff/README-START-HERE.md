# Workspaceco SEO Pipeline — Start Here

Welcome! This package contains everything you need to run Workspaceco's 4-agent SEO automation pipeline on your own Claude Code / Cowork.

---

## What's In This Package

```
WSC-SEO-Handoff/
│
├── README-START-HERE.md          ← You are here
├── SOP-WSC-SEO-Pipeline.md       ← Full step-by-step operating guide
│
├── skills/                       ← Drop these into your .claude/skills/ folder
│   ├── seo1-content-engine/      ← Drafts articles, briefs, HTML, LinkedIn mirrors
│   ├── seo2a-wp-publisher/       ← Publishes to WordPress via REST API
│   ├── seo-rich-results-tester/  ← Validates FAQPage schema on Google
│   ├── seo-citation-monitor/     ← Tracks AI citations (ChatGPT, Perplexity, Google)
│   └── seo-sop/                  ← Interactive guide (invoke with /seo-sop)
│
├── templates/                    ← Blank templates for reference
│   ├── content-brief-template.md
│   ├── article-template.md
│   └── citation-report-template.md
│
└── setup/
    └── MCP-SETUP-GUIDE.md        ← How to set up Chrome MCP + WordPress access
```

---

## Quick Setup (5 Minutes)

### Step 1: Install Chrome MCP
Follow the instructions in [`setup/MCP-SETUP-GUIDE.md`](setup/MCP-SETUP-GUIDE.md) to install the Claude in Chrome extension.

### Step 2: Copy Skills
Copy the entire `skills/` folder into your project at:
```
[your-project]/.claude/skills/
```

### Step 3: Set Your WordPress Credentials
Open `skills/seo2a-wp-publisher/SKILL.md` and replace the `[YOUR_...]` placeholders with your WordPress admin username and Application Password.

### Step 4: Create Your Folder Structure
Create these folders in your project:
```
WSC-SEO/
├── content-drafts/
├── linkedin/
└── monitoring/
```

### Step 5: Verify
Open Claude Code / Cowork in your project and type `/seo-sop`. If the interactive guide responds, you're all set.

---

## The 4 Agents — What They Do

| Agent | Skill Name | What It Does |
|-------|-----------|--------------|
| **SEO1** | seo1-content-engine | Writes articles, briefs, HTML conversions, LinkedIn mirrors |
| **SEO2-A** | seo2a-wp-publisher | Publishes content to WordPress and sets Rank Math SEO meta |
| **SEO2-B** | seo-rich-results-tester | Validates FAQPage JSON-LD passes Google's Rich Results Test |
| **SEO3** | seo-citation-monitor | Monitors AI tools (ChatGPT, Perplexity, Google) for brand mentions |

**Pipeline flow:** SEO1 → SEO2-A → SEO2-B → SEO3

---

## How to Get Started

**Option 1: Use the interactive guide**
Type `/seo-sop` in Cowork — it will ask what you want to do and walk you through it.

**Option 2: Read the full SOP**
Open [`SOP-WSC-SEO-Pipeline.md`](SOP-WSC-SEO-Pipeline.md) for the complete step-by-step guide.

**Option 3: Just start talking**
The skills respond to natural language. Try:
- "Draft a content brief for a new article about [topic]"
- "Publish Article 13 to WordPress"
- "Run a quick citation check"
- "Test Article 10 for Rich Results"

---

## What's Already Done

- 12 articles published and live on workspacecooutsourcing.com
- All 12 pass Rich Results Test (FAQPage validated)
- Baseline citation score established: 4/30 (April 3, 2026)
- Sprint 2 briefs prepared (Articles 13-15)
- 12 LinkedIn article mirrors written and compiled (`WSC-SEO/linkedin/linkedin-all-articles-handoff.md`)

## What's Still Pending

- **LinkedIn publishing** — all 12 LinkedIn mirrors are written and ready in `WSC-SEO/linkedin/linkedin-all-articles-handoff.md`. They have NOT been posted to LinkedIn yet. This is a manual step (copy-paste into LinkedIn Articles). The WordPress pipeline is completely independent of LinkedIn — you can continue publishing new WordPress articles without waiting for LinkedIn to be done.

See the [Article Registry](SOP-WSC-SEO-Pipeline.md#10-article-registry) in the SOP for the full list with Post IDs and slugs.

---

## Need Help?

- **Not sure which agent to use?** → Type `/seo-sop` for guidance
- **Something broke?** → Check the [Troubleshooting section](SOP-WSC-SEO-Pipeline.md#9-troubleshooting) in the SOP
- **Want to customise the pipeline?** → Edit the SKILL.md files in `.claude/skills/` — they're plain markdown, fully editable
