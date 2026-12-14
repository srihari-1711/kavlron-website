---
slug: "access-rules-for-automated-work-erp-crm"
title: "Who Can the System Touch? Access Rules for Automated Work Across ERP and CRM"
metaTitle: "AI Agent Access Management: Limit What Systems Can Reach"
metaDescription: "How to limit what automated systems can reach in your ERP and CRM: separate accounts, least access, and regular review."
publishDate: "2026-12-14T10:10:00Z"
targetKeyword: "ai agent access management"
excerpt: "Give automated systems their own accounts, the least access that does the job, and a regular review, so a small mistake stays small."
coverImage: "/insights/cover-101.svg"
author: "Kalvron Team"
---

A small mistake becomes an expensive one when the system that made it could reach everything.

An automated process with broad credentials can edit records it was never meant to see, send messages from the wrong account, or change a payment detail. The cause is rarely the system's logic. It is the access it was given on the first day and never reviewed again.

Three habits prevent most of this.

## 1. Give the system its own account

Do not run automated work through a staff member's login. Create a separate account for the system, named so everyone can see what it is.

This helps in four ways.

- Its actions appear in the logs under its own name, not a colleague's.
- It does not stop working when that colleague leaves.
- You can remove its access in one step.
- Someone can be named as responsible for it.

If the system needs more than one account, for example in your ERP and your CRM, keep them separate. Do not reuse one set of credentials across tools.

## 2. Grant the least access that gets the job done

Start from nothing and add only what the work requires.

- **Read or write.** Many tasks only need to read. Give write access only where the system must change something.
- **Which areas.** Limit it to the modules, entities, teams or record types involved. A system that chases overdue invoices does not need payroll.
- **Which actions.** Be strict about deleting, approving payments and changing bank details. If a task can go wrong in a costly way, keep a person in the step.
- **Which data.** If it needs customer names and amounts, it does not need personal documents.

## 3. Review access on a schedule

Access drifts. People ask for a bit more to fix a problem, and the extra access stays. A regular review catches it.

Every quarter is a good rhythm. For each account, ask three things.

- Is it still used?
- Does it still need everything it has?
- Does a named person still own it?

Remove what fails. Record that the review happened.

## Handle credentials carefully

Store passwords and keys in a secure place, not in documents or messages. Rotate them on a schedule. If someone with knowledge of them leaves, change them.

## A simple check

Ask your team two questions. If this system made its worst possible mistake today, what is the most it could change? And how would we find out?

If either answer is uncomfortable, narrow the access.

## Where AI fits

A well-built automated system works within the permissions it is given and records what it touches. Keeping those permissions narrow, and reviewed, is a decision for the business, not the technology.

## Related reading

- [Audit Trails for AI Agents](/insights/audit-trails-for-ai-agents)
