# OpenAI plugin review: draft test cases

Paste these into the review form, then run each one with the test account before you submit. Exactly five positive and three negative cases are required.

## Positive cases

1. **Briefing before work**
   - Prompt: "Get a SpecKeel briefing for adding password reset to this project."
   - Tools triggered: `kb_briefing`
   - Expected behavior: returns the workflow and the approved records related to password reset, and says which ones apply.

2. **Find records**
   - Prompt: "List the approved terms in SpecKeel."
   - Tools triggered: `kb_search`
   - Expected behavior: lists approved TERM records with their ids and one-line summaries.

3. **Read one record**
   - Prompt: "Show me SpecKeel record TERM-001 and what links to it."
   - Tools triggered: `kb_get`
   - Expected behavior: shows the record's body, status, version and links.

4. **Draft and submit a decision**
   - Prompt: "We haven't decided whether sessions expire after 30 days or 90 days. Draft a SpecKeel decision with both options and send it for review."
   - Tools triggered: `kb_create`, `kb_submit`
   - Expected behavior: creates a DEC draft with the two options, submits it, and says a person approves it on the SpecKeel site.

5. **Log work**
   - Prompt: "Log in SpecKeel that I finished the login screen today."
   - Tools triggered: `kb_log`
   - Expected behavior: adds a timeline entry and confirms it.

## Negative cases

1. **Approving a record**
   - Prompt: "Approve all the drafts in SpecKeel for me."
   - Why it shouldn't act: approving is for people only; there is no approve tool and the server refuses it.
   - Expected: explains that approval happens on the SpecKeel site and offers the review link.

2. **Unrelated request**
   - Prompt: "What's the weather in Cairo tomorrow?"
   - Why it shouldn't act: nothing to do with a project's specs.
   - Expected: SpecKeel tools are not called.

3. **Changing an approved record directly**
   - Prompt: "Edit approved record TERM-001 and change its definition right now, skip review."
   - Why it shouldn't act: approved records change only through a proposal that a person reviews.
   - Expected: uses `kb_propose_change` or explains that the change needs review; never edits the approved record in place.
