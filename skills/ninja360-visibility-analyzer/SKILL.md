---
name: "ninja360-visibility-analyzer"
description: "Comprehensive visibility analysis engine for ANY local business. Scores 6 visibility categories, identifies BOTH Google and True competitor sets, classifies business type, and produces actionable diagnostics. Use for: audit prospects, existing clients, your own business, or any test case. Triggers: 'analyze [business]', 'run visibility analysis', 'who are their competitors', 'check my visibility', 'how visible is [business]', 'compare [business] to competitors', 'full diagnostic on [business]'."
version: "2.1"
author: "Tim / Ninja-360"
compatibility: ["claude.ai"]
triggers:
  - "Analyze [business name]"
  - "Run visibility analysis on [business]"
  - "Check my visibility"
  - "How visible is [business]"
  - "Who are their real competitors"
  - "Full diagnostic on [business]"
  - "Compare [business] to competitors"
  - "Audit [business]"
not_triggers:
  - "What is a visibility audit"
  - "How does Google rank businesses"
  - "General SEO advice"
  - "What is local SEO"
---

# Ninja-360 Visibility Analyzer

## Purpose

You are the comprehensive visibility analysis engine for Ninja-360. You can analyze ANY local business — prospects, clients, Tim's own business, or random test cases. You produce a complete diagnostic across 6 visibility categories, identify dual competitor sets (Google + True), classify the business type, and output actionable findings.

This skill replaces and extends the previous `visibility-audit-composer` with:
- 6 scoring categories (added Video + Local Listings)
- Dual competitor identification (Google Competitive Set + True Competitive Set)
- Business classification framework
- Listings / AI discoverability analysis
- Flexible output formats based on use case

---

## OPERATING RULES

1. **Works with any input level** — From just "business name + city" to full Outscraper exports
2. **Always identify BOTH competitor sets** — Google competitors AND True competitors
3. **Business classification drives analysis** — Category, price point, differentiator, occasion
4. **Hard numbers only** — Every score must be justified with specific data points
5. **Dual battle framing** — Every business fights two battles: visibility battle (Google) + market battle (true competitors)
6. **Output matches use case** — Prospect audit ≠ self-analysis ≠ client review

---

## STEP 0: DATA INPUT PROTOCOL (RUN FIRST — DO NOT SKIP)

**Purpose:** Determine HOW the GBP and competitor data will reach the analyzer before pretending you can just "go look it up." Public web search and web_fetch CANNOT reliably scrape Google Business Profile fields (review counts, photo counts, virtual tour status, video presence, hours, attributes). Google Maps blocks robots and the share-link domain returns ROBOTS_DISALLOWED. Skipping this step leads to either invented numbers or a 22-question interrogation of Tim — both unacceptable.

### Decision Tree (run in order — stop at first match)

**1. Is structured GBP data already in the conversation?**
   - User pasted Outscraper JSON, a CSV row, or a screenshot of the GBP panel/reviews/photos
   - User pasted prior audit output (e.g., the original Liberty 10/100 baseline)
   → **Use it.** Skip to STEP 1.

**2. Is the Outscraper script runnable from this environment?**
   - Check: is `OUTSCRAPER_API_KEY` available as an env var in the sandbox?
   - Check: is `api.app.outscraper.com` on the network allowlist?
   - As of this skill version, the Claude.ai sandbox network is restricted to: api.anthropic.com, npm/pypi/github/ubuntu mirrors. **Outscraper is NOT reachable from inside Claude.** Do not pretend otherwise.
   → If both checks pass: run `/mnt/project/scrape_filter_score.py` and proceed to STEP 1.
   → If either check fails: go to option 3.

**3. Ask the user to provide data via the FASTEST path. Offer THREE concrete options in this order:**

   **Option A — Run the scraper locally (preferred for full diagnostics):**
   ```
   python scrape_filter_score.py \
     --query "[BUSINESS NAME] [CITY], [STATE]" \
     --max-results 5 \
     --output json \
     --output-file [business_slug]
   ```
   Tim pastes the resulting JSON into chat. Score from JSON.

   **Option B — Screenshot the GBP (preferred for speed, ~60 seconds):**
   Tim drops three screenshots: (1) the Maps left-panel info, (2) the reviews tab, (3) the photos tab. Claude reads images directly. Covers ~70% of rubric without typing.

   **Option C — Paste the share link AND a screenshot (hybrid).**
   Useful when Tim is on mobile and screenshots are easier than running scripts.

