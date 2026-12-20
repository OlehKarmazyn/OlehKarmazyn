# Oleh Karmazyn

Product engineer in Katowice. Most of the code in these repositories is written by AI agents. This page is about the part that isn't: how a half-formed idea becomes work an agent can build, and how the result gets checked before it lands.

## From a raw idea to a merged change

<picture><source media="(prefers-color-scheme: dark)" srcset="pipeline-dark.svg"><img src="pipeline-light.svg" width="100%" alt="Raw idea, attack, brief, parallel builders, break, merge. Scouts gather facts for the idea, a second agent attacks it, the brief fans out to several builders, a fresh agent tries to break each result and a defect goes back for a fix. A person sets the direction, approves the plan and accepts the result."></picture>

- **An idea is written down before anything is built.** Cheap scout agents collect facts from the code, each with a file path. The idea keeps three things apart: what was said, what was seen, what is proposed. Then a second agent tries to refute it. "Don't build this" is an allowed answer.
- **The brief is written against the code as it is today.** A small task gets one brief. A large one becomes a map of cards, and each card turns into a brief just before it runs, so it never describes code that doesn't exist yet.
- **Builders run in parallel**, each in its own worktree, starting from a failing test.
- **The agent that wrote the code never checks it.** A fresh agent reads the brief and the diff and tries to show the work isn't done. A defect comes back as a failing test and a fix. If it survives two rounds, a person decides.
- **Merges go in one at a time.** A problem spotted outside the task doesn't get fixed on the side: it goes into a shared inbox of findings, and the repository that owns it picks it up.

### The two skills behind the first steps

The skill files stay private. This is their shape:

| | Raw idea | Brief |
|---|---|---|
| **In** | a conversation, or a bare task | a task, or a raw idea |
| **Steps** | scouts gather facts → the author writes the idea → a second agent attacks it → the author fixes it | read the stack and the project's own rules → pick the weight (small, single, or a program of cards) → write → a validator checks paths, gates and the proof |
| **Out** | a 60–150 line proposal the next agent is free to overturn | a brief another agent can run without asking anything the code could answer |

## One night, from the git log

The first commit of Stage, a desktop engine, is the raw idea itself. 13 December 2026:

| Time | Commit |
|---|---|
| 01:03 | raw idea for the living desktop engine |
| 02:05 | a program map with 23 cards |
| 02:23 | first card merged: workspace, a lint rule, its tests |
| by midnight | 116 merges, 27k lines of code, 23k lines of tests |

Six days later: 48k lines of code and 44k of tests. The repository is private, so this is the timeline instead.

## The projects

Most of them started as something missing from another. They talk to each other: seven expose an MCP server, others call those servers, and agents in any of them can file a finding into one shared inbox.

| Project | What it is | Since | Code | Tests |
|---|---|---|---|---|
| [Corlecti Map](https://map.corlecti.com) | a canvas for notes where people and agents work side by side; open to any AI client over MCP | Jun 2026 | 457k | 376k |
| Cockpit | a canvas for agent sessions on two machines | Dec 2026 | 85k | 89k |
| Corlecti Flow | a small backend an AI chat can build for you: data, tasks, triggers | Mar 2026 | 62k | 112k |
| Corlecti Talk | a speech trainer: read, say it, hear it, say it again | Aug 2026 | 54k | 19k |
| Corlecti | one sign-in and billing for the products | Jun 2026 | 53k | 38k |
| Stage | a living desktop: agent-built pixel scenes on the Mac | Dec 2026 | 48k | 44k |
| Corlecti Time | a time tracker where every action is also an MCP tool | Sep 2026 | 38k | 27k |
| Corlecti Lab | a bench that picks models by running real tasks, with a blind judge | Nov 2026 | 12k | 14k |

Lines are counted on 20 Dec 2026 over tracked files only (`git ls-files`; ts, tsx, js, py, sql, css, html). Test files and test folders are counted separately, and generated folders are left out. Commits aren't counted: when every green step is its own commit, the number says more about the agents than about the work.

## Elsewhere

**Visual Activity, at Visualnet**: a ten-year-old PHP/Symfony platform that cultural centers run on every day: classes, enrolment, payments, invoices, attendance, reports.

- Taken over with no documentation and rebuilt underneath the people using it, without going offline.
- A mobile app on top, from a new API to the React Native client: parents and teachers sign up, pay, check the calendar and get notified.
- The invoicing module, built end to end.
- The ticket process had fallen apart, so it was rebuilt around agents: from Asana straight to a dev server, and most tickets now close in minutes instead of days.

## Live usage

How much AI goes into this, drawn by Corlecti Map from local logs and updated on its own.

<a href="https://map.corlecti.com/p/8THW5lF7XKLI"><picture><source media="(prefers-color-scheme: dark)" srcset="https://map.corlecti.com/p/8THW5lF7XKLI/card.svg?theme=dark&amp;block=cb79db8f-b075-4036-b86a-7e965874fa64"><img src="https://map.corlecti.com/p/8THW5lF7XKLI/card.svg?theme=light&amp;block=cb79db8f-b075-4036-b86a-7e965874fa64" alt="Activity by month"></picture></a>

<a href="https://map.corlecti.com/p/8THW5lF7XKLI"><picture><source media="(prefers-color-scheme: dark)" srcset="https://map.corlecti.com/p/8THW5lF7XKLI/card.svg?theme=dark&amp;block=4a37e38b-d4f4-4f44-acbb-101cf31a7707"><img src="https://map.corlecti.com/p/8THW5lF7XKLI/card.svg?theme=light&amp;block=4a37e38b-d4f4-4f44-acbb-101cf31a7707" alt="Usage by month"></picture></a>

## Contact

Katowice, Poland · [LinkedIn](https://linkedin.com/in/oleh-karmazyn) · [oleh.karmazyn.pl@gmail.com](mailto:oleh.karmazyn.pl@gmail.com)
