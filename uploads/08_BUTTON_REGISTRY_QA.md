# 08 — Button Registry and Button Failure QA

## Scope
Create QA screens only. Do not fix feature screens unless tiny wiring is required.

---

## Goal
Give NGO owner and developer a clear map of working/broken buttons.

---

## Create Settings -> Button Registry
Columns:

- Button Label
- Screen / Module
- Role
- Expected Action
- Actual Action
- Status
- Fix Applied
- Notes

Statuses:

- Working
- Fixed
- Opens Modal
- Opens Drawer
- Navigates
- Applies Filter
- Shows Toast
- Permission Blocked
- Plan Locked
- Coming Soon
- Broken
- Duplicate
- Remove Candidate

---

## Create Settings -> Button Failure List
Columns:

- Button
- Screen
- Expected Result
- Actual Result
- Status
- Fix Needed

Statuses:

- Fixed
- Broken
- Needs Backend
- Plan Locked
- Permission Locked
- Coming Soon

Do not claim zero broken buttons unless true.

---

## Minimum Coverage
Include at least 100 button/action tests across:

- Home
- Donors
- Donations
- Held Receipts
- Donation Detail
- Case Management
- Campaigns
- Fundraising
- Public Growth
- Membership
- Reports
- Billing
- Settings
- Super Admin

---

## Acceptance Checklist
- Button Registry exists
- Button Failure List exists
- At least 100 actions listed
- Broken items are honestly marked
- No unrelated design changes

