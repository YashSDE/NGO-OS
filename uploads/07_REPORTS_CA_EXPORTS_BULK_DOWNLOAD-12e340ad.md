# 07 — Reports, CA Exports, Bulk PDF/ZIP, Sample Imports Repair

## Scope
Fix only Reports module and Import/Export report flows.

Do not touch Donations except report links.
Do not touch Cases except report links.
Do not touch Membership except report links.

---

## Goal
Reports must become CA-grade and operational. NGO owner should download Excel, CSV, PDF, bulk PDFs, ZIPs and import samples.

---

## Required Reports Tabs
Create/repair Reports module tabs:

1. Donation Reports
2. Receipt Reports
3. 80G Reports
4. 10BD Reports
5. 10BE Reports
6. Donor Reports
7. Case Reports
8. Campaign Reports
9. Fundraiser Reports
10. Membership Reports
11. Volunteer Reports
12. Event Reports
13. Compliance Reports
14. Financial Reports
15. Audit Reports
16. Import / Export Reports
17. Bulk PDF Download Center

---

## Every Report Card Must Show
- Report Purpose
- Who Usually Needs It
- Important Columns
- Filters
- Date Range
- Column Preview
- Export Excel
- Export CSV
- Export PDF
- Schedule Report
- Email Report
- Save Report Template

Export buttons open export reason modal.

---

## Required 55 Reports
Show these reports clearly:

1. Donation Register
2. Donor Master Report
3. Receipt Register
4. One-Time Donation Receipt Report
5. Recurring Donation Receipt Report
6. Annual Donation Receipt Report
7. Financial Year Donation Statement
8. Last 2 Financial Years Donation Statement
9. PAN Missing Report
10. Address Missing Report
11. 80G Eligible Donation Report
12. 80G Not Eligible Donation Report
13. Cash Donation Above Rs. 2,000 Report
14. Bank Transfer Donation Report
15. Cheque Donation Report
16. Cheque Bounce Report
17. UPI Donation Report
18. Gateway Donation Report
19. Offline Donation Approval Report
20. Refund Report
21. Chargeback Report
22. Receipt Correction Report
23. Void Receipt Report
24. Held Receipt Report
25. Released Receipt Report
26. 10BD Validation Report
27. 10BD Draft Batch Report
28. 10BD Final Batch Report
29. 10BD Error Report
30. 10BE Import Report
31. 10BE Matching Report
32. 10BE Dispatch Report
33. Donor Communication Report
34. Case-wise Donation Report
35. Campaign-wise Donation Report
36. Fundraiser Attribution Report
37. Commission Ledger Report
38. Payout Report
39. TDS Deduction Report
40. Membership Register
41. Membership Payment Report
42. Membership Renewal Report
43. Membership Certificate Report
44. Volunteer Register
45. Volunteer Hours Report
46. Event Attendance Report
47. Event Certificate Report
48. Audit Trail Report
49. Export History Report
50. Import Error Report
51. GST Invoice Report
52. Subscription Billing Report
53. Credit Wallet Report
54. Donor Consent Report
55. Data Quality Report

---

## Bulk PDF Download Center
Supported document types:

- Donation Receipts
- Annual Receipts
- Yearly Donation Statements
- 10BE Certificates
- Membership Certificates
- Membership ID Cards
- Volunteer Certificates
- Event Certificates
- Case Donor Reports
- Campaign Donor Reports

Filters:

- Date Range
- Financial Year
- Donor
- Member
- Volunteer
- Campaign
- Case
- Receipt Status
- Certificate Status
- Payment Mode

Output options:

1. Single merged PDF
2. ZIP file with separate PDFs
3. ZIP with folder by donor/member/campaign/case
4. Excel index file included

Button:

- Generate Bulk Download

Show processing state:

`Bulk file is being prepared. Large exports may take time. Download link will expire based on system policy.`

---

## Sample Import Downloads
In Import / Export Reports tab, create Sample Templates section.

Buttons:

- Download Donor Import Sample Excel
- Download Donor Import Sample CSV
- Download Donation Import Sample Excel
- Download Donation Import Sample CSV
- Download Member Import Sample Excel
- Download Member Import Sample CSV
- Download Volunteer Import Sample Excel
- Download Volunteer Import Sample CSV
- Download Case Import Sample Excel
- Download Case Import Sample CSV
- Download Campaign Import Sample Excel
- Download Campaign Import Sample CSV
- Download Receipt Import Sample Excel
- Download Receipt Import Sample CSV

Each download button shows toast:

`Sample file download started.`

Upload flow buttons:

- Upload Completed File
- Validate Import
- View Import Errors
- Download Error File

Behaviors:

- Upload Completed File opens upload modal
- Validate Import shows validation summary
- View Import Errors opens error drawer/table
- Download Error File shows download toast

---

## Acceptance Checklist
- Reports module exists
- 17 tabs exist
- 55 reports visible
- Report purpose/CA usage/columns visible
- Excel/CSV/PDF buttons exist
- Export reason modal exists
- Bulk PDF Download Center exists
- Single merged PDF option exists
- ZIP separate PDFs option exists
- Excel index file option exists
- Sample Excel downloads exist
- Sample CSV downloads exist
- Upload/validate/import error flow exists
- No unrelated module is edited

