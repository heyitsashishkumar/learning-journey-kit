# 24 loops beginners fall into with AI, and the way out

Each loop has what it looks like, why it happens, the way out, and what you have to know to get out. Notice the last part: the way out of nearly every loop is knowing something.

## Asking

### 1. "Fix it"
- **It looks like:** an error, "fix it", a new error, fourteen times over. The code is unrecognisable, and the first bug is still there.
- **Why:** the AI changes something every time you ask, and rarely says "I'm not sure".
- **The way out:** ask what the error means and what could cause it. Change one thing at a time. Commit each step that works, so you can go back.
- **Learn:** reading an error message; git.

### 2. The wrong question
- **It looks like:** "How do I make a trigger run four hours later?", when the real need is "escalate a case after four working hours".
- **Why:** you asked about your half-made solution, not about the goal.
- **The way out:** paste the ticket itself, and ask for options, including the no-code ones.
- **Learn:** reading a requirement (see `ticket-to-done`).

### 3. The vague prompt
- **It looks like:** "Make a page for cases" brings back a generic component, when the person wanted a filtered list view.
- **Why:** vague in, generic out.
- **The way out:** say who it's for, what it does, when, why, and "it's done when…".
- **Learn:** the three parts of a ticket.

### 4. The polite guess
- **It looks like:** the ticket doesn't say whose time zone, so the AI quietly picks one and builds on it.
- **Why:** it fills gaps instead of asking.
- **The way out:** "List every assumption you made." Then ask the person who wrote the ticket, not the AI.
- **Learn:** that every requirement has holes.

### 5. Shopping for answers
- **It looks like:** one AI says A, another says B, a third says C. An hour of asking, and nothing tried.
- **Why:** asking feels safer than trying.
- **The way out:** the org is the judge. Try it in a scratch org, a practice org or a sandbox.
- **Learn:** how to make a scratch org or a free practice org.

## Trusting

### 6. The field that doesn't exist
- **It looks like:** the code uses `Escalation_Time__c`. "Variable does not exist." The AI renames it to another field that doesn't exist either.
- **Why:** it guesses names that look likely.
- **The way out:** give it the object's real fields (Object Manager, or `sf sobject describe --sobject Case`) and say "use only these".
- **Learn:** your org's data model.

### 7. The yes-man
- **It looks like:** "Should I make the integration user a System Administrator?" "Great idea!"
- **Why:** AI models tend to agree with the person asking.
- **The way out:** "Argue against this. What are the risks? What would a security reviewer say?"
- **Learn:** least access; profiles and permission sets.

### 8. "Done!"
- **It looks like:** "Deployed successfully ✓", and the sandbox is empty: it went to your default org.
- **Why:** the AI reports what it meant to do, or it used the wrong target.
- **The way out:** ask which org. Read the real command output. Run `sf org display`, then look in the org yourself.
- **Learn:** CLI aliases and default orgs.

### 9. The time traveller
- **It looks like:** it suggests Process Builder, Workflow Rules or old `sfdx force:` commands.
- **Why:** it learned from years of old answers.
- **The way out:** name the release and ask "what's the current way?" Check the official docs and the release notes.
- **Learn:** that features retire. Salesforce has retired Workflow Rules and Process Builder for new work.

### 10. The sorry loop
- **It looks like:** "You're right, I apologise!", then the same mistake again, three times.
- **Why:** it agrees with you, then repeats its likeliest answer.
- **The way out:** start a new chat with the facts so far, or try a different approach yourself.
- **Learn:** when to stop asking.

### 11. The illusion of knowing
- **It looks like:** it works. Then in stand-up: "Why Queueable and not future?" Silence.
- **Why:** reading a working answer feels like understanding it.
- **The way out:** after each task, have the AI quiz you, explain it back in your own words, and write it in your notes.
- **Learn:** answering from memory beats re-reading.

## Building

### 12. The over-build
- **It looks like:** 200 lines of Apex for something a validation rule, a roll-up summary or an escalation rule already does.
- **Why:** you asked a coding question, so you got code.
- **The way out:** "Is there a standard or no-code way? Clicks before code."
- **Learn:** what the platform does without code.

### 13. The test that tests nothing
- **It looks like:** "Get my coverage to 75%." The tests run every line and check nothing.
- **Why:** you asked for coverage, not for proof.
- **The way out:** "Write tests that would fail if the logic were wrong. Assert every outcome."
- **Learn:** what a test is for; `Assert.areEqual` and `System.assertEquals`.

### 14. Works for one record
- **It looks like:** fine when you test one case, then a data load of 200 fails with "Too many SOQL queries".
- **Why:** you tested the happy path, so the AI wrote for it.
- **The way out:** "Is this bulk-safe? Test it with 200 records."
- **Learn:** governor limits; bulkification.

### 15. Scope creep
- **It looks like:** you asked for one field, and the AI "also tidied" six classes. The 40-file pull request is rejected.
- **Why:** agents like to improve things.
- **The way out:** "Change only X. List the files you'll touch before you start."
- **Learn:** small pull requests; code review.

### 16. The skipped step
- **It looks like:** the AI suggests deploying with tests skipped, or straight to production, "to save time".
- **Why:** it aims for "done", not for safe.
- **The way out:** sandbox, then review, then the team's normal release.
- **Learn:** how releases work.

## Access

### 17. The permission maze
- **It looks like:** "Insufficient privileges". The AI keeps changing the code, but the real cause is a missing permission.
- **Why:** it can't see the user's access.
- **The way out:** log in as that user, and check their profile, permission sets and field-level security.
- **Learn:** the security model.

### 18. The `without sharing` fix
- **It looks like:** records don't show, so the AI switches the class to `without sharing`. Now everyone sees everything.
- **Why:** it makes the symptom go away.
- **The way out:** ask why that user can't see the record. Fix the access, not the class.
- **Learn:** sharing and record access.

### 19. The pasted secret
- **It looks like:** pasting a password, a token or a customer's data into a chat to "debug the login".
- **Why:** speed beats caution at 6 pm.
- **The way out:** never paste secrets or customers' data. Use placeholders, and follow your company's policy. If you pasted a real one, change it.
- **Learn:** data privacy; your company's AI policy.

## Tools

### 20. The installer rabbit hole
- **It looks like:** after an update, a command prints nothing. The AI suggests reinstalling, five times.
- **Why:** nobody checked the versions. A new version of a tool can need a newer version of something under it, such as Node.js.
- **The way out:** check the versions, and read the tool's install requirements.
- **Learn:** how your tools are installed.

### 21. The quota cliff
- **It looks like:** the free plan runs out halfway through a task, and your notes are in the chat.
- **Why:** free plans have limits.
- **The way out:** keep notes and plans in your own files (this folder). Carry on in another tool.
- **Learn:** your tools' limits.

### 22. The clever hack
- **It looks like:** wiring one tool's subscription into another tool or a script, and the account gets suspended.
- **Why:** terms of service nobody read.
- **The way out:** read a tool's terms before you automate it.
- **Learn:** that terms of service matter.

### 23. The goldfish
- **It looks like:** explaining your org again every morning, or a long chat that brings back a bug you already removed.
- **Why:** each chat starts empty, and in a long chat the AI can lose track of what was said earlier.
- **The way out:** a memory you keep: this folder. Start a fresh chat from your files.
- **Learn:** nothing new, just the habit.

### 24. The fear loop
- **It looks like:** "AI will do everything, so why learn?" Weeks of videos about AI, and no learning.
- **Why:** fear feels like research.
- **The way out:** pick one small task a day and finish it.
- **Learn:** the AI can write it. You have to know if it's right.
