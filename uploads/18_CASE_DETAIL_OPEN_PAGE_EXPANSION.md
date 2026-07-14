# 18_CASE_DETAIL_OPEN_PAGE_EXPANSION.md
# GOVINDANI NGO OS — CASE DETAIL OPEN PAGE EXPANSION

## Goal

Repair and expand the **Case Detail** full-page screen so it becomes a practical working screen for the NGO owner, not just a pretty summary.

Current problem:

The case page is too shallow. It shows some basic numbers and a few small cards, but it does **not** give enough working intelligence for the NGO owner to manage, optimize, and compare the case properly.

This page must become the main operating screen for one case.

Do **not** convert it back into a modal.

Do **not** redesign unrelated modules.

Only improve:

**Case Management → Open Case Detail Page**

---

## Required Scope

This upgraded Case Detail page must clearly cover:

1. Case Analytics
2. Case Strategy
3. Case Donors
4. Case Updates
5. Case Reports
6. Repeat donors in this case
7. Fundraisers performance in this case
8. This case vs other cases
9. This case category insights
10. Day-wise donation average
11. Highest donation days
12. Lowest donation days
13. What went well
14. What did not go well
15. Recommended next actions

---

## Keep Existing Context

Keep the same page context:

- Breadcrumb: Back to Cases
- Title: Heart surgery for baby Aarav
- Case ID: CASE-2026-0042
- Category: Medical
- Beneficiary: Aarav Kumar
- Urgency: Critical
- Status chips: Draft / Review / Approved / Fundraising Active / Updates
- Primary status badge at top right: Fundraising Active

Keep the main footer action row, but improve logic and relevance:

- Edit Case Info
- Record Cash Donation
- Mark Failed
- View Audit
- Add Update
- Convert to Success Story

No dead buttons.

---

## Required Information Architecture

Convert the case page into a **tabbed open-page layout**.

Required tabs:

1. Overview
2. Analytics
3. Strategy
4. Donors
5. Updates
6. Reports
7. Audit

The page should open on **Overview** by default.

Each tab must feel like a real working screen.

---

# TAB 1 — OVERVIEW

## Purpose

Give the NGO owner one strong snapshot of the case.

## Required sections

### A. Top KPI strip

Show these KPI cards:

- Target Amount
- Raised Amount
- Pending Amount
- Donor Count
- Average Gift
- Repeat Donor %
- Day-wise Average
- Best Day Collection

Example values:

- Target: ₹4,50,000
- Raised: ₹3,92,000
- Pending: ₹58,000
- Donors: 128
- Average Gift: ₹3,063
- Repeat Donor %: 34%
- Daily Average: ₹3,267
- Best Day: ₹1,80,000

### B. Progress and pace band

Show:

- current % of target reached
- days live
- required daily run-rate to finish
- projected completion date
- urgency indicator

### C. Donation trend chart

Show last 7 / 14 / 30 day donations with toggle.

### D. Case updates summary

Show latest 3 updates with date and source.

### E. Product goals / expense goals

Keep current product-goal idea, but make it cleaner:

Columns:
- Product / Need
- Goal Amount
- Raised
- Gap

Actions:
- Add Product
- Edit Product

### F. Donors who donated

Show top donors in this case.

### G. Fundraiser contribution summary

Show top fundraiser / source / channel contribution.

### H. Quick action panel

Show practical buttons:
- Send donor reminder
- Add case update
- Share public page
- Assign fundraiser
- Download case report

---

# TAB 2 — ANALYTICS

## Purpose

Give practical case-level intelligence.

## Required sections

### 1. Day-wise donation average

Show chart + value.

Metrics:
- average per day
- last 7 day avg
- last 30 day avg
- pace vs target

### 2. Highest donation days

Show top 5 days:
- date
- amount raised
- donor count
- source that worked best
- what happened that day

Example:
- 12 Jun — ₹1,80,000 — 14 donors — WhatsApp — doctor update posted

### 3. Lowest donation days

Show lowest 5 days:
- date
- amount raised
- donor count
- suspected reason

### 4. Repeat donors in this case

Show:
- repeat donor count
- repeat donor revenue
- repeat donor %
- top repeat donors
- average repeat gap

