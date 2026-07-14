# 06 — Membership ERP Repair

## Scope
Fix only Membership module.

Do not touch Donations.
Do not touch Cases.
Do not touch Campaigns.
Do not touch Reports except membership report buttons.

---

## Goal
Membership must become real ERP, not just placeholder cards.

---

## Required Tabs
Create/repair Membership tabs:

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

---

## All Members Table
Columns:

- Member ID
- Name
- Mobile
- Email
- Plan
- Membership Status
- Payment Status
- Certificate Status
- Card Status
- Renewal Date
- Action

Filters:

- Plan
- Status
- Payment Status
- Certificate Status
- Renewal Due
- City
- Date Joined

Pagination:

- 10 / 25 / 50 / 100 rows
- Previous
- Next
- Page count
- Total count

Row actions:

- View Member
- Edit Member
- Send Message
- Download Certificate
- Download ID Card
- Mark Renewed
- View Audit

Bulk actions:

- Send Message
- Export Members
- Download Certificates ZIP
- Download ID Cards ZIP
- Send Renewal Reminder
- Change Plan

---

## Form Builder
Must support:

- field builder
- drag/reorder fields
- required/optional toggle
- plan selection field
- payment field
- document upload
- consent checkbox
- preview public form
- publish form

---

## Become Member Preview
Show realistic public form:

- selected plan
- benefits
- fee
- member details
- document upload
- payment option
- consent
- submit application

Remove weak placeholder preview.

---

## Membership Reports
Include:

- Membership Register
- Membership Payment Report
- Membership Renewal Report
- Membership Certificate Report
- Membership Plan Performance Report

---

## Acceptance Checklist
- All Members exists
- Pagination exists
- Bulk actions exist
- Form Builder has plan selection
- Public preview is realistic
- Certificates and ID card bulk download exist
- Membership reports exist
- No unrelated module is edited

