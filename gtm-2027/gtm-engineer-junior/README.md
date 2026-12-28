# GTM Engineer · Junior

## Build a reliable queue for commercial follow-up

Read [the fictional account packet](../case.md). All required data is provided. Do not contact anyone, send messages, access customer systems or use private data. No paid software is needed.

Use [the event stream](../events.json) in file order. This is a standalone simulation of later events. Use only the stream for contact permissions.

1. Build a local script that outputs one record per account and normalized email, with source history. Ignore duplicate event IDs. Quarantine malformed contacts.
2. An opt-in permits one draft for human review. A reply stops further drafts for that contact. An account opt-out overrides every later import. Show both the final queue and why each other record was withheld.
3. Simulate a CRM write failing once for Alex. Recover, replay the whole input and demonstrate that no duplicate activity or draft appears. Include run instructions and a reproducible test.
4. Show one place where AI could assist and one decision you keep deterministic. Explain how a teammate can diagnose a missing draft.

Include your implementation as copyable source in the HTML. A single file using a standard runtime is enough. No live integrations.

## What we will review

Correct identity resolution, permissions, recovery, repeatable tests and an explanation usable by sales. We will ask you to adapt your work during a 45-minute conversation. One possible change is “An opt-out arrives after a draft was queued.”

## Submission

Allow 4–6 hours. Submit within five days of the invitation, by the deadline in the email. Use AI and show one suggestion you checked, corrected or rejected. Explain your own contribution.

Email **hiring@jobs.voidr.co** from your application address with the subject `[ Technical Challenge Voidr ] - Your Full Name`. Include the role, a single self-contained HTML file or a link to it, and an accessible link to a 10–15 minute video. Write and present in English. Keep your camera on and your face visible during screen sharing, with clear audio. The assessment covers the work and how you explain it. We do not score appearance, accent or production quality.

If you need an adjustment or have a question, reply to the invitation before the deadline.