Actions:
- View repeat donors
- Send special thank-you
- Ask for monthly support

### 5. Donation source mix

Breakdown by:
- Website
- WhatsApp
- Fundraiser
- QR
- Telecaller
- Corporate / Offline

Use bar/pie chart.

### 6. Donation size distribution

Buckets:
- ₹1–500
- ₹501–1,000
- ₹1,001–5,000
- ₹5,001–10,000
- ₹10,000+

### 7. Conversion performance

Show:
- page visitors
- donate clicks
- completed donations
- conversion rate
- open-to-donate rate

### 8. Donor timing insight

Show:
- best weekday
- best weekend day
- best hour slot
- best campaign channel timing

### 9. Case category insights

Compare this case against other cases in the same category.

Show:
- category average raise
- average completion time
- average donor count
- this case percentile within category
- category conversion benchmark

### 10. This case vs others

Create comparison table and charts.

Compare with:
- all active cases
- other medical cases
- top 5 cases this month

Metrics:
- raised amount
- target % achieved
- donor count
- avg gift
- repeat donor %
- days live
- daily pace
- conversion rate

### 11. Public-page performance

Show:
- page visits
- donate clicks
- bounce/drop-off
- scroll depth if available
- most clicked CTA

### 12. Actionable analytics panel

Every analytics block must end with a plain-language takeaway:

- What happened
- Why it matters
- What to do next

Example:

What happened:
Donation rate is strongest on Friday evenings.

Why it matters:
This case gets attention when update + urgency messaging is sent before weekend.

What to do next:
Schedule donor reminder Friday 6 PM and post beneficiary update before that.

---

# TAB 3 — STRATEGY

## Purpose

Help NGO owner decide what to do next.

## Required sections

### 1. What went well

Create positive insights list.

Examples:
- Doctor update created trust
- WhatsApp reminder drove most donations
- Repeat donors gave 34% of total
- Medical urgency message improved conversion
- 3 donors upgraded after case update

### 2. What did not go well

Examples:
- Donation slowed after day 10
- No update posted for 7 days
- Telecaller contribution is low
- QR source has poor conversion
- High-value donors not re-contacted

### 3. Recommended actions

Rank actions by priority:
- High
- Medium
- Low

Example actions:
- Send reminder to repeat donors
- Add hospital estimate update
- Call 5 major donors
- Reassign underperforming fundraiser
- Publish success-progress milestone
- Boost WhatsApp campaign

### 4. Strategy board

Sections:
- Immediate actions (today)
- Next 3 days
- Next 7 days
- Until target completion

### 5. Case playbook recommendation

Suggest the likely best route based on similar winning cases:

- Use beneficiary update
- push repeat donors first
- then run WhatsApp appeal
- then ask fundraisers to reopen warm leads

### 6. Channel effectiveness table

Columns:
- Channel
- Raised
- Donors
- Conversion
- Cost / Effort
- Recommendation

### 7. Fundraiser performance in this case

Show full section with:
- fundraiser name
- donors brought
- amount raised
- conversion %
- pending follow-ups
- average donation
- status

Actions:
- View fundraiser
- Message fundraiser
- Reassign
- View leads

### 8. Case readiness checklist

Checklist items:
- case approved
- beneficiary verified
- estimate uploaded
- updates posted recently
- public page complete
- donation links active
- fundraiser assigned
- reminders scheduled

---

# TAB 4 — DONORS

## Purpose

Give a proper donor management view for this case only.

## Required sections

### 1. Donor filters

Filters:
- all donors
- repeat donors
- first-time donors
- monthly donors
- high-value donors
- lapsed donors in this case
- source
- amount range
- date range
- communication status

### 2. Donor table

Columns:
- Donor Name
- First Gift Date
- Last Gift Date
- Total Given In This Case
- Lifetime Giving
- Donation Count In This Case
- Source
- Repeat / First-time
- Contact Status
- Next Action

### 3. Repeat donors card

Show repeat donors summary.

### 4. Donor opportunity list

Examples:
- gave twice, likely to give again
- opened update but did not donate
- gave high value once, no follow-up
- monthly donor likely to upgrade

