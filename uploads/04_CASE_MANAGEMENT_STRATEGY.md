# 04 — Case Management Strategy and Lifecycle Repair

## Scope
Fix only Case Management.

Do not touch Donations.
Do not touch Campaigns except linked display inside case detail.
Do not touch Membership.
Do not touch Reports except case report buttons opening export modal.

---

## Goal
Case Management must support real NGO owner strategy: active cases, success stories, failed/closed cases, archived cases, filters, donors, donations, monthly donors, analytics and conversion flows.

---

## Required Tabs
Create/repair Case Management tabs:

1. All Cases
2. Active Cases
3. Success Stories
4. Failed / Closed Cases
5. Archived Cases
6. Case Analytics
7. Case Strategy
8. Case Donors
9. Case Updates
10. Case Reports

---

## All Cases Table
Columns:

- Case ID
- Case Name
- Category
- Beneficiary
- Goal Amount
- Raised Amount
- Progress %
- Donors
- Monthly Donors
- Average Donation
- Status
- Public Visibility
- Last Update
- Action

Filters:

- Category
- Status
- Active / Inactive
- Success
- Failed / Closed
- Archived
- Goal Range
- Raised Range
- Date Range
- Verification Status
- Public Visibility

Actions:

- View Case
- Edit Case
- Edit Goal Amount
- Add Update
- Remind Donors
- Convert to Success Story
- Convert to Failed / Closed
- Archive
- View Donors
- View Analytics
- View Audit

---

## Case Detail Drawer/Page
Tabs:

1. Overview
2. Donors
3. Donations
4. Monthly Donors
5. Fundraisers
6. Updates
7. Documents
8. Analytics
9. Strategy
10. Public Page
11. Audit

Show:

- Total raised
- Goal
- Daily average earning
- Highest donation day
- Best donor segment
- Best fundraiser
- Best source
- Donation trend by day
- Donation trend by week
- Category performance comparison
- Donors list
- Donations list
- Monthly donors
- Reminder history
- Public page status

Buttons:

- Edit Case
- Edit Goal Amount
- Add Update
- Upload Document
- Remind Donors
- Send Thank You
- Export Case Report
- Download Donor List
- Convert to Success Story
- Convert to Failed Story
- Archive Case

---

## Success Story Conversion
When clicked:

Open modal with:

- Success Title
- Success Summary
- Final Impact
- Before Story
- After Story
- Final Amount Raised
- Photos
- Video
- Proof Documents
- Thank You Message
- Notify Donors checkbox

On publish:

- create success story entry
- show under Success Stories tab
- link to original case
- show View / Edit / Share / Download Report
- show donor notification queue

Do not only show toast.

---

## Failed / Closed Conversion
When clicked:

Open modal with:

- Closure Reason
- Amount Raised
- Fund Usage Note
- Refund / Reallocation Note
- Public Transparency Note
- Documents
- Notify Donors checkbox

On publish:

- create failed/closed entry
- show under Failed / Closed Cases tab
- link to original case
- show View / Edit / Share / Download Report

---

## Archive Flow
Archive action opens confirmation and moves case to Archived Cases tab.

---

## Case Analytics
Show:

- Category-wise performance
- Source-wise performance
- Day-wise donation trend
- Week-wise donation trend
- Best donation time
- Daily average collection
- Monthly donor conversion
- Repeat donor count
- Case comparison table

---

## Acceptance Checklist
- All 10 tabs exist
- Case filters exist
- Case detail has 11 tabs
- Success conversion creates visible success entry
- Failed conversion creates visible failed entry
- Archive moves to Archived tab
- Case detail shows donors/donations/monthly donors/analytics
- No unrelated module is edited

