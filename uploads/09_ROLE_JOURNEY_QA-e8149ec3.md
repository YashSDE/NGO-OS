# 09 — Role Journey QA

## Scope
Create role journey QA screens only.

---

## Create Settings -> Role Journey Tester
Roles:

- NGO Owner
- Operations Manager
- Accounts Manager
- Compliance Officer
- CA
- Fundraising Manager
- Fundraiser
- Agency Owner
- Telecaller
- Volunteer
- Donor
- Super Admin
- Billing Admin
- Support Admin
- Account Manager

For each role show:

- Login destination
- Allowed modules
- Blocked modules
- Primary tasks
- Most important CTA
- Test status

Statuses:

- Clean
- Needs Fix
- Too Many Menus
- Missing CTA
- Wrong Access
- Broken Flow

---

## Create Settings -> NGO Owner Scenario Tests
Scenarios:

1. View held receipts and release selected receipts
2. View donation detail and correct receipt
3. Convert case to success story and find it in success list
4. Convert case to failed story and find it in failed list
5. Filter cases by category/status/success/failure/archive
6. Open campaign detail and view donors/donations/fundraisers
7. Create festival campaign with suggested strategy
8. View all donors with pagination
9. Send bulk donor message
10. Create membership form with plan selection
11. View all members
12. Download bulk receipts ZIP
13. Download CA report Excel/PDF/CSV
14. Download import sample and upload completed file
15. Use API key from Settings, not Public Growth

Each scenario must show:

- Steps
- Expected Screen
- Required Button
- Current Status
- Fix Applied

---

## Acceptance Checklist
- Role Journey Tester exists
- NGO Owner Scenario Tests exists
- Statuses are honest
- No unrelated module edits

