# 22_AUTO_GENERATED_PUBLIC_CASE_CARD_ON_CASE_CREATE.md
# GOVINDANI NGO OS — AUTO CREATE PUBLIC CASE CARD WHEN CASE IS CREATED

## Goal

When an NGO owner creates a new case, the system must automatically generate one premium public-facing case card.

This card should look like the provided reference:

- large rounded white/cream card
- left side: badges, title, condition/headline, short story, estimate/progress
- right side: large rounded case image
- strong pink/gold color style if brand/theme allows
- clean public first-view design
- donation-focused but dignified
- not a full page
- not a random graphic
- not a modal

This card is the first public visual version of the case.

It should be generated automatically from case creation fields.

Do not build an entire new website page in this prompt.

Do not redesign the whole case management module.

Do not touch unrelated modules.

Only build/fix:

**Case Management → Create Case → Auto Public Case Card Preview + Generated Public Case Card**

---

# Current Problem

Case creation currently creates case data, but the public-facing first-view card is not automatically generated in a polished way.

The NGO owner should not manually design the card.

After creating a case, the system should instantly create a beautiful public case card that can be used on:

- public case detail page hero
- homepage active case spotlight
- campaign connected case section
- WhatsApp share preview
- donor page preview
- case card grid
- mobile public donation view

---

# Required Behavior

When user clicks:

**Create Case**

and saves the case successfully:

1. Create case record
2. Generate public case card automatically
3. Show preview card immediately
4. Allow edit of card content fields
5. Allow publish / save draft
6. Allow share / preview public page
7. Store generated card as part of the case public profile

---

# Required Case Card Layout

Create only this card structure.

## Card Container

- large rounded rectangle
- white or soft cream background
- subtle pink/gold glow
- premium shadow
- mobile responsive
- no clutter

## Left Section

Must contain:

1. Category badge
2. Verification/status badge
3. Case title
4. Highlighted beneficiary/person name if available
5. Short condition / cause headline
6. Short public story
7. Total estimate / goal amount card
8. Progress circle or percentage
9. Progress bar
10. Donation presets
11. Donate button
12. Share button
13. Trust mini strip

## Right Section

Must contain:

1. Main case image
2. Rounded image frame
3. optional gradient overlay
4. pending amount chip
5. urgency/status chip if needed

---

# Example Visual Content

Use this structure:

Category badge:
Medical Emergency

Verification badge:
Verified

Title:
Baby of Mrs. Kajal  
Sunil Powar

Headline:
Urgent NICU Support Needed

Story:
The newborn requires immediate medical care and continued hospital support. Your contribution helps cover treatment, medicines and care essentials.

Estimate:
₹3,00,000

Progress:
44%

Trust strip:
- Donation goes to NGO account
- Receipt issued by NGO
- Updates shared
- Case proof available

---

# Required Case Creation Fields Feeding The Card

The card must auto-generate from these fields:

## Basic Case Fields

- Case title
- Beneficiary / cause name
- Category
- Condition / cause headline
- Location
- Urgency
- Goal amount / estimate amount
- Raised amount
- Pending amount
- Case status
- Verification status

## Story Fields

- Short public story
- Long case story
- Impact summary
- What donation supports
- What happens after donation

## Media Fields

- Hero image
- Supporting images
- Video URL if available
- Documents / proof files

## Donation Fields

- Donation amount presets
- Custom amount enabled
- Public goal visible toggle
- Donate button label
- Share button label

## Trust Fields

- NGO name
- receipt availability
- 80G note if applicable
- proof/documents available
- payment goes to NGO account
- donor update promise

---

# Auto-Generation Logic

When case is created:

## If category = Medical

Use medical tone:

- urgent but respectful
- treatment support
- hospital care
- medicine/support wording

Suggested badge:
Medical Emergency

Suggested trust text:
Medical documents available for review.

## If category = Education

Use education tone:

- school/fees/books/support
- future-building language

Suggested badge:
Education Support

## If category = Animal Welfare

Use animal care tone:

- rescue, treatment, food, shelter

Suggested badge:
Animal Welfare

## If category = Emergency Relief

Use urgent disaster/emergency tone:

- immediate relief
- food/shelter/medicine

Suggested badge:
Emergency Relief

## If category = Temple / Community

Use community service tone:

- seva, restoration, community support

Suggested badge:
Community Seva

---

# Auto Text Rules

The system may generate a short public card story from case fields, but it must stay editable.

Do not invent medical claims.

Do not invent proof.

Do not invent 80G.

Do not invent documents.

If data is missing, show:

[Needs NGO input]

Example:

If hero image missing:
Show image placeholder with CTA:

Upload case image

If story missing:
Show:

Add short public story

If document missing:
Show:

Proof documents not uploaded yet

---

# Required Preview Step

After case is created, show screen/modal/drawer:

## Public Case Card Created

Subtitle:

Your public first-view case card is ready. Review before publishing.

