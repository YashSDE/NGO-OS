# 12_ANALYTICS_PRACTICAL_NGO_OWNER_INSIGHTS.md
# GOVINDANI NGO OS — PRACTICAL NGO OWNER ANALYTICS INSIGHTS

## Goal

Fix the Analytics screen so it gives practical, action-based insights for NGO owners.

Current issue: the Analytics page feels generic and not useful enough. It must become a daily decision dashboard for NGO owners.

Do not redesign the whole app. Do not add random AI cards. Do not touch unrelated modules.

Only improve:

**Analytics → NGO Owner Insights**

The screen must help an NGO owner answer:

- Which donors should I call today?
- Which cases need urgent updates?
- Which campaigns are underperforming?
- Which donors may become monthly donors?
- Which donors are likely to lapse?
- Which receipts/compliance issues are hurting trust?
- Which fundraising source is working best?
- Which donor segment should be targeted next?
- Which case/category performs best?
- What action should I take today?

---

# Required Layout

Create Analytics screen with these tabs:

1. Action Insights
2. Donor Insights
3. Donation Insights
4. Case Insights
5. Campaign Insights
6. Fundraising Insights
7. Compliance & Receipt Insights
8. Membership Insights
9. Public Page Insights
10. Saved Insight Filters

Every insight must show:

- What happened?
- Why it matters
- Evidence/data
- Suggested action
- CTA button

---

# Minimum 20 Practical NGO Owner Insights

## 1. High-Value Donors Not Contacted Recently

Purpose: show donors who donated high amounts but were not contacted recently.

Fields:

- Donor name
- Total donated
- Last donation date
- Last contact date
- Suggested action

CTA:

- Send Thank You
- Call Donor
- Add Follow-up

Why useful: high-value donors need relationship management.

---

## 2. Donors Likely to Donate Again

Purpose: predict repeat donor opportunity based on past donation pattern.

Fields:

- Donor
- Last donation
- Donation frequency
- Favorite campaign/case category
- Suggested ask amount

CTA:

- Send Personalized Appeal
- Add to Campaign

---

## 3. Monthly Donor Conversion Opportunity

Purpose: find donors who donate multiple times and can be converted to monthly donors.

Fields:

- Donor
- Donation count
- Average donation
- Last 6-month pattern
- Suggested monthly amount

CTA:

- Send Monthly Giving Invite

---

## 4. Lapsed Donors

Purpose: find donors who gave before but have stopped.

Fields:

- Donor
- Last donation date
- Past total
- Preferred cause
- Lapse duration

CTA:

- Start Win-back Campaign
- Send Update

---

## 5. Donors Waiting for Receipts

Purpose: show donors whose receipts are held or pending.

Fields:

- Donor
- Donation amount
- Receipt status
- Waiting days
- Hold reason

CTA:

- Release Receipt
- Buy Credits
- Send Processing Message

---

## 6. Missing PAN / Address Donors

Purpose: show compliance-blocked donors.

Fields:

- Donor
- Missing field
- Donation amount
- 80G impact
- Last request sent

CTA:

- Send PAN Request
- Send Address Request

---

## 7. Cases Needing Updates

Purpose: find active cases with no update for more than 14 days.

Fields:

- Case
- Last update date
- Donors linked
- Amount raised
- Risk level

CTA:

- Add Case Update
- Notify Donors

---

## 8. Underperforming Cases

Logic:

- Less than 40% goal reached
- More than 50% time passed

Fields:

- Case
- Goal
- Raised
- Progress %
- Days left
- Suggested action

CTA:

- Remind Donors
- Assign Fundraiser
- Boost Campaign

---

## 9. Fastest Growing Cases

Fields:

- Case
- Raised last 7 days
- New donors
- Growth %
- Best source

CTA:

- Feature on Homepage
- Send More Traffic

---

## 10. Best Performing Case Categories

Categories:

- Medical
- Education
- Animal Welfare
- Emergency Relief
- Temple Project
- Community
- Disaster Relief
- Livelihood

Fields:

- Category
- Total raised
- Donor count
- Average donation
- Conversion rate

CTA:

- Create Similar Case
- View Category Report

---

## 11. Campaigns Underperforming

Fields:

- Campaign
- Goal
- Raised
- Progress
- Midpoint status
- Donor count

CTA:

- Edit Campaign
- Invite Donors
- Assign Fundraiser
- Send Reminder

---

## 12. Festival Campaign Opportunity

Fields:

- Festival
- Date
- Suggested campaign theme
- Suggested donation amounts
- Suggested CTA
- Suggested reminder schedule
- Suggested WhatsApp message
- Suggested email subject

CTA:

- Create Festival Campaign

Examples:

- Diwali Annadaan
- Guru Purnima Seva
- Navratri Gau Seva
- Makar Sankranti Blanket Drive

