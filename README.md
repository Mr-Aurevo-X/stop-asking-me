# stop-asking-me

> **Now part of [agent-aftercare](https://github.com/Mr-Aurevo-X/agent-aftercare)**, one install with five more skills, as `/aftercare:rules`.
> Fixes and new features go there: this version is no longer updated.

**"Shall I commit?" Yes. "Shall I commit?" Yes. "Shall I commit?" ...**

[Français](README.fr.md)

An agent skill that reads your Claude Code history, counts the questions you keep answering the
same way, and drafts the rules that answer them. You approve each one.

```text
312 of your 900 messages answered a question from the agent.    (made-up example)

TOPICS                asked   yes  yes,but   no  other
    commit              41    36        2    1      2   worth a rule
    test                12     5        0    4      3   your answers vary: keep asking
  ! publish             38    35        1    0      2   hard to undo: at most 'ask once for everything'
```

> **Rule 1.** Commit locally without asking once the tests pass. Ask if the change touches files
> you did not work on. *(asked 41 times, 1 no)*

## Why

- **Your own numbers.** Counted from what you really answered, not a list of tips.
- **You decide.** The agent is told to write only the rules you accept, word for word.
- **Never a blank cheque.** For publishing, deleting, sending, paying, installing or security, it
  may group questions but is told never to draft "do it without asking".
- **Shows every no.** That is where a rule has to stop.
- **Local.** One Python file that only reads: no dependency, no network. Your agent does read the
  result, under its own privacy terms.

## Install

Needs Python 3.10+. In Claude Code:

```text
/plugin marketplace add Mr-Aurevo-X/stop-asking-me
/plugin install stop-asking-me@stop-asking-me
```

Then type `/stop-asking-me:rules`, or say *"you ask me too many questions"*.

Just the numbers, without an agent:

```
python skills/rules/scripts/stop_asking_me.py
```

## Limits

- Claude Code only, questions and answers in English or French.
- Topics and yes/no are guessed from words. The agent reads the real answers before drafting.
- A rule makes questions rarer; it does not remove them all. Permission prompts are a separate
  Claude Code setting.
- Claude Code deletes old history, after 30 days by default.

Looking for rules from your *corrections* instead? See
[claude-reflect-system](https://github.com/haddock-development/claude-reflect-system).

How it works: [docs/design.md](docs/design.md). Tests: `python tests/test_stop_asking_me.py`. License: MIT.