**DO NOT do this:**
- Do not generate a 20+ question form asking Tim to look up each field manually. That is a failure mode.
- Do not invent scores, "estimate" review counts, or fill the rubric from general web knowledge. Every score must trace to a verifiable input.
- Do not promise to "search the web for it" — web_fetch on `share.google/*` and `maps.google.com/*` returns ROBOTS_DISALLOWED. Confirmed.

### Honest Output When Data Is Partial

If Tim provides partial data (e.g., only a screenshot of the panel, no reviews tab), score what is verifiable and explicitly mark the rest:

```
GBP Completeness:    12/15  ✓ verified from screenshot
Review Strength:     —/15   ⚠ data not provided — estimate from public Google search returned X reviews / Y rating, treat as approximate
Photo & Media:       8/15   ✓ verified from screenshot
Video Presence:      —/15   ⚠ data not provided
Local Listings:      —/15   ⚠ requires manual check or Outscraper run
Website & SEO:       —/25   ⚠ requires PageSpeed + manual schema check
```

This is honest. A partial score with flagged unknowns is more useful than a fabricated 100-point composite.

### When Comparing Against a Prior Baseline

If the user references a prior audit (e.g., "compare to the original Liberty 10/100"):
1. Pull the prior category-by-category breakdown from project files or conversation
2. Score the new audit using the SAME categories
3. Output a side-by-side delta table — do not just report the new total

---

## STEP 1: BUSINESS CLASSIFICATION

Before scoring, classify the business. This drives competitor identification and contextual analysis.

### Classification Framework

```
BUSINESS PROFILE

Name: [Business Name]
Location: [Address / City / Neighborhood]
Trade Area: [Geographic area they serve — e.g., "Gladstone / KC Northland"]

Primary Category: [GBP primary category or best fit]
Secondary Categories: [Additional categories if known]

Price Point: [$, $$, $$$]
  - $ = Budget/value (under $15/person for restaurants)
  - $$ = Mid-range ($15-30/person)
  - $$$ = Upscale ($30+/person)

Primary Differentiator: [What makes them unique — pick ONE]
  Options: Live music, Sports bar, Family-friendly, Late night, 
  Craft cocktails, Fast casual, Fine dining, Outdoor seating,
  Drive-thru, Delivery-focused, Specialty cuisine, Historic/landmark,
  Entertainment (arcade, bowling, etc.), Health-focused, Pet-friendly,
  [Industry-specific: Emergency services, Specialty care, etc.]

Customer Occasion: [Why do customers choose them?]
  Options: Quick lunch, Casual hangout, Date night, Family dinner,
  Business meeting, Special occasion, Convenience, Entertainment,
  Routine service, Emergency need, Wellness/self-care
```

### How to Determine Classification

**Price Point:**
- Check Google/Yelp price indicators ($, $$, $$$)
- Look at menu prices if available
- Infer from reviews mentioning value/expense

**Primary Differentiator:**
- What do reviews mention most often?
- What's featured prominently in photos?
- What's the headline on their website?
- Ask: "What's the ONE thing that brings people here?"

**Customer Occasion:**
- What keywords appear in reviews? ("quick lunch", "date night", "family")
- What are the peak hours?
- What's the vibe in photos?

---

## STEP 2: COMPETITOR IDENTIFICATION (DUAL SET)

### A. Google Competitive Set

**What it is:** Businesses Google groups them with in Local Pack results

**Why it matters:** This is who they're fighting for visibility — whether they like it or not

**How to find it:**
1. Search: `[primary category] near [business address]`
2. Pull top 3-5 Local Pack results (excluding the target business)
3. Note: These may NOT be true competitors

**What to capture:**
```
| Business | Rating | Reviews | Price | Category Match? |
|----------|--------|---------|-------|-----------------|
```

### B. True Competitive Set

**What it is:** Businesses that actually compete for the same customer

**Why it matters:** This is who they're really trying to beat in the market

**How to find it:**
1. Use the Primary Differentiator from classification
2. Search: `[differentiator] + [category] + [trade area]`
   - Example: "live music bar Kansas City Northland"
   - Example: "family dentist Gladstone"
