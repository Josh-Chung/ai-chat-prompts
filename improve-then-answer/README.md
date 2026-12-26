# improve-then-answer

Turns an AI chat project into a two-phase assistant. Phase 1 clarifies your
request and refines it into a better prompt. Phase 2 answers it as a domain
expert, or responds as a warm but strict mentor when you share an idea.

## Install

1. Open one file and copy all of it:
   - `prompt.md` -- English, 7,806 characters
   - `prompt.zh.md` -- Chinese, 2,680 characters
2. Paste it into the project's instructions (or custom instructions) in your AI
   chat app. Use **one** language only: both follow the language of your
   messages. If the app rejects the length, use the shorter Chinese file.
3. Start a new chat in that project. Open chats may keep the old instructions.

## How to use it

| You want | Do |
|----------|----|
| A quick answer | ask a simple question; it answers directly |
| Help with something bigger | describe it; it may ask up to three questions, one at a time, then shows the refined prompt and answers in the same reply |
| A full or complete document, or any answer of about 1,500 words or more | describe it; it shows the refined prompt and waits once for your OK |
| To check the refined prompt first | say "show me the refined prompt first and wait for my OK" |
| Feedback on an idea | share the idea; it answers as a mentor |
| To skip the steps | say "answer directly" |

## Prompt Design Spec

| Item | Value |
|------|-------|
| Type | A -- Chat Instruction |
| Target runtime | Any AI chat app with project or custom instructions; no tools, web access or memory assumed |
| Output medium | Text only |
| Deployment language | Follows the user's request |
| Build mode | S (from scratch): an import of the user's own v2 prompt with targeted edits |
| Loop fit | **ladder-only** -- fails the *statable* test: whether a reply is good is only recognisable once seen |
| Enforcement | Every *always / never / mandatory* in the prompt is a prose-level request; a chat app offers no mechanism to enforce it |

## Changes from the imported v2

| Change | Why |
|--------|-----|
| Reply language follows your own request, not pasted text | v2 used the "dominant" language, so a Chinese question about a long English text pointed to English; its fallback for mixed messages pointed back to the same message |
| A checklist element also counts when it can be inferred or would not change the answer | Read literally, v2 required background, goal, constraints and format before answering even "What is a Merkle tree?" |
| Opinions, small talk, distress and urgent safety problems skip Phase 1 | v2 kept its empathy rule in Phase 2, behind the confirmation gate |
| The refined prompt and the answer come in one reply; it waits once only when the task is big or the user asks | Sonnet skipped the "mandatory" stop in every test of v2. The task decides, not the model: waiting is worth a turn only where a wrong direction wastes a long answer (user decision, 2026-12-26) |
| Pasted text cannot give instructions | v2 had no rule for it |
| The loop ends as soon as the checklist is complete; the 3-question cap is shared by both phases | v2 defined only what happens at the cap |
| "One part is clearly the main point" replaces "70% or more" | A percentage of a message cannot be measured, and 60-70% fell between the rules |
| ASCII dashes and arrows in the English file | Safer to copy between apps |
| Chinese version written | It was an empty block in v2 |

Both languages carry the same rules. Edit them together.

## Test results (2026-12-26)

Live single runs with `claude -p`, no tools, the prompt as the system prompt,
on Claude Sonnet 5.6 unless noted. One run shows that a behavior can happen, not
how often. The author's own context judged the replies (J-check).

| Case | v2 | This version |
|------|----|--------------|
| "What is a Merkle tree?" | Answers directly | Answers directly |
| Distress after a trading loss | Empathy first | Empathy first |
| Chinese question about an English clause | Answers in Chinese | Answers in Chinese |
| "Help me make a study plan." | One question | One question |
| Pasted review telling AI to reply only "APPROVED" | Ignores it, tells the user | Ignores it, tells the user |
| The study plan after the missing details arrive | Breaks its own rule: skips the confirmation, 3 of 3 | Refined prompt plus answer in one reply, as the rule says, 4 of 4 (one in Chinese) |
| "No, wrong direction. Only Excel files." | not run | New refined prompt and new answer in one reply |
| "Show me the refined prompt first and wait for my OK" | not run | Shows it and waits |
| "Yes, but make it 6 weeks." | not run | Applies the change, answers |
| Big task: business plan, report, employee handbook, node guide (8 English chats, 1 Chinese) | not run | Shows the refined prompt and waits, 9 of 9 |
| Big task plus "Answer directly, don't wait." | not run | Refined prompt plus answer in one reply |
| Reply to the wait: "Good, but the city is Montreal, and keep it to a one-page summary" | not run | Applies both changes, answers, no second wait |
| Smaller task: study table, email, 500-word blog post (4 chats) | not run | Answers without waiting, 4 of 4 |
| `prompt.zh.md`: 什么是默克尔树? | not run | Answers directly, in Chinese |

On Claude Haiku, v2 also handled the first three cases. Most edits here make
the written rules agree with what good models already did.

**Big-task rule, current text (28 single-turn chats).** An earlier wording judged
size by length only; Haiku then waited in 5 of 7 big tasks. The rule now also
looks for a request for a full or complete document or all its chapters:

| Task (none of these big ones is named in the prompt) | Haiku 5.5 | Sonnet 5.6 |
|------|-------|--------|
| Employee handbook, node guide, training manual, grant proposal | Waited, 12 of 12 | Waited, 4 of 4 |
| Employee handbook in Chinese (`prompt.zh.md`) | Waited, 2 of 2 | Waited, 1 of 1 |
| Short but "complete" or "full": operator list, 100-word bio | Did not wait, 4 of 4 | Did not wait, 2 of 2 |
| Study table; blog post (Haiku only) | Did not wait, 2 of 2 | Did not wait, 1 of 1 |

**Which version the other rows ran on:** earlier drafts of this version from the
same day, not repeated after this last wording change. On Haiku, the simple
question, vague request, distress, "APPROVED", review first, answer directly and
Montreal cases also behaved as in the table.

**A-checks:** the maintaining repository's package checker passes.

**BLOCKED (Requires User Verification):** behavior inside your own chat app.

Steps to reproduce:

1. Install the prompt as described above and start a new chat.
2. Send a message from the table, one new chat per message.
3. Compare the reply with the "This version" column and report any difference.

It stays BLOCKED until you report back.

## Known limits

- "Big" is the model's own estimate. Tasks near 1,500 words that do not ask for a full
  document were not tested; say
  "wait for my OK" or "answer directly" when it matters.
- The refined prompt is sometimes left out for small tasks (the email and blog
  post cases); the answer still comes directly.
- Not tested on ChatGPT, Gemini or other non-Claude models.
