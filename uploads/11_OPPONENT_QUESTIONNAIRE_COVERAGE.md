# 11_OPPONENT_QUESTIONNAIRE_COVERAGE.md
# GOVINDANI NGO OS — OPPONENT QUESTIONNAIRE COVERAGE PATCH

## Purpose

This repair file ensures the prototype can survive questions from an angry, skeptical NGO owner, CA, donor, fundraiser, agency, telecaller, competitor, or public reviewer.

Do **not** treat this as a feature dump.

Treat it as a **gap-coverage audit and product repair pass**.

The uploaded opponent questionnaire contains 70 hard questions plus brutal final product gaps. This file converts those into a traceable product requirement map.

---

## Strict Execution Rule

Do not add random new screens everywhere.

Do not create decorative cards.

Do not claim a question is covered because a word appears somewhere.

Every opponent question must be mapped to:

1. Existing screen/location
2. Existing button/action
3. Missing gap, if any
4. Required UI repair
5. Required backend/developer note, if relevant
6. Acceptance status: Covered / Partial / Missing

---

# Required New Screen

Create this screen:

## Settings → Opponent Coverage Matrix

Subtitle:

> Public attack questions, product answers, UI coverage, developer notes, and remaining gaps.

This screen must have these tabs:

1. Trust & Data Security
2. Donation & Receipt Failures
3. CA & Compliance
4. NGO Owner Operations
5. Website & Public Donation
6. Fundraiser / Agency / Telecaller
7. Membership
8. Case Management
9. Donor Portal
10. Billing & Plans
11. Super Admin / SaaS
12. Security & Privacy
13. Operational Reality
14. Public Embarrassment Answers
15. Small Features That Matter
16. Brutal Product Gaps
17. Final 10-Question Module Rule
18. Open Gaps / Repair Queue

---

# Matrix Table Columns

Every tab must use this structure:

- Question ID
- Opponent Question
- Product Answer
- Existing Screen / Location
- Existing Action / Button
- Coverage Status
- UI Repair Needed
- Backend / Developer Note
- Audit / Report Impact
- Owner Role
- Priority
- Action

Coverage Status values:

- Covered
- Partial
- Missing
- Backend Required
- Policy Required
- Legal / CA Review Required

Actions:

- Open Screen
- Add Repair Ticket
- Mark Covered
- View Developer Note
- View Audit Impact

---

# Coverage Requirement By Section

## 1. Trust & Data Security — Q1 to Q5

Must cover:

- Tenant-wise data isolation
- Role-based access
- PAN masking
- Export logs
- Audit logs
- Signed document URLs
- Backup policy
- Data ownership statement
- Staff access / impersonation reason
- Staff Access History
- Cancel Subscription + Export Data
- Void / Cancel / Archive instead of Delete
- Tenant isolation developer checklist

Required screens to link:

- Security & Data Trust
- Staff Access History
- Cancel Subscription + Export Data
- Super Admin Audit & Impersonation
- Platform Security & Access

Must show backend note:

> Every tenant table and API must enforce tenant_id. Frontend filtering is not enough.

---

## 2. Donation & Receipt Failures — Q6 to Q10

Must cover:

- Held Receipts Center
- Donor-side pending receipt message
- Upgrade/credit release coverage
- Webhook delayed payment states
- Duplicate payment detection

Required screens to link:

- Held Receipts Center
- Donation Detail Drawer
- Payment Status / Manual Review
- Duplicate Donor / Duplicate Payment Review
- Receipt Release Modal

Must explicitly show:

> Donation continues even when receipt limit is crossed. Receipt is held, not donation.

---

## 3. CA & Compliance — Q11 to Q15

Must cover:

- CA disclaimer
- Receipt correction version history
- CA role permission limits
- 10BE matching confidence
- 10BE approval before dispatch

Required screens to link:

- Compliance Command Center
- Receipt Correction
- Receipt Version History
- 10BD Preparation
- 10BE Matching
- 10BE Dispatch
- Role Permissions & Protected Records

Mandatory disclaimer:

> Compliance tools assist CA/admin review. Final filing responsibility remains with NGO/CA.

---

## 4. NGO Owner Operations — Q16 to Q20

Must cover:

