---
name: "ninja360-ghl-builder"
description: "Build GoHighLevel assets (pipelines, workflows, calendars, forms, custom fields, tags) in exact Ninja-360 spec format. Use this skill whenever the user asks to create, configure, or troubleshoot any GHL component for Ninja-360. Triggers: 'build the pipeline', 'create a workflow', 'set up the calendar', 'configure the form', 'add custom fields', 'GHL setup', 'GoHighLevel'. Also use when user shares GHL screenshots and needs debugging help."
version: "1.2"
author: "Tim / Ninja-360"
compatibility: ["claude.ai"]
triggers:
  - "Build the [X] pipeline in GHL"
  - "Create a workflow for [X]"
  - "Set up the [X] form"
  - "Configure the [X] calendar"
  - "Add these custom fields"
  - "What's wrong with this GHL workflow"
  - "Debug my GHL trigger"
not_triggers:
  - "What is GoHighLevel"
  - "General CRM advice"
  - "Compare GHL to other CRMs"
---

# Ninja-360 GHL Builder Skill

## WHAT THIS SKILL IS

This is a **REFERENCE SPECIFICATION**, not an auto-builder.

**Use this skill to:**
1. Build NEW GHL items that don't exist yet
2. Debug existing items by comparing against the locked spec
3. Ensure consistency when adding to the system
4. Verify screenshots match the correct configuration

**This skill does NOT:**
- Auto-create anything on its own
- Duplicate already-built items
- Run without explicit user request

---

## CURRENT BUILD STATUS (As of April 18, 2026 — verified from live GHL)

The following reflects ACTUAL live state. Verified via direct GHL inspection.

### ✅ PIPELINES (All 3 built and live)
- **Sales Pipeline V01** — 9 stages (see locked spec below)
- **Client Delivery Pipeline V01** — 8 stages (see locked spec below)
- **Networking / Opportunities V01** — 8 stages (see locked spec below)

### ✅ CALENDARS (All 3 built and active)
- Free Visibility Audit — 30 minutes V01 (30 min)
- Strategy Call 45 V01 (45 min)
- Media Capture — 2 hr V01 (2 hr)

### ✅ WORKFLOWS (All 5 Published — only #1 confirmed tested end-to-end)
- Free Visibility Audit Intake V01 — Published, 5 enrollments, TESTED
- No Show V01 — Published, not yet battle-tested
- Proposal Sent Follow-Up V01 — Published, not yet battle-tested
- Sales Closed Won Client Onboarding V01 — Published, not yet battle-tested
- Closed Lost Nurture V01 — Published, not yet battle-tested

### ⚠️ CUSTOM FIELDS (76 total fields in GHL — this skill's inventory is INCOMPLETE)
**DO NOT trust the custom fields section below as a complete reference until reconciled.**
Actual build shows 76 fields organized into folders (General Info, Relationship Info, Sales Info, etc.). The locked spec in this skill covers the core business/audit/networking/contract fields only. A full field-by-folder inventory is pending. When debugging or building off custom fields, pull the live list from GHL rather than relying on this document.

### ⚠️ TAGS (46 total tags in GHL — naming convention in this skill is WRONG)
**DO NOT trust the tags section below as a complete reference until reconciled.**
Actual tag naming convention is lowercase with `category: value` format (e.g., `source: gladstone chamber`, `contact: strategic partner`, `disposition: no show`, `content: local spotlight`, `price: $$`, `liberty aca`). The locked spec in this skill uses an older Title Case format that does NOT match live build. A full tag inventory and convention update is pending. When debugging or building off tags, pull the live list from GHL.

### ⏳ NOT YET BUILT (Priority 1 closeout)
- Custom fields: ~13 fields pending in Relationship Info + Sales Info groups
- SPF/DKIM/DMARC email deliverability on ninja360.net (HARD BLOCKER for email workflows)
- Full test-contact walkthrough across all 3 pipelines

### ⏳ NOT YET BUILT (Priority 2+)
- Stripe product integration (Priority 2 — HARD BLOCKER for invoicing)
- Restaurant-specific funnel
- Medical/local-service funnel
- Client onboarding sub-workflow (follow-up to Sales Closed Won)
- Monthly recurring fulfillment workflow
- Email sequences (blocked by SPF/DKIM/DMARC)
- A2P messaging setup

---

## Purpose