### 5. Bulk actions

Actions:
- Send reminder
- Thank donors
- Export donor list
- Tag donors
- Assign follow-up
- Send WhatsApp / SMS / Email

---

# TAB 5 — UPDATES

## Purpose

Manage all case updates from one place.

## Required sections

### 1. Updates timeline

Show all updates with:
- date
- title
- content preview
- type (medical / milestone / urgent / beneficiary / document)
- visibility (internal / public)
- author

### 2. Add update panel

Allow:
- title
- description
- update type
- upload image/document
- mark as public update
- send to donors toggle

### 3. Update performance

For public updates show:
- views
- opens
- donations after update
- amount raised after update

### 4. Missing update warning

If no update in X days, show alert.

---

# TAB 6 — REPORTS

## Purpose

Give case-specific export and reporting.

## Required reports

1. Case Summary Report
2. Donation Ledger for This Case
3. Donor List for This Case
4. Repeat Donor Report
5. Fundraiser Performance Report for This Case
6. Daily Donation Trend Report
7. Source Performance Report
8. Case Update Timeline Report
9. Public Page Performance Report
10. Audit / Activity Report
11. Pending Amount & Projection Report
12. Comparative Case Benchmark Report

Export formats:
- Excel
- CSV
- PDF

Bulk options:
- one PDF bundle
- zip of separate files

Every report export must ask:
- purpose / export reason

---

# TAB 7 — AUDIT

## Purpose

Keep a clean case activity/audit log.

Show:
- date/time
- action
- actor
- role
- before/after if changed
- related record
- status
- view detail

Include activities such as:
- case created
- case approved
- goal updated
- fundraiser assigned
- public update posted
- donation recorded
- cash donation entered
- failed status marked
- success story conversion initiated

---

## Required Cross-Section Insights

These must appear somewhere across Overview / Analytics / Strategy, not be missed:

- Repeat donors in this case
- Fundraisers performance in this case
- This case vs other cases
- This case category insights
- Day-wise donation avg
- Highest donation days
- Lowest donation days
- What went well
- What did not go well
- What to do next

---

## Required Buttons and Logic

Every action button must work.

### Important required actions

- View all donors → opens case-filtered donor view
- Send reminder → opens communication composer with this case prefilled
- Add update → opens update form with this case prefilled
- Download report → opens report export modal for this case
- View fundraiser → opens fundraiser detail filtered to this case
- Convert to Success Story → opens success-story conversion workflow
- Mark Failed → opens failure reason modal
- Record Cash Donation → opens case-linked cash donation form
- View Audit → opens Audit tab or audit drawer

No fake buttons.

If an action is not supported, remove the button.

---

## Required Design Quality

Do not cram everything into one single long messy page.

Use:
- clean open-page tabs
- charts
- comparison cards
- practical tables
- simple takeaways
- priority action cards
- clean spacing
- meaningful section titles

Avoid:
- tiny unreadable cards
- duplicated data
- too many random badges
- decorative-only charts
- unexplained metrics
- empty sections

---

## Required Simple Language

This screen must be understandable by normal NGO owners.

Use simple labels like:
- Best donation day
- Slow donation days
- Repeat donors
- Top channel
- What worked well
- What needs attention
- Next best action

Avoid jargon-heavy labels.

---

## Acceptance Checklist

Before output, verify:

- Case page is open-page, not modal
- Tabs exist: Overview, Analytics, Strategy, Donors, Updates, Reports, Audit
- Case Analytics is fully covered
- Case Strategy is fully covered
- Case Donors is fully covered
- Case Updates is fully covered
- Case Reports is fully covered
- Repeat donors in this case are shown
- Fundraiser performance in this case is shown
- This case vs others is shown
- Case category insights are shown
- Day-wise donation average is shown
- Highest donation days are shown
- Lowest donation days are shown
- What went well is shown
- What did not go well is shown
- Recommended next actions are shown
- Buttons open real flows / filters / modals
- No dead buttons
- No unrelated modules changed

---

## Final Instruction

Repair only the **Case Detail open page**.

Make it the main operational screen for one case.

Do not touch unrelated modules.