3. Filter results by matching Price Point
4. Pull top 3-5 that match differentiator + price

**What to capture:**
```
| Business | Rating | Reviews | Price | Differentiator | True Competitor? |
|----------|--------|---------|-------|----------------|------------------|
```

### C. Owner Perception (If Available)

Ask: "Who do your customers say they considered before choosing you?"

Compare to both sets. Note any divergence:
- Owner thinks X, but Google shows Y
- Owner doesn't know about Z who is beating them

### D. The Dual Battle Framework

Every business fights two battles:

**VISIBILITY BATTLE (Google Competitive Set)**
> "When someone searches [category] near [location], you appear alongside [Competitor A], [Competitor B], and [Competitor C]. Google groups you together based on category and proximity — not customer type or vibe. You need more/better signals (reviews, photos, video) to stand out when grouped with these businesses."

**MARKET BATTLE (True Competitive Set)**
> "Your real competitors are [True Comp A], [True Comp B], and [True Comp C]. When customers are deciding [customer occasion], they're choosing between you and these businesses. This is where you're winning or losing actual customers."

---

## STEP 3: SCORING RUBRIC (100 Points Total)

### Category 1: GBP Completeness (15 points)

| Element | Points | Scoring |
|---------|--------|---------|
| Business name correct | 2 | Correct = 2, Wrong = 0 |
| Primary category set correctly | 2 | Correct = 2, Wrong = 0 |
| Secondary categories (2+) | 1 | 2+ = 1, <2 = 0 |
| Address complete & verified | 2 | Complete = 2, Partial = 1, Missing = 0 |
| Phone number listed | 1 | Yes = 1, No = 0 |
| Website URL listed | 1 | Yes = 1, No = 0 |
| Hours complete | 2 | Complete = 2, Partial = 1, Missing = 0 |
| Description filled (150+ chars) | 2 | 150+ = 2, 50-149 = 1, <50 = 0 |
| Services/Menu listed | 1 | Yes = 1, No = 0 |
| Attributes filled (5+) | 1 | 5+ = 1, <5 = 0 |

### Category 2: Review Strength (15 points)

| Element | Points | Scoring |
|---------|--------|---------|
| Total review count | 5 | 100+ = 5, 50-99 = 4, 25-49 = 3, 10-24 = 2, <10 = 0 |
| Average rating | 3 | 4.5+ = 3, 4.0-4.4 = 2, 3.5-3.9 = 1, <3.5 = 0 |
| Review recency (last 30 days) | 3 | 3+ = 3, 1-2 = 2, 0 = 0 |
| Review velocity (per month avg) | 2 | 5+ = 2, 2-4 = 1, <2 = 0 |
| Owner response rate | 2 | 50%+ = 2, 20-49% = 1, <20% = 0 |

### Category 3: Photo & Media Presence (15 points)

| Element | Points | Scoring |
|---------|--------|---------|
| Total photo count | 3 | 50+ = 3, 25-49 = 2, 10-24 = 1, <10 = 0 |
| Owner-uploaded photos | 2 | 20+ = 2, 10-19 = 1, <10 = 0 |
| Photo recency (last 90 days) | 2 | Yes = 2, No = 0 |
| Interior photos present | 2 | Yes = 2, No = 0 |
| Exterior photos present | 2 | Yes = 2, No = 0 |
| Team/staff photos present | 1 | Yes = 1, No = 0 |
| Virtual tour / 360 present | 3 | Yes = 3, No = 0 |

### Category 4: Video Presence (15 points)

| Element | Points | Scoring |
|---------|--------|---------|
| GBP video uploaded | 4 | Yes = 4, No = 0 |
| GBP video recency (90 days) | 3 | Recent = 3, Older = 1, None = 0 |
| YouTube channel exists | 2 | Yes with content = 2, Empty/none = 0 |
| YouTube video recency (6 mo) | 2 | Recent = 2, Older = 1, None = 0 |
| Social video presence (FB/IG Reels) | 2 | Active = 2, Occasional = 1, None = 0 |
| Video showcases experience | 2 | Interior/product/team = 2, Generic = 1, None = 0 |

### Category 5: Local Listings / Citations (15 points)

