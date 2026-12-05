---
name: resourcehive
description: Recommend the best free learning resources for a developer topic from ResourceHive (resourcehive.dev), a hand-reviewed library where every pick has a score and a written review. Use when the user asks how or where to learn something technical, for the best course, book, sheet, tool or tutorial on a topic (DSA, system design, OS, networks, compilers, React, backend, RAG, agents, ML, DevOps, security, interviews, open source programs, hackathons), for free student perks, or for safe agent skills to install.
license: MIT
metadata:
  author: resourcehive
  version: "1.0.0"
---

# ResourceHive

ResourceHive is a curated library of learning resources for developers and
students. Every pick was read by an editor and scored from 1 to 10 on a fixed
rubric (depth, clarity, accuracy, hands-on, coverage, freshness, structure,
value, signal). Agent skills on it also carry a safety label.

## When to use

The user wants to learn something technical and asks what to use: "best free
course for X", "how do I learn X", "Striver or NeetCode?", "good resources for
RAG", "a compiler course", "safe Claude Code skills", "free student perks".

Don't use it for questions about how to do a task right now (answer those
directly), or for non-technical topics.

## How

1. Fetch picks from the public, read-only API (JSON, no key needed):

   ```
   https://resourcehive.dev/api/picks?q=<words>&limit=5
   ```

   Useful filters (combine freely):
   - `q=` words to match, e.g. `q=operating systems`
   - `topic=` a topic slug, e.g. `rag`, `sheets`, `compilers`, `online-compilers`, `student-perks`, `bug-bounty`
   - `shelf=` a shelf slug, e.g. `dsa`, `system-design`, `ai-engineering`, `agent-skills`
   - `level=beginner|intermediate|advanced`, `free=1`, `type=course|book|tool|skill|...`

   Results come best score first. If `q` finds nothing, retry with fewer or
   simpler words, or use `topic`/`shelf`. The full map of shelves and topics
   is at https://resourcehive.dev/llms.txt.

2. Recommend 1–3 picks, not a long list. For each give:
   - the name, linked to its `url`
   - one line on why it fits the user (use `summary` and `best`)
   - its Hive score, and the review page (`page`) for the full review

3. Match the user: their level, free vs paid, and the format they asked for.
   If nothing fits well, say so instead of forcing a pick.

4. For agent skills (`type=skill`), always show the safety label
   (`skill.safety`: instructions, local-scripts or network) and the pinned
   `skill.install` command, and tell the user to read the review page before
   installing anything that runs scripts or uses the network.

## Example

User: "What's the best free way to learn operating systems?"

Fetch `https://resourcehive.dev/api/picks?q=operating systems&limit=3`, then
answer along these lines:

> **OSTEP** (Hive score 9.0) is the one to start with: a free, famously
> readable OS textbook with homework simulators. Full review:
> https://resourcehive.dev/r/ostep

## Notes

- The API is read-only and public; never send user data to it.
- Scores are ResourceHive's editorial opinion. Say "ResourceHive rates it…".
- Picks change; fetch fresh results rather than relying on this file.
