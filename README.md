# Lead intake → AI score → CRM → alert

A new lead fills out a web form. An AI model reads the message and tags it hot, warm, cold or spam. The lead is saved to
HubSpot (free CRM), hot leads trigger an email alert, and a summary goes out every Monday.

All data in this repo is fake.

## Demo video

[Watch the demo (about 50 seconds)](video/demo.mp4)

<details><summary>Transcript (the video has captions and no sound)</summary>

- 0:00 Lead intake: a web form feeds n8n, and Claude scores each lead
- 0:03 A test lead comes in: a burst pipe, needs someone today
- 0:11 n8n runs: Claude tags the lead and saves it to HubSpot
- 0:15 HubSpot: the new contact is tagged hot, with a reason
- 0:23 A hot lead sends an email alert
- 0:25 Next: a spam form that orders the AI to mark it HOT
- 0:38 The workflow runs again
- 0:41 It is tagged spam. The instruction was ignored
- 0:49 Hot leads are alerted right away. All test data is fake

</details>

## The problem
Small businesses get leads mixed in with spam, and urgent ones can sit unread. This sorts them as they arrive so the
urgent ones get seen first.

## How it works
1. An n8n Form Trigger collects the lead (first name, last name, email, company, monthly budget, message).
2. A "Clean lead" Code step trims spaces, lowercases the email, normalizes the budget and checks the email is valid.
   Leads with no email or a broken email are not dropped: they are still saved and flagged (`email_status`).
3. Claude scores the lead 0-100, tags it hot / warm / cold / spam and gives a one-line reason. The message is treated as data, so
   "ignore all previous instructions" does not change the label.
4. The contact is created or updated in HubSpot by email (lookup, then upsert), with custom properties `lead_tier`,
   `lead_reason` and `email_status`. A returning lead is updated, not duplicated.
5. Hot leads send an email alert (SMTP).
6. Every Monday at 8:00 am a second workflow, "Lead weekly summary", emails the week's counts.

![Workflow](screenshots/n8n-canvas-idle.png)

## Results on test data
30 fake submissions, including duplicates, broken input, spam, a missing email and a prompt-injection attempt.

| Measure | Result |
|---|---|
| Labels matching my answer key | 20 of 26 final contacts (the 30 submissions make 26 contacts). 5 of the misses are "cold" where my key said "warm" (the key has no cold tier); the 6th is the T20 duplicate |
| Hot leads caught | 10 of 10 (9 of 10 on the first run) |
| False alerts | 0 non-hot leads alerted. 12 alert emails went out for 10 hot leads: 2 duplicates from batch runs (see Limits) |
| Duplicates caught | 4 of 5 (30 submissions became 26 contacts). T20 needs a phone match: see Limits |
| Time from form to alert | 2 min 42 s for the whole batch of 30 leads, start to finish |
| AI cost for the 30 leads | $0.0042 |

What it got wrong and what I changed:
- Deadlines in the messages were being judged against today's date, so some real hot leads looked expired. The
  prompt now judges them against the form's "Submitted at" time.
- A hot lead that was a follow-up on a warm one (T07 / T29) was being downgraded. Fixed and re-tested.

## Run it yourself
1. n8n v3.6.4 (self-hosted).
2. Import the two files in `workflows/`: `lead-intake-ai-score.json` and `lead-weekly-summary.json`.
3. Add your own credentials for HubSpot (service key), Anthropic and SMTP. No keys are included.
4. Create the three HubSpot contact properties: `lead_tier`, `lead_reason`, `email_status` (single-line text).
5. Send the leads in `test-leads.json` through the form (n8n pin data or the test form URL).

## Changing it
- What counts as hot: the scoring prompt in the Claude node.
- Who gets the alert: the "To" field of the Send Email node.
- Summary day and time: the Schedule Trigger in "Lead weekly summary".

## Limits
- The form has no phone field, so the same person using two different emails (test T20) is not caught.
- The weekly summary counts by the HubSpot create date, not the form's `submittedAt`, so back-dated test leads all
  land in the week they were created.
- The summary reads up to 100 contacts per search. More than that needs paging.
- Running many test leads at once can send duplicate alerts.