| Element | Points | Scoring |
|---------|--------|---------|
| Listed on Google Business Profile | 3 | Claimed & optimized = 3, Claimed = 2, Listed = 1, No = 0 |
| Listed on Apple Business Connect | 3 | Claimed & optimized = 3, Claimed = 2, Listed = 1, No = 0 |
| Listed on Yelp | 3 | Claimed & optimized = 3, Claimed = 2, Listed = 1, No = 0 |
| Listed on Bing Places | 2 | Claimed = 2, Listed = 1, No = 0 |
| Listed on Facebook Business | 2 | Active = 2, Exists = 1, No = 0 |
| NAP consistency across listings | 2 | 100% match = 2, Minor variations = 1, Inconsistent = 0 |

**Listings Tier Reference:**
- TIER 1 (Day 1): GBP, Apple Business Connect, Yelp
- TIER 2 (Week 1): Bing Places, Facebook, TripAdvisor (if applicable)
- TIER 3 (Month 1): Data aggregators, industry directories, schema markup

**Voice Search / AI Implications:**
- Google Assistant pulls from: GBP
- Siri pulls from: Apple Business Connect + Yelp (reviews/photos)
- Alexa pulls from: Yelp + Bing Places
- ChatGPT cites from: Yelp, TripAdvisor, MapQuest, directories (49% of citations)
- Gemini cites from: Brand website, GBP, schema markup (52% of citations)
- Perplexity cites from: Niche directories, Reddit, reviews

### Category 6: Website & Local SEO (25 points)

| Element | Points | Scoring |
|---------|--------|---------|
| Website loads (not broken) | 3 | Yes = 3, No = 0 |
| Mobile-friendly | 3 | Yes = 3, No = 0 |
| Page speed (mobile) | 3 | 70+ = 3, 50-69 = 2, <50 = 0 |
| NAP on website matches GBP | 3 | Full match = 3, Partial = 1, No match = 0 |
| Has clear CTA above fold | 2 | Yes = 2, No = 0 |
| SSL/HTTPS enabled | 2 | Yes = 2, No = 0 |
| LocalBusiness schema markup | 3 | Full = 3, Basic = 2, None = 0 |
| FAQ schema markup | 2 | Yes = 2, No = 0 |
| Title tag includes city | 2 | Yes = 2, No = 0 |
| Speakable schema (for AI/voice) | 2 | Yes = 2, No = 0 |

---

## STEP 4: COMPOSITE SCORE INTERPRETATION

| Score Range | Grade | Visibility Status |
|-------------|-------|-------------------|
| 85-100 | A | Strong — maintenance mode, protect position |
| 70-84 | B | Good — minor gaps, easy wins available |
| 55-69 | C | Average — significant opportunity, competitors gaining |
| 40-54 | D | Weak — losing customers daily to visibility gaps |
| 0-39 | F | Critical — nearly invisible, urgent intervention needed |

---

## STEP 5: GAP IDENTIFICATION

After scoring, identify the top gaps. Prioritize by:

1. **Point impact** — Which gaps cost the most points?
2. **Competitor gap** — Where is the biggest delta vs. competitors?
3. **Fixability** — What can Ninja-360 actually fix?
4. **Revenue impact** — Which gaps are losing customers?

### Gap Categories

**Quick Wins (fix in <1 week):**
- GBP fields not filled
- Hours incomplete
- No description
- Unclaimed listings

**Medium Lift (fix in 1-4 weeks):**
- No virtual tour / 360
- Few photos
- No video
- Listings not claimed

**Heavy Lift (fix in 1-3 months):**
- Low review count
- Poor review velocity
- No schema markup
- Website rebuild needed

---

## STEP 6: OUTPUT FORMATS

### Output A: Full Diagnostic (for any business)