Show:

- generated card preview
- card completeness score
- missing public trust items
- edit fields
- publish controls

Buttons:

- Edit Card Text
- Upload / Change Image
- Preview Public Page
- Publish Card
- Save as Draft
- Share Preview

---

# Required Completeness Score

Add a card readiness score.

## Public Card Readiness

Checks:

- title added
- category selected
- goal amount added
- hero image uploaded
- short story added
- donation presets added
- trust note added
- proof/document uploaded
- receipt note added
- contact/NGO identity available

Statuses:

- Ready to Publish
- Needs Review
- Missing Required Details

If missing details, show exact missing items.

---

# Required Public Card States

The generated card must support states:

## Draft

Visible only inside admin.

## Published

Visible publicly.

## Needs Review

Public card exists but has missing proof/story/image.

## Fundraising Active

Donation CTA active.

## Completed

Donation CTA changes to View Success Story or Support Similar Case.

## Failed / Closed

Donation CTA changes to View Closure Note or Support Other Case.

---

# Required Card Variants

Once generated, the same case card data should render in these variants:

## 1. Hero Card

Large 2-column public first-view card.

Used on case detail page.

## 2. Grid Card

Small case card for homepage/cases listing.

Fields:

- image
- badge
- title
- progress
- raised/goal
- donate button

## 3. Mobile Card

Single-column version with sticky donate CTA.

## 4. Share Preview Card

Compact image/title/goal/CTA preview for WhatsApp/social sharing.

Do not create separate data for each variant.

All variants use the same generated case card data.

---

# Required Admin Controls

Inside Case Detail / Case Public Card section, add controls:

- Edit Public Card
- Change Image
- Edit Donation Presets
- Preview Public Card
- Publish / Unpublish
- Copy Public Link
- Download Share Image
- View Public Page
- View Audit

---

# Required Audit Events

Log these events:

- Public case card auto-created
- Public card edited
- Image changed
- Donation preset changed
- Card published
- Card unpublished
- Share image downloaded
- Public link copied

Audit must show:

- user
- role
- date/time
- field changed
- old value
- new value

---

# Required Button Logic

Every button must work as prototype:

## Edit Card Text

Opens editable fields:

- public title
- headline
- short story
- impact summary
- trust text

## Upload / Change Image

Opens image upload/select modal.

## Preview Public Page

Opens public case page preview.

## Publish Card

Changes card status to Published.

## Save as Draft

Keeps card private.

## Share Preview

Opens share preview modal.

## Download Share Image

Downloads/pretends to download generated share card image.

## Copy Public Link

Shows copied toast.

No dead buttons.

---

# Required Public Trust Strip

Every generated card must include a trust strip.

Default trust strip:

- Donation goes directly to NGO account
- Receipt issued by NGO
- Updates shared after donation
- Case proof available

If 80G enabled, add:

- 80G receipt available where applicable

If proof missing, do not falsely say proof available.

Instead show:

- Proof pending upload

---

# Required Mobile Behavior

Mobile card must:

- stack image and content cleanly
- show donation progress clearly
- keep Donate button sticky at bottom
- keep Share button accessible
- avoid giant unreadable text
- keep trust strip visible
- load image properly

---

# Required Design Quality

The card should look premium and emotional, not cheap.

Use:

- large rounded card
- strong typography
- dignified image area
- clear urgency badge
- clean progress card
- donation presets
- trust chips
- soft shadow
- mobile-friendly spacing

Avoid:

- poster-only layout
- random empty image area
- broken image
- too much text
- cramped buttons
- fake claims
- hidden donate button
- internal admin language

---

# Required Error / Missing States

If image fails:

Show graceful placeholder:

Case image pending upload

If goal missing:

Show:

Goal amount required before publishing

If story missing:

Show:

Short public story required

If proof missing:

Show warning but allow draft:

Proof documents not uploaded yet

If gateway inactive:

Disable Donate button and show:

Donation gateway setup pending

---

# Acceptance Checklist

Before output, verify:

- Case card auto-creates after case creation
- Card uses case data, not hardcoded one case only
- Large public hero card exists
- Grid card variant exists
- Mobile card variant exists
- Share preview variant exists
- Preview screen appears after case create
- Card readiness score exists
- Missing fields are shown clearly
- Edit card text flow exists
- Change image flow exists
- Publish / save draft exists
- Trust strip exists
- Donation presets exist
- Progress bar / percentage exists
- Donate and share buttons exist
- Audit events exist
- Broken image fallback exists
- Gateway inactive state exists
- No unrelated modules changed

---

# Final Instruction

Build only the auto-generated public case card system.

When a case is created, this premium public card should be generated instantly.

Do not build a full new website.

Do not redesign unrelated case pages.

Do not use dummy hardcoded content only.

The card must be generated from case creation fields and reusable across public case page, homepage grid, campaign sections, mobile view, and share preview.
