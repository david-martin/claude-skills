# claude-skills

A collection of skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

## Skills

### bot-or-not

Analyze content to determine if it was written by a bot, AI agent, or human. Paste a message, PR, issue, or link and get a verdict.

Trigger with: `bot or not`, `is this a bot`, `is this AI`, or paste content and ask if it's genuine.

#### Sample output

```
## 🤖 Bot or Not? 🧑

| Signal | Score | |
|--------|-------|-|
| 🗑️ Uselessness | 4/5 | Restates what the diff already shows |
| 📢 Self-promotion | 1/5 | No links or plugs |
| 🤖 AI smell | 5/5 | "Great refactor! This improves maintainability" on a one-line typo fix |
| 👻 Zero-context contributor | 5/5 | No prior issues, discussions, or comments on the repo |
| 🔁 Generic/template | 4/5 | PR description could apply to any repo |

**Overall: 5/5** 🤖🤖🤖🤖🤖

> 💬 Agent-generated drive-by PR. The description writes a novel about a one-character fix.

### 🔎 Investigation notes
- Account created 3 weeks ago, mass-opened PRs across 12 unrelated repos
- Every PR follows the same template: typo fix + architecture-level description
- No issues filed, no discussions, no responses to maintainer questions
```

---

### simple-review

Interactive guided walkthrough of a document, PR, or pasted content. Breaks it into logical sections, explains each in plain language one at a time, and lets you dig in, ask questions, or bank notes as you go.

Trigger with: `simple review`, `walk me through this`, `review this with me`, or give it a doc/PR link.

#### Sample output

```
This section covers the new rate limiting middleware added in `api/middleware.go`.

It introduces a token-bucket rate limiter keyed by API token, defaulting to
100 requests/minute. When the limit is hit, it returns 429 with a Retry-After
header. The bucket refills at a steady rate rather than resetting on a window
boundary, so well-behaved clients won't see a burst-then-wait pattern.

One thing to flag: the bucket state lives in-memory, so it resets on deploy
and doesn't coordinate across replicas. Fine for a single-instance service,
worth revisiting if this scales horizontally.

4 more sections after this. **next** · **more** · **skip** · **jump to N** · or ask anything.
```

## Installation

Clone this repo and add the path to your Claude Code settings:

```bash
claude config add skills /path/to/claude-skills
```
