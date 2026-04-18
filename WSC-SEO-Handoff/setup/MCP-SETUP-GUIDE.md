# MCP Tools Setup Guide — Workspaceco SEO Pipeline

This guide walks you through setting up the MCP (Model Context Protocol) tools that the SEO skills need to operate. You only need to do this once.

---

## What You Need

The SEO pipeline uses these MCP tools:

| Tool | Used By | Purpose |
|------|---------|---------|
| **Claude in Chrome** | SEO2-A, SEO2-B, SEO3 | Browser automation — publishing to WordPress, running Rich Results tests, checking AI tools |
| **Claude Preview** | Optional | Preview HTML content before publishing |

**SEO1 (Content Engine) requires no MCP tools** — it only generates text/markdown/HTML content.

---

## Step 1: Install Claude in Chrome Extension

Claude in Chrome gives Claude Code the ability to control a Chrome browser tab — navigate pages, click elements, fill forms, read page content, and execute JavaScript.

### Installation

1. Open Google Chrome
2. Go to the Chrome Web Store and search for **"Claude in Chrome"** (by Anthropic)
3. Click **"Add to Chrome"** → **"Add Extension"**
4. You'll see the Claude icon appear in your Chrome toolbar
5. Click the icon and follow the one-time authentication flow

### Verify It Works

1. Open Claude Code (or Cowork)
2. Ask: "Can you read the current page in Chrome?"
3. If Claude responds with the page content, the extension is working

### Tips

- Keep Chrome open while running SEO skills — Claude needs an active browser window
- If Claude says it can't connect to Chrome, try:
  - Clicking the Claude in Chrome extension icon to re-authenticate
  - Closing and reopening Chrome
  - Restarting your Claude Code / Cowork session

---

## Step 2: WordPress Admin Access

SEO2-A (the publisher) needs access to the WordPress admin panel at `workspacecooutsourcing.com`.

### What You Need

1. **A WordPress Administrator account** on workspacecooutsourcing.com
2. **An Application Password** (optional, but recommended as backup)

### Setting Up Your Application Password

1. Log into `workspacecooutsourcing.com/wp-admin`
2. Go to **Users → Profile** (or click your name in the top-right → Edit Profile)
3. Scroll down to the **"Application Passwords"** section
4. Enter a name (e.g., "Claude Cowork") in the "New Application Password Name" field
5. Click **"Add New Application Password"**
6. **Copy the generated password immediately** — it won't be shown again
7. Store it securely

### Update the SEO2-A Skill

Open `skills/seo2a-wp-publisher/SKILL.md` and replace the placeholders:
- `[YOUR_WP_USERNAME]` → your WordPress username
- `[YOUR_APP_PASSWORD_NAME]` → the name you gave the app password (e.g., "Claude Cowork")
- `[YOUR_APP_PASSWORD]` → the generated password

### Preferred Method: Browser Session

Most of the time, SEO2-A uses your logged-in Chrome browser session instead of the Application Password. Just make sure you're logged into wp-admin in Chrome before running the publisher skill.

---

## Step 3: Verify Your Setup

Run these quick checks to confirm everything is working:

### Check 1: Chrome MCP
Ask Claude: *"Navigate to workspacecooutsourcing.com in Chrome and tell me the page title."*
- **Expected:** Claude navigates and reports the page title
- **If it fails:** Re-install or re-authenticate the Chrome extension

### Check 2: WordPress Access
Ask Claude: *"Navigate to workspacecooutsourcing.com/wp-admin in Chrome."*
- **Expected:** Claude sees the WordPress dashboard (you must be logged in)
- **If it fails:** Log into wp-admin manually in Chrome first, then retry

### Check 3: Test a Read-Only API Call
Ask Claude: *"In the Chrome tab with wp-admin open, run this JavaScript: `wpApiSettings.nonce`"*
- **Expected:** Claude returns a nonce string (a series of characters)
- **If it fails:** Navigate to any post editor page first (`/wp-admin/post.php?post=1784&action=edit`)

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "Claude can't connect to Chrome" | Click the Chrome extension icon to re-auth, or restart Chrome |
| "wpApiSettings is not defined" | Navigate to a wp-admin editor page first (not the dashboard) |
| 403 errors on WordPress API | Your session expired — navigate to any wp-admin page to refresh |
| Chrome extension not showing in toolbar | Check chrome://extensions/ and make sure it's enabled |
| "Permission denied" on API calls | Confirm your WordPress account has Administrator role |

---

## What About n8n?

If you're considering running parts of this pipeline in n8n instead of Claude Code:

- **SEO1 (Content Engine):** Could partially work via Claude API calls, but you'd lose the iterative drafting, auditing, and HTML conversion quality
- **SEO2-A (Publisher):** n8n has WordPress nodes, but the chunking strategy, Rank Math API, and post-publish verification would need custom code nodes
- **SEO2-B (Rich Results):** Requires live browser automation on Google — not feasible in n8n without Puppeteer
- **SEO3 (Citation Monitor):** Requires live browser sessions on ChatGPT, Perplexity, and Google — not feasible in n8n

**Recommendation:** Keep the full pipeline in Claude Code / Cowork. It was built for this environment and all four agents work out of the box here.
