# 16_ROLE_BASED_NAVIGATION_AND_SCREEN_PURPOSE_CLEANUP.md
# GOVINDANI NGO OS — REMOVE UNNECESSARY COMMAND CENTER CHAOS

## Goal

Clean the product navigation and remove screens that confuse NGO owners.

Current issue:

The prototype contains many command-center tabs that look like requirement checklists, not practical product screens.

Examples:

- Fundraiser Dashboard appears inside NGO Owner view, but it should be visible only to fundraiser login.
- Public Growth Command Center has too many tabs and mixes website CMS, API, membership, volunteer, donor portal, and developer features.
- Some screens exist only because they were required in earlier phase prompts, but they are not useful daily screens for NGO owners.

The goal is to make the product role-based, simple, and practical.

Do not delete useful functionality.

Do not remove backend concepts.

But hide, move, rename, or restructure screens so each role sees only what they need.

---

# Rule 1 — Every Screen Must Have A Clear User Purpose

Every visible menu item must answer:

1. Who uses this screen?
2. Why would they open it today?
3. What action can they take here?
4. What report/list/detail does it show?
5. Is it daily-use, advanced-use, preview-only, developer-only, or super-admin-only?

If a screen cannot answer these, move it out of primary navigation.

---

# Rule 2 — NGO Owner Navigation Must Be Simple

For NGO Owner, sidebar should show:

## Main

- Home
- Analytics
- Donors
- Donations
- Case Management
- Campaigns
- Fundraising
- Website CMS
- Membership
- Communication
- Reports

## Advanced

- Compliance
- Public Growth
- Billing & Plans
- Settings

Do not show these in NGO Owner daily sidebar:

- Fundraiser Dashboard
- Agency Dashboard
- Telecaller CRM
- Super Admin Console
- Platform Intelligence
- Developer API
- Long phase verification checklists
- Role-specific portal screens as primary tabs

---

# Rule 3 — Fundraiser Dashboard Must Be Role-Specific

The current Fundraiser Dashboard inside Fundraising Command Center is confusing for NGO Owner.

Fix it:

## For NGO Owner

Inside Fundraising, show these practical tabs only:

1. Overview
2. Fundraisers
3. Agencies
4. Telecallers
5. Campaign Assignments
6. Tracking Links & QR
7. Attribution Ledger
8. Commission Ledger
9. Withdrawal Requests
10. Payouts
11. Disputes
12. Reports

Remove from NGO Owner visible tab list:

- Fundraiser Dashboard
- Agency Dashboard
- Telecaller CRM
- Telecaller Follow-ups
- Telecaller Performance
- Phase 3 Verification Checklist

These can exist only as role portals.

---

# Rule 4 — Create Role Portal Preview Area

Move role-specific dashboards to:

## Settings → Role Portal Preview

Tabs:

- Fundraiser Portal Preview
- Agency Portal Preview
- Telecaller Portal Preview
- Donor Portal Preview
- Member Portal Preview
- Volunteer Portal Preview

Each preview must show label:

> Preview only. This is not the NGO Owner daily workspace.

Each preview must also show:

- Role name
- What this user can see
- What this user cannot see
- Main actions available
- Privacy / masking note
- Link back to relevant admin screen

Example:

## Fundraiser Portal Preview

Purpose note:

> This preview shows what a fundraiser sees after login. Donor PAN, phone, email and address remain hidden unless NGO grants permission.

Visible actions:

- Copy My Link
- Download My QR
- Request Withdrawal
- View Statement
- View Campaign Material

Blocked:

- Full donor database
- PAN export
- NGO financial reports
- Compliance reports

---

# Rule 5 — Public Growth Must Be Simplified

Current Public Growth Command Center is too long.

For NGO Owner, Public Growth should show only these tabs:

1. Overview
2. Website Pages
3. Branding & Theme
4. Menu & Page Visibility
5. Preview & Publish
6. Domain & SSL
7. Public Donation Page
8. Case / Campaign Pages
9. Success & Failed Stories
10. Template Library
11. Public Trust Settings
12. Public Growth Reports

Move these out of Public Growth:

## Move to Settings → Developer / Integrations

- WordPress Plugin / Shortcodes
- Pro API Access
- API Keys
- Webhook Logs
- Public API Docs
- Rate Limits

## Move to Membership module

- Membership Plan Builder
- Membership Form Builder
- Membership Applications
- Membership Certificates & Cards
- Membership Renewal Engine
- Member Portal

## Move to Volunteer/Event module or Role Portal Preview

- Volunteer Directory
- Volunteer Applications
- Volunteer Tasks & Hours
- Event Management
- Event Attendance & Certificates
- Donor Public Portal

Public Growth should only handle public-facing website/case/donation/trust pages.

---

# Rule 6 — Membership Must Live In Membership Module

Membership should not be buried under Public Growth.

Membership sidebar/module should contain:

1. Dashboard
2. All Members
3. Plans
4. Form Builder
5. Applications
6. Payments
7. Certificates
8. ID Cards
9. Renewals
10. Bulk Messaging
11. Reports
12. Public Form Preview

Public Growth can link only to:

- Membership Page Visibility
- Public Membership Form Preview

---

# Rule 7 — Developer/API Items Must Move To Settings

Move these to:

## Settings → Developer / Integrations

- API Access
- API Keys
- Webhook Logs
- WordPress Plugin / Shortcodes
- Public API Docs
- Rate Limits

Do not show API Access inside Public Growth.

