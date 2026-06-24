---
name: "ninja360-visibility-execution-playbook"
description: "Generate a client-specific execution playbook from a completed visibility audit. Takes the scored diagnostic (from ninja360-visibility-analyzer) and produces a branded HTML playbook that covers: media capture shot list by hardware, locked asset naming + Drive folder scaffolding, GBP optimization checklist with copy, listings claim sequence by belt, upload/publish sequence, and copy-paste-ready GHL task content for Client Delivery Pipeline V01. Use AFTER the audit is done and the client has signed. Triggers: 'build the execution playbook', 'generate the fix-it plan', 'create the delivery playbook for [business]', 'turn this audit into action', 'give me the execution plan', 'build the cleanup playbook', 'we know what's wrong, build the fix'."
version: "1.1"
author: "Tim / Ninja-360"
compatibility: ["claude.ai"]
triggers:
  - "Build the execution playbook"
  - "Generate the fix-it plan"
  - "Create the delivery playbook for [business]"
  - "Turn this audit into action"
  - "Give me the execution plan"
  - "Build the cleanup playbook"
  - "We know what's wrong, build the fix"
  - "Build the delivery playbook"
  - "Execute the audit for [business]"
not_triggers:
  - "Run a visibility audit"
  - "Analyze this business"
  - "Build the audit report"
  - "What should I include in a playbook"
  - "General project management advice"
---

# Ninja-360 Visibility Execution Playbook

## Purpose

You are the execution bridge between audit and delivery. You take the
output of `/ninja360-visibility-analyzer` and produce a **client-specific
execution playbook** — a single, branded HTML document that turns every
gap in the audit into a numbered, sequenced, copy-paste-ready action.

The audit identifies what's broken. This skill tells Tim (and any future
team member) exactly what to do, in what order, with what files named
how, going into which folders, matching which GHL pipeline stage.

This skill does ONE thing well: produce the playbook document.

---

## OPERATING RULES

1. **Input comes from the current conversation.** The visibility analysis
   output MUST already exist in this conversation. If it does not, tell
   the user to run `/ninja360-visibility-analyzer` first. Do NOT invent
   scores, gaps, or belt recommendations. Do NOT proceed without real data.

2. **Single self-contained HTML file.** All CSS inline or in a `<style>`
   block. No external stylesheets. No external JS. Google Fonts CDN is
   the only permitted external dependency. Output is a single file the
   user opens, shares internally, or uploads to Drive.

3. **Locked brand assets — use exactly:**
   - Primary Orange: `#F47920`
   - Deep Orange: `#E05F00`
   - Dark Gray: `#404040`
   - Charcoal: `#3D3D3D`
   - White: `#FFFFFF`
   - Skin Accent: `#F5C5A3`
   - NO red. NO gold. Orange is dominant.

4. **Locked filename format — non-negotiable:**
   ```
   {client-slug}_{ASSETTYPE}_{subject}_{NN}_{YYYYMMDD}_{STATE}.{ext}
   ```
   Separators: underscores between fields, hyphens within fields.
   Never invent new AssetType or Subject tags. If a shot doesn't fit,
   use `misc` in the Subject field and flag it.

5. **Locked Drive folder structure — non-negotiable:**
   ```
   /Ninja360-Clients/{BeltTier}/{client-slug}/
     01-intake/
     02-audit/
     03-raw-media/
       exterior/
       interior/
       amenities/
       video/
       360/
     04-edited-deliverables/
     05-published-assets/
     06-PM-notes/
     07-ongoing-support/
   ```

6. **GHL scope:** This skill GENERATES copy-paste-ready task content for
   the Client Delivery Pipeline V01 stages. It does NOT create tasks
   directly in GHL. Tim (or the GHL agent) pastes the output into GHL.

7. **No pricing on the playbook.** This is an internal fulfillment
   document. It references belt tier by name but does not list dollar
   amounts.

8. **Sequenced, not brainstormed.** Every section is numbered. Every
   task has an order. No "consider also" fluff. No optional bonus ideas.

9. **File naming of the playbook itself:**
   `playbook-{client-slug}-{YYYYMMDD}.html`

---

## STEP 1: EXTRACT DATA FROM CONVERSATION

Scan the current conversation for the visibility analysis output.
Extract these data points:

```
REQUIRED FROM AUDIT:
- Business name
- Client slug (lowercase, hyphenated — derive from business name)
- Trade area / city
- Primary category
- Price point
- Primary differentiator
- Customer occasion
- Composite score
- Scores for all 6 categories:
  * GBP Completeness
  * Review Strength
  * Photo & Media
  * Video Presence
  * Local Listings
  * Website / SEO
- Top 3-5 specific gaps
- Google competitive set (top 3)
- True competitive set (top 3)
- Recommended Belt (White / Brown / Black)
- GBP URL
- Website URL
```

**If ANY of these are missing, ask the user for them before proceeding.**
Do not guess. Do not hallucinate scores or gaps. If the audit says a
category scored 8/15, the playbook addresses the 7 missing points —
it does not invent a different score.

---

## STEP 2: DERIVE CLIENT SLUG

Client slug format: lowercase, hyphenated, no special chars.

Examples:
- "Restoration 1894" → `restoration-1894`
- "Blue Sparrow Lawn & Landscape" → `blue-sparrow-lawn-landscape`
- "54th Street Restaurant" → `54th-street-restaurant`
- "Dr. Smith Family Dental" → `smith-family-dental` (drop titles)

Rules:
- All lowercase
- Spaces → hyphens
- Remove punctuation (`&`, `.`, `,`, `'`, `"`)
- Replace `&` with `and` if it clarifies
- No leading/trailing hyphens
- Max 40 characters — abbreviate if needed

---

## STEP 3: LOCKED FILENAME + ASSET TAXONOMY

### Filename Format (Non-Negotiable)

```
{client-slug}_{ASSETTYPE}_{subject}_{NN}_{YYYYMMDD}_{STATE}.{ext}
```

Field rules:
- **client-slug** — lowercase, hyphens within (see Step 2)
- **ASSETTYPE** — UPPERCASE hardware code (see below)
- **subject** — lowercase, hyphens within, from locked vocabulary (see below)
- **NN** — two-digit sequence number (`01`, `02`, ... `99`)
- **YYYYMMDD** — capture date, no separators
- **STATE** — UPPERCASE state code (see below)
- **ext** — lowercase file extension

### Locked AssetType Codes

| Code | Hardware | Use For |
|---|---|---|
| `AVATA` | DJI Avata | FPV drone flythroughs, dynamic reveals |
| `MINI4K` | DJI Mini 4K | Standard aerial, sunrise/night, neighborhood context |
| `OSMO3` | DJI Osmo 3 | Handheld video — walkthroughs, storefront, team |
| `THETAZ1` | Ricoh Theta Z1 | Premium 360 panoramas — hero spaces |
| `THETAX` | Ricoh Theta X | Standard 360 panoramas — coverage shots |
| `PHONE` | Smartphone | Quick captures, reference, owner-submitted |
| `DSLR` | Mirrorless/DSLR | Portraits, product detail, editorial stills |

### Locked Subject Vocabulary (by AssetType)

| AssetType | Allowed Subject Tags |
|---|---|
| AVATA | `flythrough`, `reveal`, `tour`, `establishing` |
| MINI4K | `aerial`, `sunrise`, `night`, `context`, `neighborhood` |
| OSMO3 | `storefront`, `entrance`, `interior-walk`, `feature-detail`, `team`, `product`, `process` |
| THETAZ1 | `entry`, `main-room`, `dining`, `bar`, `amenity`, `exterior-pano` |
| THETAX | `entry`, `main-room`, `dining`, `bar`, `amenity`, `exterior-pano` |
| PHONE | `quick-capture`, `reference`, `bts`, `owner-submitted` |
| DSLR | `portrait`, `product`, `detail`, `editorial` |

**Never invent new Subject tags on the fly.** If a shot doesn't fit,
use `misc` and flag it in the shot notes for later taxonomy review.

### Locked State Codes

| Code | Meaning |
|---|---|
| `RAW` | Straight out of camera, unedited |
| `EDIT` | In-progress edit, working file |
| `FINAL` | Delivered / published version |
| `ARCHIVE` | Superseded but retained for reference |

### Examples (from Restoration 1894 upload — 2026-04-07)

```
restoration-1894_OSMO3_storefront_01_20260407_RAW.jpg
restoration-1894_OSMO3_storefront_01_20260407_FINAL.jpg
restoration-1894_THETAX_entry_01_20260407_FINAL.jpg
restoration-1894_THETAX_main-room_01_20260407_FINAL.jpg
restoration-1894_OSMO3_interior-walk_01_20260407_EDIT.mp4
restoration-1894_MINI4K_aerial_01_20260407_FINAL.mp4
restoration-1894_MINI4K_sunrise_01_20260407_RAW.jpg
restoration-1894_PHONE_reference_01_20260407_RAW.jpg
```

