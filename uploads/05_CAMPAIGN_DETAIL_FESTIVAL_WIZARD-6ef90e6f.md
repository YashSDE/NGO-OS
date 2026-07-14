# 05 — Campaign Detail and Festival Campaign Wizard Repair

## Scope
Fix only Campaigns module.

Do not touch Cases except linked case display.
Do not touch Donations.
Do not touch Membership.
Do not touch Reports except campaign export modal.

---

## Goal
Campaigns must be strategic and actionable, especially festival campaigns.

---

## Required Campaign Tabs
Create/repair:

1. All Campaigns
2. Active
3. Festival Campaigns
4. Underperforming
5. Completed
6. Paused
7. Archived
8. Campaign Analytics

---

## Filters
Add filters:

- Campaign Type
- Festival
- Status
- Goal Range
- Raised Range
- Date Range
- Fundraiser
- Case Linked
- Performance Level

---

## Create Campaign Wizard
`Create Campaign` opens wizard.

### Step 1: Campaign Type
Options:

- Festival Campaign
- Medical Campaign
- Education Campaign
- Emergency Campaign
- Animal Welfare Campaign
- Temple Campaign
- Community Campaign
- Disaster Relief Campaign
- Livelihood Campaign
- Membership Campaign
- Custom Campaign

### If Festival Campaign is selected
Show:

- Festival Name
- Festival Date
- Suggested Content Theme
- Suggested Donation Amounts
- Suggested CTA
- Suggested Reminder Schedule
- Suggested WhatsApp Message
- Suggested Email Subject
- Suggested Image / Video Ideas

---

## Campaign Detail Drawer/Page
Tabs:

1. Overview
2. Donors
3. Donations
4. Invited Donors
5. Fundraisers
6. Agency / Telecaller
7. Conversion Funnel
8. Daily Performance
9. Strategy Notes
10. Public Page
11. Audit

Show:

- Total raised
- Goal
- Progress
- Donor count
- Invited donors
- Conversion rate
- Best day/time
- Best donor segment
- Top fundraiser
- Top source
- Daily earning
- Average donation
- Repeat donors
- Monthly donors

Buttons:

- Edit Campaign
- Invite Donors
- Remind Donors
- Assign Fundraiser
- Create Tracking Link
- Export Campaign Report
- Download Donor List
- Pause Campaign
- Complete Campaign
- Archive Campaign

---

## Underperforming Card Behavior
Clicking underperforming campaign card applies filters:

- Progress below 40%
- Midpoint crossed

---

## Acceptance Checklist
- Campaign tabs exist
- Filters exist
- Create Campaign opens wizard
- Festival campaign fields exist
- Campaign detail has all tabs
- Campaign detail shows donors/donations/fundraisers/invited donors
- Underperforming card opens filtered list
- No unrelated module is edited

