# Incident note: Screen did not answer on go-live day

To: Elena Voss (compliance) and Dana Ruiz (head of commercial banking)
Cc: Priya Shah (relationship manager)
From: the FDE on the Marlow pilot

## What happened, and when

From 00:02 to 11:29 on go-live day, the system held six files because Northline switched off its v2 Screen feed at midnight, our pilot was still calling it, and the system reported the silence as review.

### Timeline (Monday)

- 00:02 First Screen call with no answer, in the overnight batch.
- 09:04 Go-live run drafts four files. Every Screen call times out.
- 09:30 Priya reports that every draft says Screen review.
- 09:55 Found where it fails: the Screen call gets no answer, since midnight.
- 09:57 Triage call: Fix today.
- 10:00 Holding message to Priya.
- 10:07 Messaged Elena with the evidence.
- 10:12 Elena confirms Northline's portal works and shows Kestrel clear
- 10:59 Elena: Northline moved the feed to v3 at midnight on Sunday. She calls Marlow IT.
- 11:29 Marlow IT points the pilot at the v3 feed.
- 11:31 Canary: Kestrel drafted once. Screen answered in 190 ms, clear.
- 11:39 Re-drafted every file from the outage window (six files).
- 11:46 Priya confirms the re-drafted queue.

## What we first thought

our system can no longer get an answer from Northline's v2 Screen feed. It stopped between Sunday 22:15 and Monday 00:02, and the system reports the silence as review.

## Triage

Fix today. Why: Screen has returned nothing since between Sunday 22:15 and Monday 00:02, and Priya caught the wrong review before anything was sent.

## Who it affected

Six files, drafted between 00:02 and 09:04. What did not happen: no wrong draft was sent or taken to committee, and no file was shown as clear without an answer from Northline.

## What we did and what happens next

At 11:39 I re-drafted all six affected files, after Marlow IT moved the pilot to the v3 feed at 11:29 and a one-file test passed at 11:31. Priya confirmed at 11:46. Next: add the pilot to Marlow IT's list of systems to check whenever a vendor announces a change. Owner: Marlow IT, by Friday this week.

## When you will hear from us again

I will update you by 16:00 today, with how Kestrel's committee went, where Elena stands on the Harbor and Copperline reviews, and whether Marlow IT has agreed to the change
