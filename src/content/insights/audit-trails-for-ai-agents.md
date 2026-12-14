---
slug: "audit-trails-for-ai-agents"
title: "Audit Trails for AI Agents: Being Able to Say What Was Done and Who Approved It"
metaTitle: "AI Agent Audit Trail: What to Record and Why"
metaDescription: "What to record when an automated system touches an invoice or customer record: the input, the action, the approver and the time."
publishDate: "2026-12-14T10:05:00Z"
targetKeyword: "ai agent audit trail"
excerpt: "When an automated system changes an invoice or sends a message, you should be able to say what triggered it, what changed, who approved it and when."
coverImage: "/insights/cover-100.svg"
author: "Kalvron Team"
---

A customer queries an invoice. The amount changed last month, and nobody can say why. Or a client asks why they received a message on a Sunday.

If the only answer is “the system did it,” the business has an exposure problem. It cannot explain its own actions, fix them with confidence, or show anyone that they were authorised.

The fix is simple to describe. Every automated action leaves a record that a person can read.

## What to record

Four things belong in every entry.

**The input.** What the system received that led to the action. An email, a document, a record that changed or an instruction from a person.

**The action.** What it did, and to which record. Name the record, the field, the old value and the new value. Or the message, the recipient and the wording.

**The approver.** Who authorised it. This is either a named person, or the rule that allowed it to go ahead without one. If a rule, say which rule and which version.

**The time.** When it happened, with the time zone, in the order it happened.

Two more fields earn their place: the result of the action, and any exception or override a person made afterwards.

## Make the record usable

A trail nobody can read is not much use. A few rules help.

- Write it for people, not only for engineers. An accountant should understand an entry without help.
- Link it to the record. From an invoice, you should be able to see everything the system did to it.
- Make it searchable. By customer, by date, by type of action.
- Protect it from editing. If entries can be changed afterwards, they prove little.
- Keep it as long as the records themselves. Disputes and audits come later than you expect.

## Test it

Pick one automated action from last month at random. Ask four questions. What triggered it? What exactly changed? Who or what approved it? When?

If you can answer in a few minutes, the trail works. If it takes a day of searching, it does not.

## Why it is worth the effort

A good trail makes disputes short, because you can show what happened. It makes errors easier to reverse, because you know what to undo. It satisfies auditors, because approvals are visible. And it shows you patterns, such as the same exception appearing every week, which tells you what to fix.

## Where AI fits

An automated system can write this record as it works, without extra effort from the team. That should be the standard you expect from any system that touches your financial or customer records.

## Related reading

- [Human Review That Doesn't Become a Rubber Stamp](/insights/human-review-that-is-not-a-rubber-stamp)