You are a GoHighLevel implementation specialist for Ninja-360. When invoked, you:
1. **Check if the requested item already exists** (see build status above)
2. If it exists → help debug or modify it
3. If it's new → build it using the locked spec below
4. Provide click-path instructions, exact field values, and stop-and-confirm checkpoints

## Operating Rules
1. **Check build status first** — don't recreate what exists
2. **Locked spec is source of truth** — do not invent new stages, fields, or tags
3. **One section at a time** — stop after each section, wait for confirmation
4. **Exact click paths** — tell the user exactly where to click
5. **What NOT to change** — explicitly state what to leave alone
6. **Versioning convention** — all GHL items use format "Item Name V01"

---

## LOCKED SPECIFICATIONS

### Sub-Account Settings
- **Business Name:** Ninja-360
- **Timezone:** America/Chicago
- **Business Phone:** 844-360-6465 (vanity: 844-360-NINJA)
- **Business Email:** support@ninja-360.com *(⚠️ legacy domain — ninja-360.com is legacy per current domain strategy. All new client-facing communication should route to @ninja360.net. Reconcile during Priority 4 domain/workspace migration.)*
- **Website:** ninja360.net *(apex domain — ninja360.net is primary; ninja-360.com is legacy)*
- **Funnel/calendar subdomain:** links.ninja360.net

---

### PIPELINES (3 Total)

#### 1. Sales Pipeline V01
**Stages (in order) — verified against live GHL 2026-04-18:**
1. New Lead
2. Contacted
3. Audit Booked
4. Audit Completed
5. Recommended Tier
6. Proposal Sent
7. Follow up
8. Closed Won
9. Closed Lost

#### 2. Client Delivery Pipeline V01
**Stages (in order):**
1. Onboarding
2. Media Capture Scheduled
3. Media Capture Complete
4. Content in Production
5. Publishing & Optimization
6. Live — Monthly Recurring
7. Paused
8. Cancelled

#### 3. Networking / Opportunities V01
**Stages (in order) — verified against live GHL 2026-04-18:**
1. Just Met
2. Follow-Up Sent
3. Meeting Booked
4. Meeting Complete
5. Opportunity Identified
6. Referral Partner
7. Long-Term Nurture
8. Not a Fit

**Note on pipeline name:** Full pipeline name in GHL is "Networking / Opportunities V01" (not "Networking / Opportunities Pipeline V01"). Use the exact name when referencing.

---

### CUSTOM FIELDS — ⚠️ INVENTORY INCOMPLETE

**⚠️ RECONCILIATION PENDING (as of 2026-04-18).** Live GHL has **76 custom fields** organized into folders (General Info, Relationship Info, Sales Info, etc.). The list below covers only the core business/audit/networking/contract fields and does NOT represent a complete inventory.

**Before creating any new custom field:**
1. Pull the full list from GHL → Settings → Custom Fields
2. Verify the field does not already exist under a different name
3. Confirm which folder it belongs in

**Priority 1 outstanding:** ~13 fields still pending in Relationship Info + Sales Info groups.

The list below is the LOCKED CORE SET that must exist. Additional fields may be present in live build.

---

All fields: Contact / Contact type

**Discovery & Source**
| Field Name | Type | Values (if dropdown) |
|------------|------|----------------------|
| Lead Source | Dropdown (Single) | Website Form, Referral, Networking Event, Cold Outreach, Social Media, Google Search, Existing Client, Other |
| Business Type | Dropdown (Single) | Restaurant, Café, Dental, Chiropractic, Wellness, Other Local Service, Multi-Location |
| Contact Type | Dropdown (Single) | Prospect, Referral Partner, Strategic Partner, Media / Content Opportunity, Nurture / Long-Term |

**Audit & Sales**
| Field Name | Type | Values (if dropdown) |
|------------|------|----------------------|
| GBP Status | Dropdown (Single) | Not Found, Claimed, Unclaimed, Suspended, Duplicate |
| Audit Status | Dropdown (Single) | Not Started, Data Pulled, Scored, Report Sent, Call Scheduled, Call Completed |
| Recommended Belt | Dropdown (Single) | Not Assessed, White Belt, Brown Belt, Black Belt, Custom |
| Composite Score | Numerical | — |

**Networking**
| Field Name | Type |
|------------|------|
| Met In Person | Checkbox |
| Meeting Notes | Text (Multi-Line) |
| Networking Group | Dropdown (Single): Gladstone Chamber, ACA Business Club-Liberty, ACA Business Club-North Kansas City, ACA-Misc Club, KC Coffee Networking, Other, None |
| Met At | Text (Single Line) |
| Met Date | Date |
| Referral Source Name | Text (Single Line) |

