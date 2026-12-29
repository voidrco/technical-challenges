<p align="center">
  <img src="https://unicorn-images.b-cdn.net/277503c3-f842-45d5-88de-69c30719b278?optimizer=gif" width="200" alt="Voidr Logo" />
</p>

<h3 align="center">AI to anticipate failures in the systems your business relies on</h3>

# GTM Engineer Technical Challenge

**Five days from the invitation · 4–6 hours of work · English**

## Mandatory video and camera requirement

Record a 10–15 minute video in English. Keep your camera on, your face visible and your voice clear throughout, including while sharing your screen. Verify that the hiring team can open the link. Missing videos require a follow-up before review. We assess your work and explanation. Appearance, accent and production quality do not affect the evaluation.

## Overview

**Build a reliable queue for commercial follow-up.** We will assess your work on the following criteria.

Correct identity resolution, permissions, recovery, repeatable tests and an explanation usable by sales.

## What is Voidr?

Voidr builds and operates AI agents that help large companies detect signs of failure before customers are affected. The agents bring together evidence from different systems to help teams investigate the cause and act in time.

Cite two official pages from [Voidr](https://www.voidr.co) or [our LinkedIn page](https://linkedin.com/company/voidrco) with access dates. Explain one relevant capability and what you would still need to verify.

## Voidr Engagement Model — Fixed Premises

- Use the case IDs to support account claims. Label estimates and unknowns.
- A person must review any proposed outreach or operational decision. Respect requests to stop contact.
- Use fictional data only. Do not contact people, send campaigns or connect to customer systems.

## Materials Provided

Read [the fictional account packet](../case.md). Download [the Voidr HTML template](../template.html) using GitHub's download button. No paid software is required.

## Your Mission

After a meetup on detecting failures before customers are affected, the sales team needs a reliable record of who requested a follow-up. Use [the event stream](../events.json) in file order. This is a standalone simulation of later events. Use only the stream for contact permissions.

## Challenge Components

### Part 1: Working automation and tests

1. Build a local script that outputs one record per account and normalized email, with source history. Ignore duplicate event IDs. Quarantine malformed contacts.
2. An opt-in permits one draft for human review. A reply stops further drafts for that contact. An account opt-out overrides every later import. Show both the final queue and why each other record was withheld.
3. Simulate a CRM write failing once for Alex. Recover, replay the whole input and demonstrate that no duplicate activity or draft appears. Include run instructions and a reproducible test.
4. Show one place where AI could assist and one decision you keep deterministic. Explain how a teammate can diagnose a missing draft.

Include your implementation as copyable source in the HTML. A single file using a standard runtime is enough. No live integrations.

#### Format and Design Requirements

Use a single offline HTML file in English. Aim for 4–6 slides. Adapt the template, remove placeholders and put supporting calculations, tables or copyable code in the appendix. If asked for a one-page brief, fit it on one slide.

### Part 2: Failure and recovery (Video Deliverable)

#### Scenario

A teammate asks why a draft is missing after a CRM failure.

#### What You Must Demonstrate

Run your script, show the failed write and recovery, then replay the stream. Compare activity counts and explain each suppression.

#### Video Guidelines

Share your screen and keep your camera on throughout the 10–15 minutes. Explain one choice that changed during the exercise. You can play both sides of a conversation.

### Part 3: AI-Assisted Preparation (Required)

Use AI in your work. In the HTML, show how you gave the model context, checked one suggestion against a source, calculation or test, and decided what to change or reject. Identify your own contribution and keep your working notes for the interview.

## Deliverables

- The HTML file with your work and AI review.
- A link to your recorded walkthrough in English.

## Timeline

Submit within five days of the invitation. Plan for 4–6 hours. Stop after six hours and identify anything unfinished.

## How to Submit

Email **hiring@jobs.voidr.co** from your application address with the subject `[ Technical Challenge Voidr ] - Your Full Name`. Include the role, your time spent, the HTML file or a download link, and a link to your video. Check access from a signed-out browser before sending.

## What Happens Next

### If you pass this stage

You will have a 45-minute conversation with the hiring team. Be ready to adapt your work. For example, “An opt-out arrives after a draft was queued.”

### If you don't pass this stage

You will receive feedback on the stages you complete.

## Questions?

Reply to your invitation if you need a clarification or an adjustment.

## About the Role

Build and maintain automations that help the team follow up accurately and respect contact preferences.

[Voidr careers](https://www.voidr.co/pt-br/empresa/carreiras)