- Excel vs NGO OS comparison
- Import wizard
- Messy Excel cleanup errors
- Data Quality Score
- Guided onboarding
- Assisted setup request
- Resume Setup card

Required screens to link:

- Onboarding Checklist
- Data Import / Migration Desk
- Data Quality Score
- Assisted Setup Request
- NGO Owner Action Center

---

## 5. Website & Public Donation — Q21 to Q25

Must cover:

- Starter website customization limits
- Website preview
- Domain setup
- Gateway incomplete public donation state
- Success/failure story visibility

Required screens to link:

- Website Pages CMS
- Branding & Theme
- Domain & SSL Setup
- Public Donation Page
- Case Success Story Engine
- Failure / Closed Story Engine

Must show public trust language:

> Donation goes directly to NGO account. Govindani does not hold donation funds.

---

## 6. Fundraiser / Agency / Telecaller — Q26 to Q30

Must cover:

- Attribution snapshot at donation time
- Attribution policy
- Masked donor view for fundraiser
- Telecaller export disabled
- Disabled telecaller reassignment modal

Required screens to link:

- Attribution Ledger
- Attribution Policy
- Fundraiser Dashboard
- Telecaller CRM
- Role Permissions & Masking
- Agency Telecaller Management

Must show:

> Attribution is frozen at donation time.

---

## 7. Membership — Q31 to Q34

Must cover:

- Member profile connected with donor profile
- Free/paid/annual/lifetime/corporate plans
- Certificate/card generation
- QR verification
- Renewal workflow

Required screens to link:

- All Members
- Membership Plan Builder
- Membership Form Builder
- Membership Certificates & Cards
- Membership Renewal Engine
- Member Portal

---

## 8. Case Management — Q35 to Q39

Must cover:

- Starter active case limit
- Optional public goal toggle
- Notify donors after success
- Failed story public visibility
- Case updates with text/images/PDF/doctor reports/video URLs

Required screens to link:

- Case Management
- Case Detail
- Case Public Page Builder
- Case Updates & Documents
- Success Story Engine
- Failure / Closed Story Engine
- Case Ordering & Visibility

Must show:

> Starter plan allows only 5 active public cases. Draft/inactive/archived cases can still exist.

---

## 9. Donor Portal — Q40 to Q43

Must cover:

- Public case trust section
- OTP donor portal
- Old receipt download
- 10BE download
- Annual statement
- PAN/address update
- Communication preferences

Required screens to link:

- Public Donation Page
- Donor Public Portal
- Case Public Page Builder
- Missing PAN / Address Recovery
- Communication Preferences

---

## 10. Billing & Plans — Q44 to Q47

Must cover:

- Upgrade explanation modal
- No double charge for generated receipts
- Super Admin credit adjustment
- Downgrade eligibility checklist

Required screens to link:

- Billing & Plans
- Held Receipts Center
- Buy Credits Modal
- Upgrade Plan Modal
- Credit Wallet & Waiver Control
- Subscription & Plan Intelligence

Mandatory billing note:

> One receipt charge covers generation, send, and future download for the same donation.

---

## 11. Super Admin / SaaS — Q48 to Q51

Must cover:

- Churn dashboard
- Revenue forecast
- Feature profitability
- NGO success dashboard / account manager desk

Required screens to link:

- Platform Intelligence Center
- Churn Risk Engine
- MRR / ARR Dashboard
- Feature Profitability
- Account Manager Success Desk
- NGO Health Score

---

## 12. Security & Privacy — Q52 to Q55

Must cover:

- PAN encryption at rest
- PAN masking by default
- Export reason modal
- Export expiry
- Signed non-guessable URLs

Required screens to link:

- Security & Data Trust
- Export Reason Modal
- Export History Report
- Platform Security & Access
- Developer Security Notes

Backend notes required:

- Encrypt PAN at rest.
- Use signed URLs for receipts/certificates.
- Export files must expire.

---

## 13. Operational Reality — Q56 to Q60

Must cover:

- Audit trail old/new value
- Duplicate donor warning
- Cash donation warning
- Offline donation approval
- Backdate donation permission

Required screens to link:

- Audit Drawer
- Duplicate Donor Review
- Manual Donation
- Offline Donation Approval
- Role Permissions

Required permission:

> BACKDATE_DONATION_CREATE

---

## 14. Public Embarrassment Answers — Q61 to Q65

