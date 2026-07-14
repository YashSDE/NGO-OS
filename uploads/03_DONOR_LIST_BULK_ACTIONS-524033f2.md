# 03 — Donor View All, Pagination and Bulk Actions Repair

## Scope
Fix only Donors module and donor dashboard card routing.

Do not touch Donation Detail.
Do not touch Cases.
Do not touch Campaigns.
Do not touch Membership.
Do not touch Reports.

---

## Goal
NGO owner must be able to click donor counts/cards and reach a full donor list with pagination, filters and bulk actions.

---

## Required Button
Add `View All Donors` wherever donor count/card appears.

Clicking it opens:

Donors -> All Donors

---

## All Donors Page
Table columns:

- Donor ID
- Donor Name
- Mobile
- Email
- Total Donated
- Last Donation Date
- Donation Count
- PAN Status
- Address Status
- Receipt Status
- Donor Segment
- Action

---

## Filters
Add filters:

- Date Range
- Donor Segment
- PAN Status
- Address Status
- Receipt Status
- Donation Amount Range
- Last Donation Date
- Campaign / Case
- Payment Mode

Search fields:

- Name
- Mobile
- Email
- Donor ID

---

## Pagination
Add:

- 10 / 25 / 50 / 100 rows per page
- Previous
- Next
- Page number
- Total count

---

## Bulk Actions
Add bulk select and actions:

- Bulk Message
- Bulk Export
- Bulk PAN Request
- Bulk Address Request
- Bulk Annual Receipt Download
- Bulk Donor Statement Download

Behaviors:

- Bulk Message opens communication composer
- Bulk Export opens export reason modal
- Bulk PAN Request opens send confirmation
- Bulk Address Request opens send confirmation
- Bulk Annual Receipt Download opens bulk receipt download modal
- Bulk Donor Statement Download opens download modal

---

## Row Actions
Each row must have:

- View Profile
- Message
- Request PAN
- Request Address
- Download Statement
- View Donations
- View Audit

---

## Acceptance Checklist
- View All Donors button exists
- Donor list opens correctly
- Filters visible
- Pagination visible
- Bulk select visible
- Bulk Message works
- Bulk Export works
- Bulk Annual Receipt Download works
- Row actions open correct modal/drawer
- No unrelated module is edited

