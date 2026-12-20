# RingCentral to GoHighLevel Call Sync

An n8n workflow that reads RingCentral's scheduled call report, matches each outbound call to a GoHighLevel contact by phone number, and records the last-called date on the prospect's profile.

![n8n canvas](docs/canvas.png)

**Status:** Live at Renegade Insurance. This repo has a sanitized copy of the workflow: tokens, location and field IDs, names and email addresses are removed.

---

## The problem

- Calls made by BDMs lived in the phone system, not in the CRM, so a prospect's profile didn't show when they were last called.
- Managers couldn't see how many call attempts a prospect had received before they signed or dropped off.
- Logging calls by hand is slow and gets skipped.

## Why I prioritised this

Without call history in the CRM, follow-up timing and effort can't be measured. The phone system already sends a scheduled report, so the data existed. It only needed to be matched to the right contact.

## How it works

```mermaid
flowchart LR
  A[Outlook trigger: RingCentral report email] --> B{Subject and xlsx attachment match?}
  B --> C[Read Calls sheet]
  C --> D[Keep outbound calls]
  D --> E{Route by caller to franchise or seller account}
  E --> F[Sort newest first, remove duplicate phone numbers]
  F --> G[GHL search by phone number]
  G --> H{Contact found?}
  H -- yes --> I[Upsert last-called-date field]
  I --> J[Send confirmation email]
```

1. An Outlook trigger checks every minute for the scheduled RingCentral report email with an attachment.
2. It checks the subject, takes the Excel attachment and reads the "Calls" sheet.
3. Only outbound calls are kept, and the number dialled becomes the match key.
4. Calls are sorted newest first and de-duplicated by phone number, so each prospect keeps their latest call.
5. The workflow looks up the contact in GoHighLevel by phone number, using the right sub-account for the caller's team.
6. If a contact is found, the call date is written to a custom field, and a confirmation email is sent.

**Downstream in GoHighLevel (built as a GHL workflow, so not part of the n8n JSON):** when a contact's "Last Call Date" changes, the workflow checks the "Call 1" to "Call 5" fields in order, writes the call date into the first empty one, and updates a "number of calls" field. Once all five are filled, it only updates the count. The same approach was applied to 8x8 call data.

![GHL call counter workflow](docs/ghl-call-counter.png)

## Design decisions

- **Match on phone number**, since it's the one field both systems share.
- **De-duplicate before the lookup** to cut the number of API calls.
- **Separate branches for the two GHL accounts** so records go to the right place.
- **Skip unmatched numbers** instead of creating junk contacts.

## Outcome

Each prospect's profile shows when they were last called, and the call-count fields show how many attempts it took before closing, with no manual logging.

**Impact:** [add your measured result here, for example calls synced per week or how many touches the average deal needed. Delete this line if you don't have a number.]

## Setup

1. Import `workflow.json` into n8n.
2. Connect your Microsoft Outlook credential and set the RingCentral report sender address.
3. Add your GoHighLevel token in an n8n credential, not in the node.
4. Replace the location IDs and custom field IDs with your own.
5. Update the caller names in the routing conditions to your own team.

## Limitations and next steps

- Matching depends on phone number format, so differences between the report and CRM can cause misses.
- Unmatched calls are skipped silently. A log or alert would help.
- Routing relies on caller names, which breaks when the team changes. Using a team lookup table would be more robust.

## Tech

n8n, Microsoft Outlook, RingCentral scheduled reports, GoHighLevel API, Excel parsing
