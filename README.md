# Cold Outreach
### A Claude Code Skill by [@tenfoldmarc](https://www.instagram.com/tenfoldmarc)

Find leads, write personalized cold emails, and send them on autopilot. Tell Claude who you're targeting and what you're offering. It scrapes the leads, qualifies them, writes personalized emails that don't sound like spam, loads everything into Instantly, and launches your campaign.

---

## What It Does

1. You define your target (who, what, how many, where)
2. Claude scrapes leads from Google Maps, Instagram, or websites using Apify
3. Scores and qualifies every lead on a 1-10 scale
4. Writes personalized cold emails — each one references something specific about the lead
5. Shows you 3 sample emails for approval before writing the rest
6. Loads leads + emails into Instantly with a 3-email follow-up sequence
7. Launches the campaign with safe sending limits

---

## Requirements

- A Mac, Linux, or Windows computer
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and working
- An [Apify](https://apify.com) account (free tier works — pay per scrape)
- An [Instantly](https://instantly.ai) account with at least one warmed sending email

Don't worry about connecting these manually — the skill walks you through everything on first run.

---

## Install

### Step 1 — Open your terminal

**Mac:** Press `Command + Space`, type **Terminal**, hit Enter.
**Windows:** Press `Win + R`, type **cmd**, hit Enter. (If you have Git Bash, use that instead.)
**Linux:** Open your terminal app.

### Step 2 — Run this command

Copy-paste this entire line and hit Enter:

```bash
git clone https://github.com/tenfoldmarc/cold-outreach-skill ~/.claude/skills/cold-outreach
```

### Step 3 — Open Claude Code

In the same terminal window, type:

```bash
claude
```

### Step 4 — Run the skill

Type:

```
/cold-outreach
```

First run walks you through connecting Apify and Instantly. Takes about 2 minutes.

---

## Usage

**Full campaign from scratch:**
```
/cold-outreach
Target: dentists in Dallas, TX
Offer: AI-powered appointment booking that fills cancellations automatically
Leads: 50
```

**Target Instagram creators:**
```
/cold-outreach
Target: fitness coaches on Instagram with 10K-50K followers
Offer: done-for-you digital product launch
Leads: 25
Geography: US
```

---

## The Email Sequence

The skill builds a 3-email sequence automatically:

| Email | Day | Purpose |
|-------|-----|---------|
| **Cold Open** | Day 0 | Personalized first touch — specific to each lead |
| **Follow-Up** | Day 3 | Short reminder with one new value point |
| **Final Tap** | Day 7 | Soft close with an easy out |

Each email is under 100 words. No corporate speak. No spam triggers.

---

## Safety

- Max 20-30 emails/day per sending account
- CAN-SPAM / CASL / GDPR compliant
- Cost estimates shown before every scrape
- Sample emails shown for approval before the full batch
- Unsubscribe mechanism included (via Instantly)

---

## Updating

```bash
cd ~/.claude/skills/cold-outreach && git pull
```

---

## Built By

[@tenfoldmarc](https://www.instagram.com/tenfoldmarc) — Follow for daily AI automation walkthroughs. Real systems, not theory.
