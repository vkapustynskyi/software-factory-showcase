# Software Factory

A small software factory that takes a GitHub issue to a pull request that is ready for a human to
review. AI agents (Claude Code, run headless) do the work: triage, spec, implement, review, test.
A plain Python program decides what happens next. A person decides what gets built and merges every
change.

This repository is a showcase: documentation and real examples. The factory's source code isn't
published.

```mermaid
flowchart LR
    I[Issue labelled sf:ready] --> T[Triage]
    T -->|small and safe| IM[Implement]
    T -->|needs decisions| S[Spec PR]
    S -->|human approves| IM
    T -->|unclear| Q[Questions on the issue]
    Q -->|human answers| T
    IM --> R[Review agent]
    R --> V[Tests, run by the factory]
    V --> CI[Draft PR, CI]
    CI -->|green| H[Ready for review]
    H -->|request changes| IM
    H -->|human merges| D[Done]
```

## What it does

- **Watches GitHub.** Label an issue `sf:ready` and the factory picks it up within a minute.
- **Triages.** An agent reads the issue and the code, then says what the problem is, where it
  lives, and when it's done. Small, clear, low-risk work goes straight to implementation. Work with
  open product questions goes to a spec. Unclear requests get questions; out-of-scope ones are
  parked.
- **Writes specs, asking first.** For a feature with open decisions, an agent asks one batched round
  of questions, each with options and a recommendation, then opens a spec PR. Nothing is built until
  a human approves the spec.
- **Implements, reviews and tests.** One agent writes the change and its tests. A second agent
  reviews it adversarially. The factory runs the project's tests itself rather than trusting the
  agent, then waits for CI.
- **Hands off.** The PR is marked ready for review with a summary: what the review found, the test
  and CI results, and the cost. Request changes and the factory revises it and replies to each
  comment.
- **Learns.** Corrections from human reviews become proposed lessons for the agents, which a human
  approves or rejects.

See [How it works](docs/how-it-works.md) for each stage, and [Examples](docs/examples.md) for real
triage comments, spec questions and hand-offs from a demo project.

## Design principles

- **Code decides, agents think.** Each stage starts one agent with a written brief and a narrow set
  of tools. The agent returns structured JSON. Routing, pushing, opening PRs and every safety check
  are ordinary code.
- **A human merges.** The factory never merges, never approves a spec on anyone's behalf, and never
  hands a human a draft PR.
- **Agents hold no credentials.** Agents get no GitHub token and no API key. Only the factory pushes,
  as a bot account.
- **Agents run in containers.** Every agent run, and every test or build command, runs in a
  throwaway container on a private clone. It can't see the host's home folder, credentials or the
  factory's data. See [Safety](docs/safety.md).
- **Project-agnostic.** Nothing about a project lives in the factory. Each project gets a *pack*
  (commands, protected and high-risk paths, rules, context) that its owner approves.
- **Measured.** Every run is recorded with its cost and duration. The factory reports what it
  shipped, the cost per PR, how often it needed a person, and how its judges scored the work.

## Results so far

From the factory's weekly report for November 22–29, 2026: one week on four codebases at once,
its own (Python) and three pilot projects (an Angular front end, a Java / Spring Boot back end, and
a new Python web app built from an empty repository):

| | |
|---|---|
| Pull requests shipped (merged) | 108 |
| Agent cost per merged PR | $3.58 (API-equivalent, over the item's life) |
| Median time from request to PR ready for review | 30 minutes |
| Median time from request to merge | 57 minutes |
| Human touches per item (answers, approvals, change requests, merges) | 2.4 |
| Items that needed only the merge | 20% |
| Task-compliance judge: PRs that met the request | 101 of 133 judgements (76%) |
| Estimated people cost against agent cost | about 11 to 1 ($4,531 against $395) |

On the demo project, a small Java service:
- Easy bugs were fixed in about 40 seconds for $0.22–$0.48 per run.
- A bug filed with only a label went from issue to a PR ready for review in about 4 minutes, for
  $1.51, with no human action until the merge.
- A reservations feature went through 7 spec questions, a spec with 22 validation criteria, and
  then a change of +1,803 lines across 29 files with 76 tests, CI green, for $3.51 in agent runs.

More in [Results](docs/results.md).

## Status

Version 0.1.2. It runs unattended as a service on Linux (systemd) and Windows (Task Scheduler),
with health alerts and daily backups. What changed in 0.1.2: the factory pauses before the Claude
usage limit instead of failing work, and resumes by itself after the reset. Version 0.1.1 added a
per-project cap on parallel work (see [Running it](docs/running-it.md#parallel-work)). Container
isolation works with Docker or Podman on Linux and Windows. macOS isn't supported in container
mode. Known limits are listed in [Results](docs/results.md#known-limits).

## Documentation

- [How it works](docs/how-it-works.md): the pipeline stage by stage, states, labels, project packs,
  and the improvement loop.
- [Examples](docs/examples.md): real output from a demo project.
- [Safety](docs/safety.md): guardrails and container isolation.
- [Running it](docs/running-it.md): parallel work, running unattended, health, backups and
  measuring.
- [Results](docs/results.md): what was measured, and the known limits.

## Built with

The agents are [Claude Code](https://claude.com/claude-code).