Must cover:

- Not replacing CA
- Not collecting donation money
- Review state for compliance outputs
- WordPress plugin
- API access in Pro

Required screens to link:

- Compliance Disclaimer
- Public Trust & Transparency
- WordPress Plugin / Shortcodes
- Developer / API Access
- Pro Plan Lock State

Do not market as:

> CA replacement

Do show:

> Govindani does not collect or settle donation money. NGO connects its own gateway.

---

## 15. Small Features That Matter — Q66 to Q70

Must cover:

- Internal notes everywhere
- Owner assignment for campaign/case/fundraising/compliance
- Today’s Action Center
- Donor Engagement Score
- Growth Recommendation Engine

Required screens to link:

- Donor Detail
- Case Detail
- Campaign Detail
- Today’s Action Center
- Donor Engagement Score
- Growth Recommendations

---

# Brutal Product Gaps Coverage

Create a tab:

## Brutal Product Gaps

Rows:

1. Failure states coverage
2. Trust language coverage
3. Super Admin SaaS command coverage
4. NGO Owner action-first dashboard coverage
5. Donor public page credibility coverage

For each row show:

- Current status
- Missing examples
- Required repair ticket
- Priority
- Owner

---

# Final 10-Question Module Rule

Create a visible tab:

## Final 10-Question Module Rule

Every module must answer:

1. What happens if it succeeds?
2. What happens if it fails?
3. Who can see it?
4. Who can edit it?
5. Who approves it?
6. What gets audited?
7. What notification is sent?
8. What report is affected?
9. What plan unlocks it?
10. What happens when limit is crossed?

Create table:

- Module
- Success State
- Failure State
- View Role
- Edit Role
- Approval Role
- Audit Event
- Notification
- Report Impact
- Plan Rule
- Limit Crossed Behavior
- Status

Modules to include:

- Donors
- Donations
- Receipts
- Held Receipts
- Cases
- Campaigns
- Membership
- Volunteers
- Events
- Fundraisers
- Agencies
- Telecallers
- Reports
- Website CMS
- Public Donation Page
- Compliance
- Billing
- Super Admin

---

# Open Gaps / Repair Queue

Create tab:

## Open Gaps / Repair Queue

Every Missing or Partial row from the opponent matrix must generate a repair queue item.

Table columns:

- Gap ID
- Source Question ID
- Gap Title
- Module
- Severity
- Required Fix
- Suggested MD Repair File
- Owner
- Status

Suggested MD repair file examples:

- 01_HELD_RECEIPTS_WORKFLOW.md
- 02_DONATION_DETAIL_DRAWER.md
- 03_DONOR_LIST_BULK_ACTIONS.md
- 04_CASE_MANAGEMENT_STRATEGY.md
- 05_CAMPAIGN_DETAIL_FESTIVAL_WIZARD.md
- 06_MEMBERSHIP_ERP_REPAIR.md
- 07_REPORTS_CA_EXPORTS_BULK_DOWNLOAD.md
- 08_BUTTON_REGISTRY_QA.md
- 09_ROLE_JOURNEY_QA.md
- 10_DEVELOPER_HANDOVER_READINESS.md

---

# Acceptance Checklist

Before output, verify:

- Opponent Coverage Matrix exists
- All 70 questions are represented
- Each question has product answer
- Each question has screen/location mapping
- Each question has status: Covered / Partial / Missing
- Trust/data/security questions are mapped
- Donation/receipt failure questions are mapped
- CA/compliance questions are mapped
- Website/public donation questions are mapped
- Fundraiser/agency/telecaller questions are mapped
- Membership questions are mapped
- Case questions are mapped
- Donor portal questions are mapped
- Billing questions are mapped
- Super Admin SaaS questions are mapped
- Security/privacy questions are mapped
- Operational reality questions are mapped
- Public embarrassment answers are mapped
- Brutal product gaps tab exists
- Final 10-question module rule exists
- Open Gaps / Repair Queue exists
- Missing/Partial items generate repair tickets
- No unrelated modules were redesigned

---

# Final Instruction

Apply this file only after the current workflow repair sequence is stable.

This file is not a UI feature expansion. It is an opponent-proof coverage audit layer.

Do not use it to add random screens.

Use it to expose gaps, map answers, and generate repair tickets.
