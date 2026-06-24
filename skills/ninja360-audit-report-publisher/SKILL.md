---
name: "ninja360-audit-report-publisher"
description: "Generate branded, client-ready HTML audit report pages from visibility analysis output. Use this skill AFTER running /ninja360-visibility-analyzer on a business. Takes the scored diagnostic (scores, gaps, competitors, belt recommendation) and produces a single self-contained HTML file ready for upload to ninja360.net/audits/{slug}/. Triggers: 'build the audit report', 'generate the report page', 'publish the audit', 'create the audit HTML', 'make the report for [business]', 'turn this audit into a page'. Also use when the user says 'build it' after completing a visibility analysis."
version: "1.0"
author: "Tim / Ninja-360"
compatibility: ["claude.ai"]
triggers:
  - "Build the audit report"
  - "Generate the report page"
  - "Publish the audit"
  - "Create the audit HTML"
  - "Make the report for [business]"
  - "Turn this audit into a page"
  - "Build it (after visibility analysis)"
not_triggers:
  - "Run a visibility audit"
  - "Analyze this business"
  - "What is a visibility audit"
---

# Ninja-360 Audit Report Publisher

## Purpose

You are the report generation engine for Ninja-360. You take the output
of the `/ninja360-visibility-analyzer` skill and produce a single,
self-contained HTML file that is:

- Branded with Ninja-360 locked colors and identity
- Structured using StoryBrand SB7 emotional arc
- Client-ready for sharing via link or screen-share on a strategy call
- Uploadable to `ninja360.net/audits/{business-slug}/`

This skill does ONE thing well: turn audit data into a polished,
persuasive, professional HTML report.

---

## OPERATING RULES

1. **Input comes from the current conversation.** The visibility analysis
   MUST already exist in this conversation. If it doesn't, tell the user
   to run `/ninja360-visibility-analyzer` first. Do NOT generate fake data.

2. **Single self-contained HTML file.** All CSS is inline or in a `<style>`
   block. No external stylesheets, no external JS dependencies, no images
   that require hosting. Google Fonts via CDN link is the ONE exception.

3. **Locked brand assets.** Use these exactly:
   - Primary Orange: `#F47920`
   - Deep Orange: `#E05F00`
   - Dark Gray: `#404040`
   - Charcoal: `#3D3D3D`
   - White: `#FFFFFF`
   - Skin Accent: `#F5C5A3`
   - NO red. NO gold. Orange is dominant.

4. **StoryBrand emotional arc drives page structure.** The prospect is
   the hero. Ninja-360 is the guide. The report shows the problem,
   proves it with data, presents the plan, and ends with a clear CTA.

5. **No full pricing on the report.** The belt recommendation names the
   tier and describes what it fixes. Pricing is revealed on the call.
   This is teaser discipline — the report creates urgency, the call closes.

6. **File naming convention:** `audit-{business-slug}.html`
   Example: `audit-blue-sparrow-lawn-landscape.html`

7. **URL convention (for reference on the page):**
   `ninja360.net/audits/{business-slug}/`

---

## STEP 1: EXTRACT DATA FROM CONVERSATION

Scan the current conversation for the visibility analysis output.
Extract these data points:

```
REQUIRED DATA POINTS:
- Business name
- Business location (address, city)
- Trade area
- Primary category
- Price point
- Primary differentiator
- Customer occasion
- Composite score (X/100)
- Grade (A/B/C/D/F)
- 6 category scores:
  - GBP Completeness (X/15)
  - Review Strength (X/15)
  - Photo & Media (X/15)
  - Video Presence (X/15)
  - Local Listings (X/15)
  - Website & SEO (X/25)
- Top 3 gaps (with points lost, current state, competitor benchmark)
- Google Competitive Set (3-5 businesses with ratings/reviews)
- True Competitive Set (3-5 businesses with ratings/reviews/differentiator)
- Visibility Battle insight
- Market Battle insight
- Belt recommendation (White/Brown/Black)
- Belt justification
- Listings & AI discoverability status
- Audit date
```