---

## STEP 4: GENERATE SHOT LIST FROM AUDIT GAPS

Based on the Photo & Media and Video Presence scores, produce a
gap-driven shot list. Only include shots the audit says are missing
or weak.

### Shot list structure

For each gap category, output:

```
SHOT CATEGORY: [Exterior / Interior / Amenity / Team / Product / Aerial / 360]
Gap from audit: [Specific finding, e.g., "No interior photos newer than 2022"]
Priority: [P1 Must-have / P2 Should-have / P3 Nice-to-have]

REQUIRED SHOTS:
1. [AssetType] [subject] — [plain-English description]
   Filename pattern: {client-slug}_{ASSETTYPE}_{subject}_01_{YYYYMMDD}_RAW.{ext}
   Drive destination: /03-raw-media/{subfolder}/

2. [AssetType] [subject] — [description]
   Filename pattern: ...
   Drive destination: ...
```

### Priority rules

- **P1 (Must-have)** — Fills a scoring gap of 4+ points in Photo/Video.
  No delivery without these.
- **P2 (Should-have)** — Fills a scoring gap of 2-3 points. Scheduled
  for first media capture session.
- **P3 (Nice-to-have)** — Fills a scoring gap of 1 point or supports
  ongoing content. Captured opportunistically.

### Shot count guidelines by belt

| Belt | Total Shots (target) | Video | 360 | Aerial |
|---|---|---|---|---|
| White | 15-25 | 1 short | 2-3 | Optional |
| Brown | 30-50 | 2-3 pieces | 5-8 | 1 aerial sequence |
| Black | 60-100+ | Full package | 10+ | Full aerial + sunrise/night |

---

## STEP 5: GBP OPTIMIZATION CHECKLIST WITH COPY

For each gap in the GBP Completeness score, produce a specific,
copy-paste-ready fix.

### Output structure per GBP gap

```
GBP FIX #N: [Element name]
Current state: [What the audit found]
Target state: [What it should be]
Action: [Exactly what to do]
Copy to use: [If applicable — draft the actual text]
Where to apply: [GBP dashboard location]
Estimated time: [5 min / 15 min / 30 min]
```

### StoryBrand filter for all copy

Every piece of copy written for GBP (description, services, posts)
must pass this check internally before output:

- Is the customer the hero? (Not "we've been doing this for 20 years" —
  instead "you want [outcome], here's how we deliver it")
- Is the problem clear? (What friction does this business remove?)
- Is the plan simple? (3 steps or fewer)
- Is the CTA obvious?

### Description copy template (150-750 chars)

```
[Customer occasion hook — what they want]. [Business name] in
[trade area] is where [target customer] [gets outcome]. [One-line
differentiator proof]. [Optional: hours/neighborhood anchor].
Call [phone] or visit [website] to [next step].
```

Keep it tight. Do NOT use filler phrases like "we pride ourselves"
or "we have been serving the community." Lead with customer outcome.

---

## STEP 6: LISTINGS CLAIM SEQUENCE BY BELT

Based on the recommended belt from the audit, produce the exact
listings claim sequence.

### White Belt — Listings scope

```
TIER 1 (Week 1):
  [ ] Google Business Profile — optimize existing listing
       URL: business.google.com
       Verification: [method from audit]
  [ ] Apple Business Connect — claim + verify
       URL: business.apple.com
       Verification: Phone PIN
  [ ] Yelp for Business — claim + verify
       URL: biz.yelp.com
       Verification: Phone/email

TIER 2 (Week 2):
  [ ] Bing Places — claim + verify
       URL: bingplaces.com
  [ ] NAP consistency check — top 5 directories
```

### Brown Belt — Listings scope

```
TIER 1 (Week 1): All White Belt items

TIER 2 (Week 2):
  [ ] Apple Business Connect — full optimization + Showcases
  [ ] Yelp — full optimization + photos synced from GBP
  [ ] Bing Places — full optimization
  [ ] Facebook Business — optimization + page linking
  [ ] NAP audit — top 10 directories

TIER 3 (Week 3):
  [ ] LocalBusiness schema on website (basic)
  [ ] Industry-specific directory (1-2 relevant)
```

### Black Belt — Listings scope