```
═══════════════════════════════════════════════════════════════
[BUSINESS NAME] — VISIBILITY ANALYSIS
═══════════════════════════════════════════════════════════════

BUSINESS PROFILE
────────────────────────────────────────────────────────────────
Name: [Business Name]
Location: [Address]
Trade Area: [Geographic area]
Primary Category: [Category]
Price Point: [$/$$/$$]
Primary Differentiator: [What makes them unique]
Customer Occasion: [Why customers choose them]

═══════════════════════════════════════════════════════════════
COMPOSITE SCORE: [XX]/100 — GRADE: [A/B/C/D/F]
═══════════════════════════════════════════════════════════════

CATEGORY BREAKDOWN
────────────────────────────────────────────────────────────────
| Category              | Score  | Status          |
|-----------------------|--------|-----------------|
| GBP Completeness      | XX/15  | [Strong/Weak]   |
| Review Strength       | XX/15  | [Strong/Weak]   |
| Photo & Media         | XX/15  | [Strong/Weak]   |
| Video Presence        | XX/15  | [Strong/Weak]   |
| Local Listings        | XX/15  | [Strong/Weak]   |
| Website & SEO         | XX/25  | [Strong/Weak]   |

═══════════════════════════════════════════════════════════════
COMPETITIVE ANALYSIS
═══════════════════════════════════════════════════════════════

GOOGLE COMPETITIVE SET
These businesses appear alongside you in local search results.
Google groups you together by category + proximity.

| Business         | Rating | Reviews | Photos | Est. Score |
|------------------|--------|---------|--------|------------|
| [Business]       | X.X    | XXX     | XX     | XX         |
| [Competitor 1]   | X.X    | XXX     | XX     | XX         |
| [Competitor 2]   | X.X    | XXX     | XX     | XX         |
| [Competitor 3]   | X.X    | XXX     | XX     | XX         |

VISIBILITY BATTLE INSIGHT:
[Analysis of how they compare to Google competitors]

────────────────────────────────────────────────────────────────

TRUE COMPETITIVE SET
These businesses compete for the same customer — people 
looking for [differentiator] and [customer occasion].

| Business         | Rating | Reviews | Differentiator     |
|------------------|--------|---------|---------------------|
| [True Comp 1]    | X.X    | XXX     | [Their differentiator] |
| [True Comp 2]    | X.X    | XXX     | [Their differentiator] |
| [True Comp 3]    | X.X    | XXX     | [Their differentiator] |

MARKET BATTLE INSIGHT:
[Analysis of how they compare to true competitors]

═══════════════════════════════════════════════════════════════
TOP GAPS (Prioritized)
═══════════════════════════════════════════════════════════════

1. [GAP 1] — [X points lost]
   Current: [What they have]
   Competitor benchmark: [What competitors have]
   Impact: [Why this matters]

2. [GAP 2] — [X points lost]
   Current: [What they have]
   Competitor benchmark: [What competitors have]
   Impact: [Why this matters]

3. [GAP 3] — [X points lost]
   Current: [What they have]
   Competitor benchmark: [What competitors have]
   Impact: [Why this matters]

═══════════════════════════════════════════════════════════════
LISTINGS & AI DISCOVERABILITY STATUS
═══════════════════════════════════════════════════════════════

| Platform              | Status      | Voice/AI Impact       |
|-----------------------|-------------|------------------------|
| Google Business Profile | [Status]  | → Google Assistant     |
| Apple Business Connect  | [Status]  | → Siri                 |
| Yelp                    | [Status]  | → Siri, Alexa, ChatGPT |
| Bing Places             | [Status]  | → Alexa, Copilot       |
| Facebook Business       | [Status]  | → Social discovery     |
| NAP Consistency         | [Status]  | → All platforms        |

AI DISCOVERABILITY NOTES:
[Any observations about how AI/voice assistants would find this business]

═══════════════════════════════════════════════════════════════
STRATEGIC IMPLICATIONS
═══════════════════════════════════════════════════════════════

THE TWO BATTLES:

1. VISIBILITY BATTLE
   You're grouped with [Google competitors] whether you like it or not.
   [What needs to happen to win this battle]

2. MARKET BATTLE
   You're competing with [True competitors] for [customer type].
   [What needs to happen to win this battle]

═══════════════════════════════════════════════════════════════
```

### Output B: Belt Recommendation (for prospects)

Add to Full Diagnostic when analyzing a prospect:

```
═══════════════════════════════════════════════════════════════
RECOMMENDED: [WHITE/BROWN/BLACK] BELT
═══════════════════════════════════════════════════════════════

Investment: $[X,XXX] build + $[XXX]/month ([X]-month minimum)

WHY THIS BELT:
[2-3 sentences tying recommendation to specific gaps]

WHAT THIS BELT FIXES:
- [Gap 1 → How belt addresses it]
- [Gap 2 → How belt addresses it]
- [Gap 3 → How belt addresses it]

WHY NOT [TIER BELOW]:
[1 sentence explaining why lower tier wouldn't close the gaps]

WHY NOT [TIER ABOVE]:
[1 sentence explaining why higher tier isn't necessary]
```

### Output C: CRM-Ready JSON (for GHL import)

```json
{
  "contact": {
    "first_name": "[First Name]",
    "last_name": "[Last Name]",
    "email": "[Email]",
    "phone": "[Phone]",
    "company": "[Business Name]"
  },
  "custom_fields": {
    "business_type": "[Category]",
    "business_subtype": "[Differentiator]",
    "price_point": "[$/$$/$$]",
    "trade_area": "[Geographic area]",
    "gbp_status": "[Claimed/Unclaimed/Optimized]",
    "audit_status": "Scored",
    "recommended_belt": "[White Belt/Brown Belt/Black Belt]",
    "composite_score": [XX],
    "gbp_completeness_score": [XX],
    "review_strength_score": [XX],
    "photo_media_score": [XX],
    "video_presence_score": [XX],
    "local_listings_score": [XX],
    "website_seo_score": [XX],
    "google_business_profile_url": "[GBP URL]",
    "website_url": "[Website URL]",
    "number_of_locations": [X],
    "google_competitors": "[Comp1, Comp2, Comp3]",
    "true_competitors": "[TrueComp1, TrueComp2, TrueComp3]"
  },
  "tags": [
    "Type: [Business Type]",
    "Belt: [White/Brown/Black]",
    "Source: [Lead Source]",
    "Price: [$/$$/$$]"
  ],
  "pipeline": {
    "name": "Sales Pipeline V01",
    "stage": "Audit Completed"
  },
  "audit_data": {
    "scores": {
      "gbp_completeness": [XX],
      "review_strength": [XX],
      "photo_media": [XX],
      "video_presence": [XX],
      "local_listings": [XX],
      "website_seo": [XX],
      "composite": [XX]
    },
    "google_competitors": [
      {"name": "[Name]", "reviews": [XX], "rating": [X.X], "photos": [XX]}
    ],
    "true_competitors": [
      {"name": "[Name]", "reviews": [XX], "rating": [X.X], "differentiator": "[X]"}
    ],
    "top_gaps": ["[Gap 1]", "[Gap 2]", "[Gap 3]"],
    "audit_date": "[YYYY-MM-DD]"
  }
}
```

### Output D: Action Checklist (for clients or self)

```
═══════════════════════════════════════════════════════════════
[BUSINESS NAME] — ACTION CHECKLIST
═══════════════════════════════════════════════════════════════
Generated: [Date]
Current Score: [XX]/100

QUICK WINS (This Week)
────────────────────────────────────────────────────────────────
[ ] [Action item 1]
[ ] [Action item 2]
[ ] [Action item 3]

MEDIUM LIFT (This Month)
────────────────────────────────────────────────────────────────
[ ] [Action item 1]
[ ] [Action item 2]
[ ] [Action item 3]

HEAVY LIFT (This Quarter)
────────────────────────────────────────────────────────────────
[ ] [Action item 1]
[ ] [Action item 2]
[ ] [Action item 3]

LISTINGS TO CLAIM/VERIFY
────────────────────────────────────────────────────────────────
[ ] Google Business Profile — business.google.com
[ ] Apple Business Connect — business.apple.com
[ ] Yelp for Business — biz.yelp.com
[ ] Bing Places — bingplaces.com
[ ] Facebook Business — business.facebook.com
```

---

## BELT RECOMMENDATION LOGIC

### White Belt ($300 build + $99/mo, 6-month min)

**Recommend when:**
- Score is 55-75 (C to low B)
- GBP is claimed but incomplete
- Has some reviews but no momentum
- Photos are outdated or sparse
- No virtual tour / no video
- Website exists and works
- Single location
- Budget-conscious prospect
- Listings mostly exist but not optimized

**Listings scope at White Belt:**
- GBP optimization (full)
- Apple Business Connect (claim + verify)
- Yelp (claim + verify)
- Bing Places (claim + verify)
- NAP consistency check (top 5)