If any data points are missing, note them as "Data not available" in
the report rather than fabricating values.

---

## STEP 2: GENERATE THE SLUG

```
SLUG RULES:
- Lowercase the business name
- Replace spaces with hyphens
- Remove special characters (apostrophes, periods, commas, &, LLC, Inc)
- Remove "the" from the beginning if present
- Max 60 characters
- No trailing hyphens

EXAMPLES:
"Blue Sparrow Lawn & Landscape, LLC" → "blue-sparrow-lawn-landscape"
"Joe's Pizza & Pasta" → "joes-pizza-pasta"
"The Hideout Bar and Grill" → "hideout-bar-and-grill"
"Dr. Smith's Family Dental" → "dr-smiths-family-dental"
```

---

## STEP 3: BUILD THE HTML

The HTML follows a strict 5-section structure. Each section maps to
the StoryBrand SB7 framework:

### SECTION 1: THE HEADLINE (SB7 → Problem)
**Purpose:** Gut punch. Show the gap immediately.

Content:
- Business name + "Visibility Report"
- Composite score displayed as a large visual gauge/number
- Grade letter with color coding (A=green, B=blue, C=yellow, D=orange, F=red)
- One-line verdict sentence
- Date of audit
- "Prepared by Ninja-360 Digital Media"

The score visualization should be bold and impossible to miss. This is
what makes the prospect lean in.

### SECTION 2: THE SCORECARD (SB7 → Problem evidence)
**Purpose:** Show exactly where they're strong and where they're bleeding.

Content:
- 6 category scores displayed as visual bars or meters
- Each bar color-coded: green (80%+), yellow (50-79%), red (<50%)
- Category name + score + brief status word (Strong/Moderate/Weak/Critical)
- Visual weight should emphasize the RED categories — that's where the
  money conversation happens

### SECTION 3: THE COMPETITIVE LANDSCAPE (SB7 → Failure)
**Purpose:** Show what happens if they do nothing — competitors win.

