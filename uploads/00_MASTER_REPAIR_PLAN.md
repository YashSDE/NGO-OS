# Govindani NGO OS — Controlled Repair Mode

## Purpose
The Govindani NGO OS prototype already has the large 5-phase architecture. The problem now is not missing modules. The problem is broken real product flow.

This repair system must be executed one markdown file at a time.

Do not apply multiple files together.
Do not fix unrelated modules.
Do not add new command centers.
Do not create decorative cards.
Do not claim a workflow is complete unless the clickable prototype behavior is visible.

---

## Execution Rule
For every repair ticket, Claude must:

1. Apply only the current `.md` file.
2. Touch only the screens listed in that file.
3. Preserve all unrelated screens.
4. Wire every button touched or added.
5. Add modal/drawer/toast/filter/route behavior for each action.
6. Stop after completing the file.

---

## Button Outcome Standard
Every clickable element must do one of these:

- Navigate to screen
- Open modal
- Open drawer
- Switch tab
- Apply filter
- Show toast
- Show confirmation
- Show export reason modal
- Show payment modal
- Show plan lock
- Show permission lock
- Show audit drawer

No decorative buttons.

---

## Repair Sequence
Apply in this exact order:

1. `01_HELD_RECEIPTS_WORKFLOW.md`
2. `02_DONATION_DETAIL_DRAWER.md`
3. `03_DONOR_LIST_BULK_ACTIONS.md`
4. `04_CASE_MANAGEMENT_STRATEGY.md`
5. `05_CAMPAIGN_DETAIL_FESTIVAL_WIZARD.md`
6. `06_MEMBERSHIP_ERP_REPAIR.md`
7. `07_REPORTS_CA_EXPORTS_BULK_DOWNLOAD.md`
8. `08_BUTTON_REGISTRY_QA.md`
9. `09_ROLE_JOURNEY_QA.md`
10. `10_DEVELOPER_HANDOVER_READINESS.md`

After each file is applied, export ZIP and stop. The next file will be applied only after audit approval.

---

## Required Response After Each Repair
Claude must report:

- Repair file applied
- Screens touched
- Screens not touched
- Buttons added/fixed
- Known issues remaining
- Manual test steps