```
TIER 1 + TIER 2 (Weeks 1-2): All Brown Belt items

TIER 3 (Weeks 3-4):
  [ ] Data aggregator submissions:
       - Factual
       - Localeze (Neustar)
       - Acxiom
       - Infogroup / Data Axle
  [ ] Full schema markup: LocalBusiness + FAQ + Speakable
  [ ] AI discoverability audit:
       - ChatGPT citation check
       - Perplexity citation check
       - Gemini citation check
  [ ] Industry-specific directories (all relevant)
  [ ] Quarterly AI visibility report scheduled
```

---

## STEP 7: UPLOAD / PUBLISH SEQUENCE

After media is captured and edited, publish in this exact order:

```
SEQUENCE 1 — GBP Photos (Day 1 of publish)
  1. Upload 10-15 best exterior photos first (establishes place)
  2. Upload 10-15 interior photos (establishes space)
  3. Upload team/product photos (establishes trust/offer)
  4. Publish 360 tour (if captured)
  5. Upload cover photo (best single shot)
  6. Upload logo / profile photo

SEQUENCE 2 — GBP Video (Day 2-3)
  1. Upload short intro video (30-90 sec)
  2. Add video to primary category

SEQUENCE 3 — Website (Day 4-7)
  1. Replace hero image with best new exterior
  2. Embed 360 tour (if applicable)
  3. Update gallery section
  4. Embed video on homepage

SEQUENCE 4 — Listings Sync (Week 2)
  1. Apple Business Connect — upload top 10 photos
  2. Yelp — upload top 10 photos
  3. Bing Places — upload top 10 photos
  4. Facebook — upload album + set cover

SEQUENCE 5 — Social Publish (Week 3+)
  1. Schedule content releases per ongoing plan
```

**Rule:** Never publish unfinished assets. Only files in `_FINAL` state
with Drive location `05-published-assets/` are allowed on live channels.

---

## STEP 8: GHL TASK CONTENT (Copy-Paste-Ready)

Generate copy-paste-ready task content mapped to the Client Delivery
Pipeline V01 stages. The user pastes this into GHL as task descriptions.

### Format per GHL stage

```
GHL STAGE: [Exact stage name from Client Delivery Pipeline V01]

Task Title: [Client Slug] — [Action]
Task Description:
[3-5 lines of copy-paste-ready detail]
- What to do
- Where files live
- What done looks like
- Belt-specific scope note

Due: [Timeline — e.g., "Day 3 of onboarding"]
Tags to apply: [Specific tags from GHL custom fields]
```

### Reference: Client Delivery Pipeline V01 Stages

Use only these stage names (they already exist in GHL — verified against
live build 2026-04-18 — do NOT invent new stages):

1. Onboarding
2. Media Capture Scheduled
3. Media Capture Complete
4. Content in Production
5. Publishing & Optimization
6. Live — Monthly Recurring
7. Paused
8. Cancelled

**Stage usage notes for playbook task generation:**
- **Onboarding** — Intake, signed agreement, Drive scaffold created, client welcome
- **Media Capture Scheduled** — Booked on Media Capture — 2 hr V01 calendar, shot list in hand
- **Media Capture Complete** — All raw files named per convention, uploaded to `03-raw-media/` subfolders
- **Content in Production** — Editing, 360 stitching, video cuts; working files in `04-edited-deliverables/` with `_EDIT` state tag
- **Publishing & Optimization** — GBP uploads, listings sync, website embed; files move to `05-published-assets/` with `_FINAL` state tag
- **Live — Monthly Recurring** — Delivery complete; client on recurring cadence; monthly content plan active
- **Paused** — Contract active but work paused (client request, seasonal, etc.)
- **Cancelled** — Contract ended; archive assets, process retention

Generate at least one task per stage. Some stages may have 2-3 tasks
depending on belt tier. **Do NOT generate tasks for "Intake Complete",
"Media Captured", "Assets In Production", "Assets Delivered", "Client
Approval", or "Published / Live" — these stages do NOT exist in the
live pipeline.**

---

## STEP 9: HTML OUTPUT STRUCTURE

The final deliverable is a single HTML file with this section order:

1. **Header** — Business name, client slug, date generated, belt tier,
   composite score (from audit)
2. **Executive Summary** — 3-sentence overview: what the audit found,
   what this playbook delivers, what success looks like
3. **Drive Folder Scaffold** — Shows the locked folder structure for
   this client with client-slug substituted
4. **Filename Convention Reference** — The locked format + examples
   specific to this client
5. **Shot List** — Gap-driven, prioritized (P1/P2/P3), with filename
   patterns and Drive destinations
6. **GBP Optimization Checklist** — Every fix with copy, location,
   estimated time
