---
name: cold-outreach
description: "Find leads, write personalized cold emails, and send them on autopilot. Uses Apify for lead scraping and Instantly for email campaigns."
---

End-to-end cold outreach pipeline: find leads, qualify them, write personalized emails, load into Instantly, and launch.

## Step 0 — First-Time Setup

Check if `~/.claude/skills/cold-outreach/config.json` exists.

**If it exists:** Read it, load preferences. Skip to Step 1.

**If it does NOT exist:** Run this setup:

1. Say:
   ```
   Welcome to /cold-outreach! Let's get you set up. This takes about 2 minutes and only happens once.
   ```

2. Ask:
   - "What's your name?" (used in email sign-offs)
   - "What's your business/brand name?"
   - "Describe your email tone in one sentence." (e.g. "direct, casual, no corporate speak" or "friendly and professional"). Or say "default" and I'll use a direct, no-fluff style.

3. Check Apify MCP (required for lead scraping):
   - Try `mcp__apify__search-actors` with query "google maps scraper"
   - If it works → "Apify connected."
   - If it fails →
     ```
     Apify is required for scraping leads. To set it up:
     1. Create a free account at https://apify.com
     2. Go to Settings → Integrations and copy your API token
     3. Exit Claude Code (type /exit)
     4. Run: claude mcp add apify -- npx -y @anthropic-ai/apify-mcp-server
     5. When prompted, paste your API token
     6. Reopen Claude Code and run /cold-outreach again
     ```
     **Stop here. Do not proceed without Apify.**

4. Check Instantly MCP (required for sending):
   - Try `mcp__instantly__list_campaigns`
   - If it works → "Instantly connected."
   - If it fails →
     ```
     Instantly is required for sending emails. To set it up:
     1. Create an account at https://instantly.ai
     2. Go to Settings → API and copy your API key
     3. Exit Claude Code (type /exit)
     4. Run: claude mcp add instantly -- npx -y @anthropic-ai/instantly-mcp-server
     5. When prompted, paste your API key
     6. Reopen Claude Code and run /cold-outreach again
     ```
     **Stop here. Do not proceed without Instantly.**

5. Save config:
   ```json
   {
     "name": "User Name",
     "brand": "Brand Name",
     "emailTone": "direct, no-fluff, real talk",
     "setupComplete": true,
     "setupDate": "2026-03-26"
   }
   ```

6. Say: "Setup complete! Let's build your first outreach campaign."

---

## Step 1 — Define the Target

Before doing anything, ask these four questions and wait for answers:

1. **"Who are you trying to reach?"** — industry, role, company size
2. **"What are you offering?"** — the pitch/value prop in one sentence
3. **"How many leads do you want?"** — 10, 50, 100, etc.
4. **"What geography?"** — US, Canada, specific cities, etc.

Do not proceed until all four are answered.

---

## Step 2 — Find Leads

Use Apify MCP to scrape leads based on the target criteria.

### For local businesses (Google Maps):
1. Search for a scraper: `mcp__apify__search-actors` with query "google maps scraper"
2. Pick the top-rated pay-per-use actor (`isOfficialApify: true` preferred)
3. Check details with `mcp__apify__fetch-actor-details` before running
4. Use `mcp__apify__call-actor` to scrape businesses matching the target criteria
5. Extract: **business name, email, phone, website, rating, review count, address**
6. Monitor with `mcp__apify__get-actor-run`, get results with `mcp__apify__get-actor-output`

### For Instagram creators/influencers:
1. Search for an Instagram scraper: `mcp__apify__search-actors` with query "instagram scraper"
2. Pick the best pay-per-use actor, check details
3. Run with `resultsType: "details"`, `resultsLimit` matching the requested lead count
4. Seed with relevant similar accounts — avoid pure hashtag scraping
5. Extract: **handle, follower count, bio, email (from bio), website**
6. For emails not found in bio, search Apify for "instagram email scraper" and run enrichment

### For websites/companies:
1. Search for a contact scraper: `mcp__apify__search-actors` with query "contact info scraper"
2. Pick best pay-per-use actor, run with target URLs
3. Extract: **email, phone, social links, contact names**

### Actor selection rules:
- Always check actor details with `mcp__apify__fetch-actor-details` before running
- Pay-per-use only (PAY_PER_EVENT or PRICE_PER_DATASET_ITEM)
- Prefer `isOfficialApify: true` actors
- Unofficial actors: rating 4.5+, decent review count, high success rate

### Before running any scrape:
Show estimated cost and wait for confirmation.

---

## Step 3 — Qualify & Score

Score each lead 1-10 based on:
- **Relevance** to the offer (does their business/profile match?)
- **Size** — company size, follower count, review count
- **Activity** — recent posts, recent reviews, active website
- **Email availability** — have a direct email vs. generic info@
- **Geographic match** — in the target area or not

Present the qualified leads:

```
Lead Report — [count] found, [count] qualified
━━━━━━━━━━━━━━━━━━
Score 8-10: [count] leads (send immediately)
Score 5-7: [count] leads (worth a shot)
Score 1-4: [count] leads (skip)
```

Show the top 10 leads with full details: name, email, website/handle, score, and the reason for the score.

Then ask: **"Want to proceed with the [8+] leads, include the 5-7s too, or adjust the criteria?"**

---

## Step 4 — Write Personalized Emails

### Before writing:
- Check if `~/.claude/skills/cold-outreach/email-voice.md` exists — if so, read it and match the tone
- Otherwise, use the email tone from config

### Email structure (under 100 words total):

```
Subject: [personalized, curiosity-driven, under 6 words]

[1 sentence — personalized observation about THEM. Something specific: a recent post, their business, their website, a review they got.]

[2-3 sentences — what you do and why it matters to them specifically. No generic "we help businesses grow" garbage.]

[1 sentence CTA — reply, book a call, or check a link. One action, not three.]

[Name from config]
```

### Rules:
- No "I hope this email finds you well"
- No "I came across your profile and was impressed"
- No "Would love to pick your brain"
- No spammy urgency ("limited spots", "act now")
- Every email must reference something specific about the lead — not a template with [FIRST_NAME] swapped in
- Subject lines: lowercase, no clickbait, feels like a friend texting

### Approval flow:
1. Write 3 sample emails from the qualified list
2. Present them for review
3. Wait for approval or revision notes
4. Only after approval, generate the rest

---

## Step 5 — Load into Instantly

Use Instantly MCP tools to set up the campaign:

### 1. Create the campaign:
```
mcp__instantly__create_campaign
- name: descriptive name with date (e.g. "Local Dentists - Dallas - Mar 2026")
```

### 2. Add leads in bulk:
```
mcp__instantly__add_leads_to_campaign_or_list_bulk
- Include for each lead:
  - email (required)
  - first_name
  - last_name
  - company_name
  - Custom variables for personalization:
    - personalized_line (the opening line)
    - value_prop (the specific pitch for this lead)
    - cta_link (if applicable)
```

### 3. Build the 3-email sequence:

**Email 1 — Day 0: The Cold Open**
- The personalized email from Step 4
- Uses {{personalized_line}} and {{value_prop}} variables

**Email 2 — Day 3: The Follow-Up**
- Short (2-3 sentences max)
- Reference Email 1: "Sent you a note a few days ago about..."
- Add one new value point or proof point they didn't see before
- Soft CTA

**Email 3 — Day 7: The Final Tap**
- Shortest email in the sequence (1-2 sentences)
- Soft close with an easy out: "No worries if the timing isn't right — just wanted to make sure this landed."
- Final CTA

### 4. Configure sending:
- Recommend 20-30 emails/day per sending account to protect deliverability
- Schedule during business hours in the target's timezone
- If they have multiple sending accounts in Instantly, spread the load

---

## Step 6 — Launch & Monitor

### Launch:
```
mcp__instantly__activate_campaign
```

Confirm the campaign is live and tell the user:
- How many leads are loaded
- The sending schedule (emails/day)
- When the first emails will go out
- When to expect the first replies

### Monitor (after 48 hours):
```
mcp__instantly__get_campaign_analytics
```

Report on:
- **Open rate** — target: 40%+ (if below 30%, subject lines need work)
- **Reply rate** — target: 5-10% (if below 3%, email copy needs work)
- **Bounce rate** — should be under 5% (if higher, lead quality issue)

Suggest adjustments based on the numbers.

---

## Cost Reference

| Item | Cost | Notes |
|------|------|-------|
| Google Maps scraping | ~$0.003/lead | Apify pay-per-result |
| Instagram profiles | ~$0.002/profile | Apify pay-per-result |
| Email enrichment | ~$0.006/profile | Apify pay-per-result |
| Website scraping | ~$0.002/page | Apify pay-per-result |
| Instantly sending | Per their plan | Check account limits |

Always show estimated costs and get confirmation before running scrapers.

---

## Safety Rules — Non-Negotiable

1. **Never send more than 30 emails/day per sending account** without proper warmup
2. **Always check if the Instantly account has warmed sending accounts** before activating
3. **Never email people who have opted out** — respect unsubscribe lists
4. **Comply with CAN-SPAM / CASL / GDPR:**
   - Include sender's physical address (in Instantly settings)
   - Include unsubscribe mechanism (Instantly handles this)
   - Don't use deceptive subject lines
5. **Never scrape personal emails** from platforms that prohibit it without user acknowledgment
6. **Always show costs and get approval** before running paid scrapers
7. **Always show sample emails and get approval** before generating the full batch

---
Built by [@tenfoldmarc](https://instagram.com/tenfoldmarc). Follow for daily AI automation builds — real systems, not theory.
