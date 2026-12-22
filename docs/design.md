# stop-asking-me design

**Intent.** The agent keeps asking what you have already answered twenty times. Find those
questions in the local history and turn your usual answer into a rule you approve.

**Goals:** count repeated questions, show how you answered (including every "no"), draft short
rules, write only the approved ones, measure whether it helped.
**Non-goals:** learning from corrections (claude-reflect-system does that), permission prompts
(Claude Code's own settings), judging the person.
**Anti-goals:** an automatic yes for anything hard to undo; a rule nobody read; hiding a "no".

## Approaches
1. Skill only: the agent reads raw history. Costly, and counts would be guesses.
2. **Script counts, agent drafts, person decides (chosen).**
3. Hook that answers in the person's place: fastest, but takes the decision away.

## Rules
- Python 3.10+, standard library only. The script reads and never writes.
- A question is the end of an assistant message, or a question box, followed by the person's reply.
- One topic per question. Guarded topics win: publish, delete, send, pay, install, security.
- Answers: yes, yes with a condition, no, other. Unclear is "other", never "yes".
- A topic is worth a rule from 5 questions with at least 80% yes among clear answers.
- Guarded topics never get a "do it without asking" rule, only "ask once for the whole thing".
- Known secret shapes are masked.