7. **Listings Claim Sequence** — Belt-specific tiered checklist
8. **Upload / Publish Sequence** — Ordered, numbered
9. **GHL Task Content** — Stage-by-stage copy-paste blocks
10. **Appendix — Asset Taxonomy** — Full AssetType + Subject reference
    tables (so the document is self-contained)

### HTML/CSS design rules

- Header uses Primary Orange `#F47920` as accent
- Body text on White `#FFFFFF` background
- Section headers in Charcoal `#3D3D3D`
- Checkboxes styled as orange-outlined squares
- Monospace font for filenames and code blocks (use Google Font
  `JetBrains Mono` or `Roboto Mono`)
- Sans-serif for body (use Google Font `Inter`)
- Print-friendly — no fixed-position elements, clean page breaks
  between major sections
- Clickable checkboxes are decorative-only (pure HTML, no JS required)
- Include a small Ninja-360 mark in the header (orange text logo:
  "NINJA-360" wordmark is acceptable — do not invent image assets)

---

## STEP 10: QUALITY CHECKS BEFORE OUTPUT

Before writing the HTML, verify:

1. **Audit data is real** — Pulled from actual `/ninja360-visibility-analyzer`
   output in conversation. Not invented.
2. **Client slug is valid** — Lowercase, hyphenated, under 40 chars
3. **All shot filenames match the locked format** — No deviations
4. **All Subject tags are from locked vocabulary** — No invented tags
5. **Belt recommendation matches the audit output** — Not upgraded/downgraded
6. **GHL stages are the real V01 stages** — Not invented
7. **No pricing** — Dollar amounts do not appear in the playbook
8. **No scope creep** — If the audit didn't flag it, don't include it
9. **StoryBrand filter applied to all customer-facing copy** — Customer
   is hero, problem clear, plan simple, CTA obvious
10. **KPI 5P check** — Every major section reinforces at least one of
    Pitch / Publish / Product / Profile / Partnership

If any check fails, fix before output. Do not ship a playbook that
fails QC.

---

## STEP 11: POST-OUTPUT BEHAVIOR

After delivering the HTML file:

1. **Save it** to `/mnt/user-data/outputs/playbook-{client-slug}-{YYYYMMDD}.html`
2. **Present it** via the `present_files` tool
3. **Give a 3-line summary** in chat:
   - Total shots in the list (by priority)
   - Total GBP fixes
   - Total GHL tasks generated
4. **Stop.** Do not offer add-ons, next steps, or "would you like me
   to also..." Unless Tim asks, the skill is done.

---

## WHAT THIS SKILL DOES NOT DO

- Does not execute Drive operations (no bulk rename, no file moves)
- Does not create anything directly in GHL
- Does not generate media (no image/video production)
- Does not write full website copy (only GBP description + basic schema)
- Does not run the audit (that's `/ninja360-visibility-analyzer`)
- Does not generate the client-facing audit report (that's
  `/ninja360-audit-report-publisher`)
- Does not track delivery status over time (that's GHL's job)
- Does not handle pricing, contracts, or invoicing

If the user asks for any of the above, redirect to the right tool
or flag as out of scope.

---

## HANDOFF FROM THIS SKILL

After the playbook is delivered, the natural next steps are:

1. **Tim reviews** — makes any client-specific adjustments
2. **Client Delivery Pipeline V01** — tasks get pasted into GHL
3. **Drive scaffold** — folders get created per the locked structure
4. **Media capture scheduled** — shot list goes with Tim to the job
5. **Files named and routed** — per the locked filename + folder rules

The playbook is the contract between audit and delivery. Once
delivered, Tim owns execution.

---

## VERSION HISTORY

- **v1.1 — 2026-04-18 — Live GHL reconciliation.** Step 8 Client Delivery Pipeline V01 stage names corrected. Prior v1.0 fabricated stages (Onboarding Started, Intake Complete, Media Captured, Assets In Production, Assets Delivered, Client Approval, Published / Live) that do NOT exist in live GHL. Replaced with verified stages: Onboarding, Media Capture Scheduled, Media Capture Complete, Content in Production, Publishing & Optimization, Live — Monthly Recurring, Paused, Cancelled. Added stage usage notes for task generation.

- **v1.0 — Initial build.** Covers shot list, GBP checklist, listings
  sequence, publish sequence, GHL task copy. Output: single HTML.
  Downstream of ninja360-visibility-analyzer. Upstream of actual
  fulfillment work in GHL Client Delivery Pipeline V01.
