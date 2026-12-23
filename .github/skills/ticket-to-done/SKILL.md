---
name: ticket-to-done
description: How a developer takes a ticket, task or requirement from a lead or manager to Done in seven steps - questions, options, sandbox, test, review, release, show - with what to ask the AI at each step and an example. Follow it whenever the learner brings a ticket, a user story, a requirement or a practice task.
---

# From a ticket to Done, in seven steps

**Questions, options, sandbox, test, review, release, show.** The AI helps with every step. It replaces none of them.

## First, read the ticket

A good ticket has three parts:

- **The story:** who wants what, and why. "As a service manager, I want urgent cases escalated, so customers don't wait."
- **The acceptance criteria:** how everyone will know it's done.
- **The details nobody wrote down.** Finding those is the developer's job.

## 1. Questions

Ask the AI for questions, not code:

> Here's my ticket. Before you suggest anything, what should I ask the person who wrote it?

Then the learner asks the person, not the AI. Never let the AI guess the answers. Write the answers down (in the ticket, or in `notes`).

## 2. Options

Ask for options, not one answer, including the ones with no code:

> Give me three ways to do this, including any standard or no-code feature. For each one: how it works, its limits, and when it's the wrong choice.

The learner picks one and must be able to say why. If they can't explain why, they don't own it yet: learn the missing piece first, and add it to `todo`.

## 3. Sandbox

Build it in a sandbox, a scratch org or a practice org: a safe copy, never straight in production. Before any deploy, run `sf org display --target-org <alias>` and check it's the right org.

## 4. Test

Test it the way a user would, then with lots of records.

- Click through it as the user. Trust what Salesforce shows, not what the AI says.
- Apex tests must assert the results, cover the "no" cases, and handle 200 records.

> Write tests that would fail if my logic were wrong.

## 5. Review

> Review this like a strict senior developer: security, bulk, limits, naming, and what will break first.

Then a person reviews it too: a lead, a teammate or a mentor.

## 6. Release

At work, it reaches production through the team's normal release (a pull request, a pipeline or a change set), never from a laptop. Practising alone? Say how it would be released.

## 7. Show

Show the person who asked, and move the ticket to Done. Be ready to answer "Why this, and not that?" in one or two sentences.

## An example

The ticket: "Escalate urgent cases after four hours."

1. **Questions:** four hours on the clock, or working hours? Whose working hours? Escalate to whom? What counts as urgent? The person who asked answers: working hours, their office's, to the duty manager.
2. **Options:** a scheduled Apex job, a Flow that waits, or Salesforce's escalation rules. A trigger alone can't do it: a trigger runs only when a record is created, changed or deleted (by a person or another program), never just because time passes. Escalation rules can count business hours, with no code. Check each option's limits in the docs or your org before you choose: that's this step's job.
3. **Sandbox:** set up the escalation rule and the business hours there.
4. **Test:** log a test case, and check when Salesforce plans to escalate it.
5. **Review:** the AI reviews it like a strict senior, then the lead does.
6. **Release:** through the team's release.
7. **Show:** the learner shows it to the person who asked, and can explain in one sentence why escalation rules were the right choice.