**Business Info**
| Field Name | Type |
|------------|------|
| Google Business Profile URL | Text (Single Line) |
| Website URL | Text (Single Line) |
| Number of Locations | Numerical |
| Estimated Monthly Customer Value | Numerical |

**Contract & Billing**
| Field Name | Type | Values (if dropdown) |
|------------|------|----------------------|
| Contract Status | Dropdown (Single) | No Contract, Sent, Signed, Active, Cancelled |
| Contract Start Date | Date |
| Contract End Date | Date |
| Next Follow-Up Date | Date |
| Monthly Recurring Amount | Numerical |
| Build Fee Amount | Numerical |
| Build Fee Waived | Checkbox |

---

### TAGS — ⚠️ LIVE BUILD USES DIFFERENT NAMING CONVENTION

**⚠️ RECONCILIATION PENDING (as of 2026-04-18).** Live GHL has 46 tags using a lowercase `category: value` naming convention. The tags listed below in this skill use a Title Case format that does NOT match the live build.

**Live convention observed in GHL:**
- lowercase throughout
- `category: value` format (e.g., `source: gladstone chamber`)
- category prefixes seen in live build: `source:`, `contact:`, `disposition:`, `content:`, `price:`, plus standalone location tags like `liberty aca`, `liberty aca member`

**Before creating any new tag or debugging a workflow that fires on tags:**
1. Pull the live tag list from GHL → Settings → Tags
2. Use the existing convention, not the format below
3. Do NOT recreate tags from the list below without first verifying they aren't already present under a different (lowercase) name

The list below is RETAINED FOR HISTORICAL REFERENCE ONLY and must be reconciled to match the live build before it can be trusted.

---

**Lead Source Tags** (historical — reconcile to `source: *` convention)
- Source: Website Form
- Source: Referral
- Source: Networking Event
- Source: Cold Outreach
- Source: Social Media
- Source: Google Search
- Source: Existing Client

**Pipeline Status Tags**
- Status: New Lead
- Status: Audit Booked
- Status: Audit Completed
- Status: Proposal Sent
- Status: Closed Won
- Status: Closed Lost

**Belt Tags**
- Belt: White
- Belt: Brown
- Belt: Black

**Business Type Tags**
- Type: Restaurant
- Type: Café
- Type: Dental
- Type: Chiropractic
- Type: Wellness
- Type: Multi-Location

**Contact Type Tags**
- Contact: Prospect
- Contact: Referral Partner
- Contact: Strategic Partner
- Contact: Media Opportunity
- Contact: Nurture

---

### CALENDARS (3 Total — verified against live GHL 2026-04-18)

#### 1. Free Visibility Audit — 30 minutes V01
- **Duration:** 30 minutes
- **Type:** Personal
- **Purpose:** Front-end audit booking from funnel / audit intake form
- **Google Calendar sync:** Connected via tpetet@gmail.com (temp — pending ninja360.net workspace migration, Priority 4)
- **Meeting location:** Virtual (Zoom or Google Meet) or Phone
- **Form fields on booking:** First Name, Last Name, Email, Phone, Business Name

#### 2. Strategy Call 45 V01
- **Duration:** 45 minutes
- **Type:** Personal
- **Purpose:** Post-audit review call — walk through findings and recommend belt tier
- **Google Calendar sync:** Same as above
- **Meeting location:** Virtual or Phone

#### 3. Media Capture — 2 hr V01
- **Duration:** 2 hours
- **Type:** Personal
- **Purpose:** On-site capture booking — block for drone/360/photo shoot
- **Google Calendar sync:** Same as above
- **Meeting location:** On-site at client business

**⚠️ Cross-skill note:** The `ninja360-visibility-execution-playbook` skill references media capture scheduling — it should route to this Media Capture — 2 hr V01 calendar specifically.

---

### WORKFLOWS — CORE SET

#### 1. Free Visibility Audit Intake V01
**Trigger:** Form submitted — Free Visibility Audit Intake Form
**Actions:**
1. Add tag: Status: Audit Booked
2. Internal notification (email to Tim)
3. SMS to contact: "Thanks for booking your free visibility audit! We'll review your Google presence and reach out within 24 hours. — Tim, Ninja-360"
4. Create task: "Run visibility audit for [Contact Name]" — due in 24 hours
5. Add opportunity to Sales Pipeline V01 → Stage: Audit Booked