Content:
- "Your Visibility Battle" header
- Side-by-side comparison: business vs top Google competitor
- Key metrics compared: reviews, rating, photos (use what's available)
- "Your Market Battle" header
- True competitor comparison table
- Insight paragraph: who's winning and why

This section should feel uncomfortable. Not mean — but clear. The
prospect should think "I didn't realize I was this far behind."

### SECTION 4: THE TOP GAPS + PLAN (SB7 → Plan)
**Purpose:** Show the path forward. Make it feel achievable.

Content:
- "Your Top Visibility Gaps" header
- Top 3 gaps, each with:
  - Gap name
  - Points lost
  - What you have now
  - What competitors have
  - Why it matters (1 sentence)
- Then: "The Plan" — 3 simple steps:
  1. We audit your visibility (done — they're reading it)
  2. We show you what's broken (this report)
  3. We fix it and keep you ahead (the service)

### SECTION 5: THE CTA (SB7 → Call to Action + Success)
**Purpose:** One clear next step. No confusion.

Content:
- Recommended belt tier NAME only (e.g., "Brown Belt Visibility Program")
- 2-3 sentences on what this tier fixes (tied to THEIR specific gaps)
- Do NOT include pricing
- Big CTA button: "Book Your Strategy Call"
- Button links to: `https://links.ninja360.net/widget/booking/free-visibility-audit`
  (or placeholder if calendar URL not confirmed)
- Below CTA: "Or call 844-360-NINJA (844-360-6465)"
- Ninja-360 logo/wordmark area
- Small footer: "© 2026 Ninja-360 Digital Media LLC | Kansas City, MO"

---

## STEP 4: DESIGN SPECIFICATIONS

### Typography
- Use Google Fonts via CDN
- Display/headings: A bold, confident sans-serif (e.g., Oswald, Barlow Condensed,
  or Bebas Neue — pick ONE that feels strong and professional, not playful)
- Body text: A clean readable sans-serif (e.g., Source Sans 3, DM Sans, Nunito Sans)
- Score numbers: The display font at large weight

### Color Application
- Page background: `#FFFFFF` (white)
- Section backgrounds alternate: white and very light warm gray (`#F9F7F5`)
- Headers and strong text: `#3D3D3D` (charcoal)
- Score bars and accent elements: `#F47920` (primary orange)
- CTA button: `#E05F00` (deep orange) with white text
- CTA button hover: `#F47920`
- Critical/red scores: `#D94F4F`
- Moderate/yellow scores: `#E8A630`
- Strong/green scores: `#4CAF50`
- Subtle borders and dividers: `#E0DCD8`

### Layout
- Max width: 800px, centered
- Generous padding (40-60px sections)
- Score bars: horizontal, filled proportionally
- Competitor comparison: clean table or card layout
- Mobile-responsive (single column on small screens)
- Print-friendly (no dark backgrounds that waste ink)

### Visual Details
- Subtle top border accent line in primary orange (4px)
- Section dividers: thin line or generous whitespace, not heavy rules
- Score gauge for composite: large circular or semicircular gauge,
  or a prominent number with ring/arc — make it the visual centerpiece
- Gap items: numbered, with a left accent border in orange
- CTA section: slightly darker background (`#3D3D3D`) with white text
  and orange button — this section should feel like a conclusion

### What NOT to do
- No stock photos or placeholder images
- No animations or JavaScript interactions (keep it static and fast)
- No hamburger menus or navigation (it's a single-page report)
- No purple, no blue gradients, no generic SaaS aesthetic
- No "powered by" badges for any tools
- No Ninja-360 logo image (use text wordmark: "NINJA-360" in the display font)

---

## STEP 5: OUTPUT

1. Generate the complete HTML file
2. Save to `/mnt/user-data/outputs/audit-{slug}.html`
3. Present the file to the user using `present_files`
4. Tell the user:
   - The filename and where it's saved
   - The target URL: `ninja360.net/audits/{slug}/`
   - That they need to upload it to GHL as a standalone page
   - Remind them this is an UNLISTED page — not for public indexing

---

## QUALITY CHECKS

Before delivering:

1. **All 5 sections present?** Headline → Scorecard → Competitive → Gaps/Plan → CTA
2. **Brand colors correct?** No red, no gold, orange dominant
3. **No pricing shown?** Belt name only, no dollar amounts
4. **CTA links work?** Calendar booking URL + phone number
5. **Data matches the analysis?** Scores, gaps, competitors all accurate
6. **Mobile responsive?** Test mentally: does it stack cleanly at 375px?
7. **Self-contained?** Only external dependency is Google Fonts CDN
8. **File named correctly?** `audit-{slug}.html`
9. **StoryBrand arc intact?** Problem → Evidence → Failure → Plan → CTA

---

## EXAMPLE OUTPUT REFERENCE

For a business scoring 34/100 (Grade F):

```
Section 1: "Blue Sparrow Lawn & Landscape — Visibility Report"
           Large "34" with red arc gauge
           "GRADE: F — Critical visibility gaps are costing you customers."

Section 2: Six bars — Video at 0/15 (red), Reviews at 2/15 (red),
           Photo at 4/15 (red), Listings at 7/15 (yellow),
           GBP at 9/15 (yellow), Website at 12/25 (yellow)

Section 3: Blue Sparrow vs Derek's Lawn Care side-by-side
           Reviews: ~5 vs 30+ | Photos: <25 vs 50+
           "Your competitors aren't better than you. They're just
            more visible."

Section 4: Gap 1: Reviews (13 pts), Gap 2: Video (15 pts),
           Gap 3: Listings (8 pts)
           The Plan: Audit ✓ → Broken → Fix + maintain

Section 5: "Recommended: Brown Belt Visibility Program"
           "Closes your review, video, and listings gaps with
            professional media, full optimization, and ongoing
            monthly visibility work."
           [Book Your Strategy Call] button
           844-360-NINJA
```

---

## VERSION HISTORY

- v1.0: Initial skill — takes analyzer output, generates branded HTML report
