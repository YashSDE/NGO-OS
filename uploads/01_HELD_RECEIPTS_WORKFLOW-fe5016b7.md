# 01 — Held Receipts Workflow Repair

## Scope
Fix only the existing Held Receipts Center.

Do not touch Donation Detail.
Do not touch Fundraising.
Do not touch Case Management.
Do not touch Membership.
Do not touch Reports.
Do not move the Held Receipts Center yet.

The current Held Receipts Center is under Billing & Plans. Keep it there for now.

---

## Goal
The NGO owner must be able to see held receipts, select some of them, calculate payable release amount, buy credits or release selected receipts without being forced to upgrade.

---

## Required Existing Route Behavior
The Home / Action Center button `View Held Receipts` must route directly to the existing Held Receipts Center and show the held receipt list.

It must not open only the upgrade screen.

---

## Add Per-Row Selection
Add checkbox selection to each held receipt row.

Add a header checkbox for selecting all visible rows.

---

## Add Live Selection Summary
Add a top card or sticky summary bar with:

- Receipts Selected
- Cost per Receipt
- Subtotal
- Minimum Billing
- Available Credits
- Net Payable

Rules:

- Cost per receipt: Rs. 0.50
- Minimum billing amount: Rs. 10
- If subtotal is less than Rs. 10, net payable must show Rs. 10
- If subtotal is more than Rs. 10, net payable must show actual subtotal minus available credits

Example 1:

Selected receipts: 5  
Cost per receipt: Rs. 0.50  
Subtotal: Rs. 2.50  
Minimum billing: Rs. 10  
Available credits: Rs. 0  
Net payable: Rs. 10

Example 2:

Selected receipts: 50  
Cost per receipt: Rs. 0.50  
Subtotal: Rs. 25  
Minimum billing: Rs. 10  
Available credits: Rs. 0  
Net payable: Rs. 25

---

## Keep Existing Quick Actions
Keep and wire these actions:

- Select Oldest 50
- Select Oldest 100
- Release All Eligible
- Buy Credits
- Upgrade Plan
- Export Held Receipt List

When `Select Oldest 50` is clicked:

- select 50 oldest held receipts in prototype state
- update Receipts Selected counter
- update cost calculation
- show toast: `Oldest 50 held receipts selected.`

When `Select Oldest 100` is clicked:

- select 100 oldest held receipts in prototype state
- update Receipts Selected counter
- update cost calculation
- show toast: `Oldest 100 held receipts selected.`

---

## Release Selected Modal
Add or repair `Release Selected` button.

It must open modal:

Title: `Release Selected Held Receipts`

Show:

- Selected Receipts
- Total Donors
- Total Donation Value
- Cost per Receipt
- Subtotal
- Minimum Billing Rs. 10
- Available Credits
- Net Payable
- Release Method
- Notify donors after release checkbox

Release Method options:

- Use available credits
- Buy credits and release
- Upgrade plan and release
- Save as pending release

Buttons:

- Confirm Release
- Buy Credits
- Upgrade Plan
- Cancel

---

## Confirm Release Behavior
When `Confirm Release` is clicked:

- show toast: `Selected held receipts released. Donor notification queue created.`
- update selected rows to `Released / Sent`
- show notification queue card:
  - Receipts released
  - Email queued
  - WhatsApp queued
  - Failed notifications
  - Retry failed
- add visible audit note:
  - Action: Held receipts released
  - Performed by: NGO Owner
  - Receipt count
  - Amount charged
  - Date/time

---

## Buy Credits Modal
When `Buy Credits` is clicked, open modal:

Title: `Buy Receipt Credits`

Fields:

- Credit pack
- Custom amount
- Payment method
- GST invoice details
- Net payable
- Apply credits after payment checkbox

Buttons:

- Pay & Add Credits
- Cancel

After `Pay & Add Credits`, show toast:

`Receipt credits added. You can now release held receipts.`

---

## Upgrade Plan Modal
When `Upgrade Plan` is clicked, open plan comparison modal.

Show:

- Current plan
- Current receipt limit
- Used receipts
- Held receipts
- Suggested plan
- New receipt limit
- Estimated monthly cost

Buttons:

- Upgrade Now
- Talk to Support
- Cancel

Upgrade must remain optional.

---

## Export Held Receipt List
When `Export Held Receipt List` is clicked, open export reason modal.

Fields:

- Export format: Excel / CSV / PDF
- Reason for export
- Include donor contact
- Include audit summary

Button:

- Export

Toast:

`Held receipt export started. Download link will expire based on system policy.`

---

## Acceptance Checklist
- View Held Receipts opens held receipt list
- User can manually select individual rows
- User can see live selected count
- User can see live payable amount
- Minimum Rs. 10 billing rule is visible
- Select Oldest 50 works
- Select Oldest 100 works
- Release Selected opens modal
- Confirm Release updates rows visually
- Buy Credits opens modal
- Upgrade Plan opens modal but does not block list
- Export opens reason modal
- No unrelated module is edited

