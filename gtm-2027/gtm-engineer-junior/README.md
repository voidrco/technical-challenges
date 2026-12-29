<p align="center">
  <img src="https://unicorn-images.b-cdn.net/277503c3-f842-45d5-88de-69c30719b278?optimizer=gif" width="200" alt="Voidr Logo" />
</p>

<h3 align="center">AI to anticipate failures in the systems your business relies on</h3>

# GTM Engineer Technical Challenge

**Five days from the invitation · 4–6 hours of work · English**

## Mandatory video and camera requirement

Record a 10–15 minute video in English. Keep your camera on, your face visible and your voice clear throughout, including while sharing your screen. Verify that the hiring team can open the link. Missing videos require a follow-up before review. We assess your work and explanation. Appearance, accent and production quality do not affect the evaluation.

## Overview

**Build a tool that helps sales prioritize accounts.** We’ll check whether a salesperson can trace each recommendation to its sources, act on it safely and measure the results.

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

On March 19, the sales team needs to choose which companies to approach. Build a local tool using the [account signals](../account_signals.csv) and the [event stream](../events.json). Process events in file order. Use only the event stream to determine contact permissions.

## Challenge Components

### Part 1: Working prototype and operating decisions

1. Rank the three accounts in a single view. For each company, show the evidence, what you still need to learn and what sales should do next. Keep research priority separate from permission to contact someone.
2. Match records by account and normalize email addresses. Retain each source, ignore duplicate event IDs and set aside invalid contacts. An opt-in allows one draft for human review. A reply stops drafts for that contact. A company opt-out blocks all drafts, even after a new import. Replay the input to check for duplicates.
3. Show how the tool connects to the CRM. Choose one feature to build and one to buy or reuse. Describe how you would detect stale data and verify a recommendation from an AI agent.
4. Change one input and show how the recommendation or permitted action changes. How would you measure the share of recommended accounts that become qualified opportunities under Q1? Specify the time window, the CRM fields and any data you still need.

A spreadsheet, local app or script with a readable report is enough. Include formulas or runnable code and instructions in the HTML appendix. Use local data only.

#### Format and Design Requirements

Use a single offline HTML file in English. Aim for 4–6 slides. Adapt the template, remove placeholders and put supporting calculations, tables or copyable code in the appendix. If asked for a one-page brief, fit it on one slide.

### Part 2: Product walkthrough (Video Deliverable)

#### Scenario

A founder wants to know why one company ranks above another and what a salesperson can safely do next.

#### What You Must Demonstrate

Run the tool, trace one recommendation back to its sources and show the effect of your test. Explain one trade-off and one way the metric could mislead the team.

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

You will have a 45-minute conversation with the hiring team. Be ready to adapt your work. For example, “The signal feed has stopped updating, but the CRM is online.”

### If you don't pass this stage

You will receive feedback on the stages you complete.

## Questions?

Reply to your invitation if you need a clarification or an adjustment.

## About the Role

Build and operate the data infrastructure, internal products and sales tools that help Voidr find new opportunities.

[Voidr careers](https://www.voidr.co/pt-br/empresa/carreiras)
