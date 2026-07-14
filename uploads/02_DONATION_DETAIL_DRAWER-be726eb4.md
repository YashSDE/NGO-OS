# 02 — Donation Detail Drawer Repair

## Scope
Fix only Donation Detail drawer/modal.

Do not touch Held Receipts.
Do not touch Case Management.
Do not touch Campaigns.
Do not touch Membership.
Do not touch Reports.

---

## Current Problem
Donation Detail is overcrowded and broken. Buttons such as Correct Receipt, Void Receipt, Mark Refund, View Audit and View Donor Profile are visually disturbed or unclear.

---

## Goal
Clicking any donation row must open a clean, tabbed Donation Detail drawer.

---

## Drawer Structure
Use tabs:

1. Summary
2. Donor
3. Payment
4. Receipt
5. Case / Campaign
6. Communication
7. Refund / Reversal
8. Audit

No text should overflow outside the drawer.

---

## Top Summary
Always visible at top:

- Donation ID
- Donor Name
- Amount
- Payment Mode
- Payment Status
- Donation Status
- Receipt Status
- Compliance Status
- Date

---

## Primary Buttons
Show only these primary buttons in clean layout:

- View Donor Profile
- Download Receipt
- Receipt & Compliance Actions

Inside `Receipt & Compliance Actions`, show grouped actions:

- Generate Receipt
- Send Receipt
- Correct Receipt
- Void Receipt
- Mark Refund
- View Audit

This prevents footer overflow.

---

## Button Behaviors

### View Donor Profile
Navigate to donor profile drawer/page.

### Download Receipt
Open receipt preview/download drawer or toast:
`Receipt download started.`

### Generate Receipt
Open confirmation modal:
- Donation ID
- Donor
- Amount
- Receipt Type
- Generate button

### Send Receipt
Open send modal:
- Email
- WhatsApp
- SMS
- Message preview
- Send button

### Correct Receipt
Open correction modal:
- Correction Type
- Current Value
- New Value
- Reason
- Notify Donor checkbox
- Submit Correction button

### Void Receipt
Open void modal:
- Void Reason
- Linked Donation Action
- Notify Donor checkbox
- Internal Notes
- Confirm Void button

### Mark Refund
Open refund modal:
- Refund Type
- Refund Amount
- Reason
- Gateway Reference
- Impact on Receipt
- Impact on Compliance
- Submit Refund button

### View Audit
Open audit drawer with:
- Action
- Performed By
- Role
- Reason
- Date/time
- IP/device

---

## Detail Tab Content

### Summary
Show donation summary and current state.

### Donor
Show donor details, masked PAN, contact, donor segment, profile link.

### Payment
Show payment mode, gateway/reference, bank settlement, reconciliation status.

### Receipt
Show receipt number, receipt status, sent history, correction history, void history.

### Case / Campaign
Show linked case, linked campaign, attribution source, fundraiser/agency/telecaller if applicable.

### Communication
Show email/WhatsApp/SMS receipt and donor messages.

### Refund / Reversal
Show refund history, chargeback status, reversal notes.

### Audit
Show audit table.

---

## Acceptance Checklist
- Donation row opens clean drawer
- Drawer has all 8 tabs
- Case / Campaign tab is present
- No footer overflow
- View Donor Profile works
- Download Receipt works
- Correct Receipt opens modal
- Void Receipt opens modal
- Mark Refund opens modal
- View Audit opens drawer
- No unrelated module is edited