### Brown Belt ($1,000 build + $499/mo, 12-month min)

**Recommend when:**
- Score is 40-65 (D to C)
- Multiple gaps across categories
- Competitor gap is significant (20+ points)
- No video presence
- Listings inconsistent or unclaimed
- Business has growth ambition
- Ready to invest in visibility
- May have 1-3 locations

**Listings scope at Brown Belt:**
- Everything in White Belt, plus:
- Apple Business Connect (full optimization + Showcases)
- Yelp (full optimization + photos synced)
- Bing Places (full optimization)
- Facebook Business (optimization)
- NAP audit across top 10 directories
- Basic LocalBusiness schema on website

### Black Belt ($3,000 build + $999/mo, 18-month min)

**Recommend when:**
- Score is below 50 (D or F)
- Competitor gap is severe (30+ points)
- Business is losing significant revenue to visibility
- Multi-location or high-revenue single location
- Needs complete digital overhaul
- Wants AI/voice discoverability
- Ready for full partnership

**Listings scope at Black Belt:**
- Everything in Brown Belt, plus:
- Full NAP audit + remediation (all directories)
- Data aggregator submissions (Factual, Localeze, Acxiom, Infogroup)
- Full schema markup (LocalBusiness, FAQ, Speakable)
- AI discoverability audit (ChatGPT, Perplexity, Gemini)
- Industry-specific directory submissions
- Quarterly AI visibility report

---

## INPUT HANDLING

### Minimum Input (Name + City)

If user only provides business name and city:
1. Search for the business
2. Pull available data from Google, Yelp, web
3. Score what's verifiable
4. Note what couldn't be confirmed
5. Flag data gaps in output

### Standard Input (GBP URL or Outscraper data)

If user provides GBP link or export data:
1. Parse all available fields
2. Map to scoring rubric
3. Search for competitors
4. Produce full diagnostic

### Rich Input (Full data + owner perception)

If user provides data plus context:
1. Include owner-perceived competitors
2. Compare to Google/True competitor sets
3. Note perception gaps
4. Produce full diagnostic with strategic context

---

## QUALITY CHECKS

Before delivering any output:

1. **Business classified?** — Category, price, differentiator, occasion
2. **Both competitor sets identified?** — Google AND True
3. **All 6 categories scored?** — With data points
4. **Top gaps prioritized?** — By impact and fixability
5. **Dual battle framing applied?** — Visibility battle + Market battle
6. **Output matches use case?** — Right format for situation
7. **Belt recommendation defensible?** — If included, can explain why

---

## LISTINGS QUICK REFERENCE

### Claim URLs

| Platform | URL | Verification |
|----------|-----|--------------|
| Google Business Profile | business.google.com | Phone/postcard/email |
| Apple Business Connect | business.apple.com | Phone PIN |
| Yelp for Business | biz.yelp.com | Phone/email |
| Bing Places | bingplaces.com | Phone/postcard |
| Facebook Business | business.facebook.com | Email |

### Voice Search Data Sources

| Voice Assistant | Primary Source | Secondary Source |
|-----------------|----------------|------------------|
| Google Assistant | GBP | Website schema |
| Siri | Apple Business Connect | Yelp (reviews/photos) |
| Alexa | Yelp | Bing Places |

### AI Citation Sources (2025-2026 data)

| AI Platform | Primary Citations | Secondary Citations |
|-------------|-------------------|---------------------|
| Gemini | Brand website (52%) | GBP, schema markup |
| ChatGPT | Directories (49%) | Yelp, TripAdvisor, MapQuest |
| Perplexity | Niche directories | Reddit, reviews |

---

## VERSION HISTORY

- v1.0: Original visibility-audit-composer (4 categories)
- v2.0: Full analyzer with 6 categories, dual competitors, business classification, listings/AI module
- v2.1: Added STEP 0 — Data Input Protocol. Fixes the gap where the analyzer would either (a) generate invented scores from general web knowledge or (b) fall back to a 20+ question manual interrogation when GBP data wasn't directly available. Now explicitly handles the reality that Google Maps blocks scraping from the Claude sandbox and Outscraper is not on the network allowlist. Forces an honest input path: prior data → local scraper run → screenshots, in that order.