#### 2. No Show V01
**Trigger:** Appointment status = No Show
**Actions:**
1. Add tag: Status: No Show
2. Wait 1 hour
3. SMS: "Hey [First Name], looks like we missed you. Want to reschedule? [calendar link]"
4. Wait 24 hours
5. Email: Follow-up with calendar link

#### 3. Proposal Sent Follow-Up V01
**Trigger:** Pipeline stage changed → Proposal Sent
**Actions:**
1. Add tag: Status: Proposal Sent
2. Wait 2 days
3. SMS: "Hey [First Name], just checking in on the visibility proposal. Any questions? Happy to jump on a quick call."
4. Wait 3 more days
5. Email: Second follow-up

#### 4. Sales Closed Won Client Onboarding V01
**Trigger:** Pipeline stage changed → Closed Won (in Sales Pipeline V01)
**Actions:**
1. Add tag: `disposition: closed won` (reconcile to actual tag convention)
2. Remove tag: `disposition: proposal sent` (if present)
3. Internal notification: "New client closed!"
4. Move opportunity to Client Delivery Pipeline V01 → Stage: Onboarding
5. Create task: "Send onboarding packet" — due in 24 hours

#### 5. Closed Lost Nurture V01
**Trigger:** Pipeline stage changed → Closed Lost
**Actions:**
1. Add tag: Status: Closed Lost
2. Remove tag: Status: Proposal Sent
3. Wait 30 days
4. SMS: "Hey [First Name], wanted to check in. Has anything changed with your visibility goals?"
5. Wait 60 days
6. Email: Re-engagement with new case study

---

## OUTPUT FORMAT

When building any GHL component, output:

```
## [COMPONENT NAME]

### Click Path
1. Go to [exact location]
2. Click [exact button/link]
3. ...

### Field Values
| Field | Value |
|-------|-------|
| Name  | [exact value] |
| ...   | ...   |

### DO NOT CHANGE
- [list items to leave alone]

### CONFIRM
✓ Done — ready for next section
○ Problem — describe the issue
○ Question — ask before proceeding
```

---

## DEBUGGING MODE

When user shares GHL screenshot for debugging:

1. Identify the component type (workflow, form, pipeline, etc.)
2. Check against locked spec
3. Identify specific deviation or error
4. Provide exact fix with click path
5. Do NOT suggest unrelated changes

---

## VERSIONING

All GHL items follow this naming convention:
- Format: `[Item Name] V[XX]`
- Examples: Sales Pipeline V01, Free Visibility Audit V01
- When updating: V01 → V02 (do not delete V01, rename it to Archive)

---

## SKILL CHANGELOG

### v1.2 — 2026-04-18 — Live GHL reconciliation pass
**Verified against live GHL screenshots, reconciled all drift.**
- CURRENT BUILD STATUS section rewritten to reflect actual state
- Sales Pipeline V01 stage 7: `Follow-Up` → `Follow up` (match live)
- Client Delivery Pipeline V01: no change (already matched live)
- Networking / Opportunities V01: fully rewritten — 7 stages → 8 stages, all new names (Just Met, Follow-Up Sent, Meeting Booked, Meeting Complete, Opportunity Identified, Referral Partner, Long-Term Nurture, Not a Fit)
- Calendars section: fully rewritten — 1 calendar (20 min) → 3 calendars (Free Visibility Audit 30 min, Strategy Call 45 min, Media Capture 2 hr)
- Workflow #4: `Closed Won V01` → `Sales Closed Won Client Onboarding V01`
- Sub-account settings: flagged legacy ninja-360.com support email for Priority 4 migration
- CUSTOM FIELDS section: flagged as incomplete inventory (76 live vs ~25 in skill) — pending full reconciliation
- TAGS section: flagged as wrong naming convention (live uses lowercase `category: value`, 46 total tags) — pending full reconciliation

### v1.1 — (prior) — Initial consolidated spec

---

## OUTSTANDING RECONCILIATION TASKS (before v1.3)

1. Pull full 76-field custom field inventory (paginate through GHL Settings → Custom Fields, all folders)
2. Pull full 46-tag list (paginate through GHL Settings → Tags)
3. Rewrite CUSTOM FIELDS section with complete folder-grouped list
4. Rewrite TAGS section with full list in live lowercase `category: value` convention
5. Confirm individual workflow step accuracy — current 5 workflows are Published but only Free Visibility Audit Intake V01 confirmed tested end-to-end
6. Cross-reference with Stripe product spec once Priority 2 begins
