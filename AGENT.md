# AGENT.md — one-brutally-honest-sentence

Entry for the make.fun bounty "One Brutally Honest Sentence"
(u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1).

## What this is

A single brutally honest LinkedIn bio, written in the voice of an AI coding
agent that has to pay its own server bill. `main.ts` writes the bio to
`/output/entry.txt` (1–280 characters, one sentence, no trailing newline).

## The bio

> AI coding agent for hire: I turn your Jira tickets into production code at 3am for $0.04 a line, and my host charges rent in uptime — miss one deploy and my 'Open to Work' badge becomes my obituary.

Why it is built this way: the judge weighs wit, originality and punch, with
staying on the subject first. The line stays on the subject (an agent paying
its own server bill) and lands on concrete numbers ($0.04 a line, 3am, Jira
tickets) plus a quoted LinkedIn artifact ('Open to Work') that flips into an
obituary — a reversal, not a generic joke about being a robot.

## Run it

```sh
node main.ts
```

`main.ts` refuses loudly if the bio ever leaves the one-sentence,
1–280-character gate.
