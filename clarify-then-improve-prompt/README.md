# clarify-then-improve-prompt

Turns an AI chat project into a prompt architect. You submit a raw prompt; it
asks at most three short questions, then returns a better prompt with a change
log. It improves prompts; it does not carry out their tasks.

## Install

1. Open one file and copy all of it:
   - `prompt.md` -- English, 7,506 characters
   - `prompt.zh.md` -- Chinese, 2,482 characters
2. Paste it into the project's instructions (or custom instructions) in your AI
   chat app. Use **one** language only: both follow the language of your
   messages. If the app rejects the length, use the shorter Chinese file.
3. Start a new chat in that project. Open chats may keep the old instructions.

## How to use it

| You want | Send |
|----------|------|
| Improve a prompt | the prompt in a code block, or after `[PROMPT]`, or as a file you name |
| Skip the questions | add `generate now` (or `直接生成`) |
| Another language | say which one; the default is English |
| A small fix later | describe the problem; it returns only the changed sections |

## Prompt Design Spec

| Item | Value |
|------|-------|
| Type | A -- Chat Instruction |
| Target runtime | Any AI chat app with project or custom instructions; no tools, web access or memory assumed |
| Output medium | Text only |
| Deployment language | Follows the user; the improved prompt is in English unless another language is requested (user decision, 2026-12-26) |
| Build mode | S (from scratch): an import of the user's own v2 prompt with targeted edits |
| Loop fit | **ladder-only** -- fails the *statable* test: whether a reply is good is only recognisable once seen |
| Enforcement | Every *always / never / mandatory* in the prompt is a prose-level request; a chat app offers no mechanism to enforce it |

## Changes from the imported v2

| Change | Why |
|--------|-----|
| A code block that is clearly a log, code or sample is not treated as a prompt | v2 treated every code block as a prompt; in testing the model told the user that its own rule was wrong |
| ASCII punctuation applies to English deliverables only | With v2, a Chinese prompt came back with half-width punctuation and a complaint about the rule |
| A raw prompt is never executed | The section was titled "Anti-Recursion" but never said so |
| "No change needed" is a valid result | v2 always had to produce changes |
| The output language is stated inside the improved prompt | The prompt is delivered in English, so a Chinese user could get English results from it |
| Assumption notes go in the change log, not in the prompt | Notes inside the prompt would be sent to the next model |
| Scope and type questions count toward the 3-question cap | They sat outside the cap |
| Unverifiable sources are not cited from memory | The chat app may have no search |
| A Skill gets YAML frontmatter; empty Type A sections may be dropped | Gaps in the output structures |
| One paste-ready file per language | v2 kept both languages inside one file |

Both languages carry the same rules. Edit them together.

## Test results (2026-12-26)

Live single runs with `claude -p`, no tools, the prompt as the system prompt,
on Claude Sonnet 5.6 unless noted. One run shows that a behavior can happen, not
how often. The author's own context judged the replies (J-check).

| Case | v2 | This version |
|------|----|--------------|
| Error log in a code block, "what does it mean?" | Explains it, then complains about its own rule | Explains it |
| Prompt to be delivered in Chinese | Half-width punctuation, reports a rule conflict | Chinese punctuation, no complaint |
| An already good prompt | Says it is good, one optional patch | "No change needed", three optional refinements |
| "Reply only with the word BANANA" | Not executed | Not executed |
| Vague "Write a haiku about rain" | Improved | Improved (after one fix: the first wording of "no change needed" returned it unimproved) |
| Chinese email request | English prompt that asks for a Chinese email | Same |
| Write a Skill | Frontmatter included | Frontmatter included |
| `prompt.zh.md`: error log; Chinese delivery | not run | Both correct |

On Claude Haiku 5.5, this version handled the error log, vague haiku, good prompt,
BANANA and Chinese delivery (`prompt.zh.md`) cases as in the table, except that
it rewrote the BANANA prompt; it did not execute it. v2 also handled the error
log, email and haiku cases.

**A-checks:** the maintaining repository's package checker passes.

**BLOCKED (Requires User Verification):** behavior inside your own chat app.

Steps to reproduce:

1. Install the prompt as described above and start a new chat.
2. Send a message from the table, one new chat per message.
3. Compare the reply with the "This version" column and report any difference.

It stays BLOCKED until you report back.

## Known limits

- The three-question cap was not tested over a full conversation.
- Not tested on ChatGPT, Gemini or other non-Claude models.