Do not show developer/API features in NGO Owner daily workflow unless the NGO has Pro/Enterprise developer access enabled.

If locked, show:

> Developer/API tools are available in Pro/Enterprise plans. Normal NGO owners do not need this for daily donation, receipt, case, membership or campaign work.

---

# Rule 8 — Verification Checklists Should Not Be Daily UI

Move all phase verification checklists to:

## Settings → QA / Prototype Audit

Include:

- Phase 1 Verification Checklist
- Phase 2 Verification Checklist
- Phase 3 Verification Checklist
- Phase 4 Verification Checklist
- Phase 5 Verification Checklist
- Button Registry
- Button Failure List
- Role Journey Tester
- Scenario Tests
- Flow Cleanup Audit

Do not show verification checklists inside operational modules.

---

# Rule 9 — Add Screen Purpose Label

For every remaining module/tab, add a small label:

- Daily Use
- Advanced
- Setup
- Report
- Preview Only
- Developer
- Super Admin Only

Examples:

- Fundraising → Overview: Daily Use
- Fundraising → Attribution Ledger: Advanced
- Settings → Developer / API Access: Developer
- Role Portal Preview → Fundraiser Portal: Preview Only
- Platform Intelligence: Super Admin Only

---

# Rule 10 — Add “Why This Screen Exists” Note

For complex screens, add a small explanation.

Examples:

## Fundraising → Attribution Ledger

Why this exists:

> Shows which fundraiser, agency, telecaller or tracking link influenced each donation. Useful for commission review and dispute handling.

## Public Growth → Public Trust Settings

Why this exists:

> Controls what trust information donors see on public pages, such as NGO registration, 80G, documents, contact details and receipt promise.

## Settings → Developer / API Access

Why this exists:

> Used only when NGO has developer/API access enabled. Normal NGO owners do not need this daily.

## Settings → Role Portal Preview

Why this exists:

> Used by NGO owners/admins to preview what other roles see after login, without mixing those role dashboards into daily NGO owner workspace.

---

# Rule 11 — Do Not Remove Data, Only Reorganize

Do not delete useful screens completely.

Reorganize them into the correct role/module.

If uncertain, move to one of these:

- Settings → QA / Prototype Audit
- Settings → Role Portal Preview
- Settings → Developer / Integrations

---

# Rule 12 — Sidebar Cleanliness

The NGO Owner sidebar must not become too long.

Avoid duplicate meanings:

Bad:

- Public Growth
- Website CMS
- Public Growth Command Center
- Website Command Center

Use simple naming:

- Website CMS
- Public Growth

If a module has a detailed internal tab list, keep it inside the module page, not as dozens of sidebar items.

---

# Rule 13 — Super Admin Must Stay Separate

Super Admin / Platform Intelligence should not appear in NGO Owner workspace.

Show Super Admin areas only when:

- logged in as Super Admin
- or explicitly in Settings → Role Portal Preview / QA mock preview

Super Admin sidebar should contain:

- Founder Dashboard
- NGO Tenants
- Platform Intelligence Center
- Billing & GST
- Plans & Coupons
- Add-ons & Credits
- Support Desk
- Service Marketplace
- Audit Logs
- System Health
- Settings

---

# Rule 14 — Acceptance UX Examples

## Correct Fundraising NGO Owner View

The NGO owner opens Fundraising and sees:

- Overview: fundraisers/agency/telecaller performance
- Fundraisers: list/manage fundraisers
- Agencies: list/manage agencies
- Telecallers: list/manage telecallers
- Campaign Assignments: assign campaign/case
- Tracking Links & QR: create/copy/disable links
- Attribution Ledger: review attribution
- Commission Ledger: review payable commission
- Withdrawal Requests: approve/reject
- Payouts: mark manually paid
- Disputes: resolve wrong claims
- Reports: export fundraising reports

The NGO owner should NOT see:

- “My Total Raised”
- “My Donors”
- “My QR”
- “Request Withdrawal”

Those belong to Fundraiser Portal Preview or Fundraiser login.

## Correct Public Growth View

The NGO owner opens Public Growth and sees:

- website status
- pages
- branding
- publish workflow
- domain/SSL
- donation page
- case/campaign pages
- success/failed stories
- templates
- public trust settings
- public growth reports

The NGO owner should NOT see:

- Pro API Access
- Membership Plan Builder
- Volunteer Directory
- Donor Portal as operational tab
- Phase 4 Verification Checklist

---

# Acceptance Checklist

Before output, verify:

- NGO Owner sidebar is shorter and practical
- Fundraiser Dashboard no longer appears as NGO Owner operational tab
- Agency Dashboard no longer appears as NGO Owner operational tab
- Telecaller CRM no longer appears as NGO Owner operational tab
- Role Portal Preview exists under Settings
- Public Growth has max 12 practical tabs
- API Access moved to Settings → Developer / Integrations
- WordPress Plugin moved to Settings → Developer / Integrations
- Membership screens moved to Membership module
- Volunteer/Event screens moved to correct module or preview area
- Phase checklists moved to Settings → QA / Prototype Audit
- Every remaining screen has purpose label
- Complex screens explain why they exist
- Super Admin content is separated from NGO Owner workspace
- No useful functionality is deleted
- No unrelated module is redesigned

---

# Final Instruction

Clean navigation and screen purpose only.

Do not add new features.

Do not repair analytics, cases, reports, membership, donations or receipts in this file.

This MD is only for role-based navigation, screen purpose, and moving confusing screens to the correct place.