---

## 13. Best Donation Day and Time

Fields:

- Best day
- Best time slot
- Total donations
- Conversion rate
- Suggested send time

CTA:

- Schedule Campaign Message

---

## 14. Donation Source Performance

Sources:

- Website
- WhatsApp
- Facebook
- Instagram
- Fundraiser link
- QR
- Telecaller
- Direct

Fields:

- Source
- Donations
- Amount raised
- Conversion rate
- Average donation

CTA:

- Invest More
- View Source Report

---

## 15. Fundraiser Performance Alert

Fields:

- Fundraiser
- Assigned campaigns
- Links shared
- Donations received
- Amount raised
- Conversion rate

CTA:

- View Fundraiser
- Assign Better Case
- Pause Link
- Send Coaching Message

---

## 16. Donors Who Open Updates But Don’t Donate

Fields:

- Donor
- Updates opened
- Last donation
- Favorite case/category
- Suggested ask

CTA:

- Send Personal Appeal

---

## 17. Public Page Drop-off Insight

Fields:

- Page
- Views
- Donate clicks
- Donations completed
- Drop-off %
- Possible reason

CTA:

- Improve Story
- Add Trust Proof
- Add Update
- Test Donation Button

---

## 18. Trust Score Issues

Checks:

- NGO registration missing
- 80G details missing
- No recent updates
- No success stories
- No documents
- Gateway not connected
- Contact details missing

CTA:

- Fix Trust Profile
- Add Documents
- Publish Update

---

## 19. Membership Conversion Opportunity

Fields:

- Donor
- Total donated
- Engagement score
- Suggested membership plan
- Reason

CTA:

- Invite as Member

---

## 20. Today’s Priority Actions

Action queue examples:

- Release 50 oldest held receipts
- Send PAN request to 38 donors
- Add update to 4 active cases
- Call 5 high-value donors
- Create upcoming festival campaign
- Remind donors for underperforming campaign
- Publish one success story
- Fix gateway webhook warning

CTA:

- Start Action
- Assign to Staff
- Mark Done

---

# Optional Additional Insights

Add these if possible:

## 21. Donor Segment Revenue Mix
## 22. Receipt Delay Risk
## 23. Case Story Quality Warning
## 24. Donor Upgrade To Major Donor
## 25. Volunteer-to-Donor Opportunity

---

# Required Filters

Add filters:

- Date range
- Campaign
- Case
- Category
- Donor segment
- Donation amount range
- Source
- Fundraiser
- Receipt status
- PAN status
- Membership status

---

# Required CTA Outcomes

Every CTA must do something visible.

CTA outcomes:

- Open filtered donor list
- Open filtered donation list
- Open case detail
- Open campaign detail
- Open communication composer
- Open receipt release modal
- Open PAN/address request modal
- Open campaign creation wizard
- Open report drawer
- Show toast only for simple save actions

No dead buttons.

---

# Required Saved Insight Filters

Create saved filters:

1. High-value donors not contacted in 30 days
2. Donors likely to become monthly donors
3. Lapsed donors above ₹5,000 lifetime value
4. Active cases without update in 14 days
5. Campaigns below 40% progress
6. Donors missing PAN but eligible for 80G
7. Held receipts older than 7 days
8. Warm donors opened update but did not donate
9. Festival campaign prospects
10. Cases with high traffic but low donation conversion

Each saved filter must show:

- filter name
- condition
- matching records
- recommended action
- CTA

---

# Required Reports Connected to Analytics

Add buttons:

- Export Insight Report
- Schedule Weekly Insight Email
- Send to Account Manager
- Save Filter
- Create Task

Export Insight Report must open export reason modal.

Schedule Weekly Insight Email must open schedule modal.

Create Task must open task assignment modal.

---

# Bad vs Good Insight Standard

Bad:

> 142 lapsed donors

Good:

> 142 donors have not donated in 90+ days. They previously donated ₹4.2L total. Send a win-back update from their favorite case category.

---

# Acceptance Checklist

Before output, verify:

- Analytics screen has practical NGO Owner Insights
- At least 20 useful insight types exist
- Each insight has “why it matters”
- Each insight has suggested action
- Each insight has CTA
- CTA opens useful modal/list/detail
- Donor insights exist
- Case insights exist
- Campaign insights exist
- Fundraising insights exist
- Compliance/receipt insights exist
- Membership insights exist
- Public page insights exist
- Today’s Priority Actions exists
- Saved Insight Filters exist
- Export/Schedule/Create Task actions exist
- No random decorative analytics cards remain

---

# Final Instruction

Make Analytics useful for NGO owners.

It should feel like a daily decision dashboard, not a generic analytics page.

Do not touch unrelated modules.
