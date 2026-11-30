# Software Factory

A self-hosted software factory that takes a GitHub issue to a pull request that is ready for a human
to review. AI agents (Claude Code, run headless) do the work: triage, spec, implement, review, test.
A plain Python program decides what happens next. A person decides what gets built and merges every
change. It runs as one service on your own machine or server, with one config file and a local
database, and needs no cloud service of its own.

This repository is a showcase: documentation and real examples. The factory's source code isn't
published.

```mermaid
flowchart LR
    classDef you fill:#fde68a,stroke:#b45309,color:#1f2937
    classDef agent fill:#c7d2fe,stroke:#4338ca,color:#1f2937
    classDef code fill:#e5e7eb,stroke:#4b5563,color:#1f2937

    I([You label an issue sf:ready]):::you --> T(Triage):::agent
    T -->|small and safe| IM(Implement):::agent
    T -->|needs decisions| S(Spec):::agent
    S --> SA([You approve the spec PR]):::you
    SA --> IM
    T -->|unclear| Q([You answer questions]):::you
    Q --> T
    IM --> R(Review):::agent
    R --> V[Tests, run by the factory]:::code
    V --> CI[Draft PR, CI]:::code
    CI -->|green| H[Ready for review]:::code
    H --> HR([You review]):::you
    HR -->|request changes| IM
    HR -->|merge| D[Done]:::code
```

Yellow is you, blue is an agent, grey is the factory's own code. Every yellow step is a decision
the factory can't make for you.

```mermaid
flowchart LR
    classDef you fill:#fde68a,stroke:#b45309,color:#1f2937
    classDef agent fill:#c7d2fe,stroke:#4338ca,color:#1f2937
    classDef code fill:#e5e7eb,stroke:#4b5563,color:#1f2937

    You([You]):::you -->|issues, answers,<br/>reviews, merges| GH[(GitHub)]:::code
    GH <-->|bot account| F
    subgraph Host[Your machine or server]
        F[Factory service<br/>routing, guards, tests, PRs]:::code
        DB[(Work items,<br/>runs, costs)]:::code
        C(Throwaway container:<br/>agent on a private clone):::agent
        HC[Health check]:::code
        F --- DB
        F -->|one brief per stage| C
        C -->|result, commits| F
        HC -.->|watches| F
    end
    C -.-> CL(Claude):::agent
    style Host fill:none,stroke:#9ca3af,stroke-dasharray:4 4
```

Only the factory talks to GitHub, as a bot account. Agents get a brief and a private clone in a
container, with no GitHub token, and hand back a structured result and commits that the factory
checks before it pushes anything.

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

From the factory's report for one day, November 28, 2026, on three pilot projects at once (an
Angular front end, a Java / Spring Boot back end, and a new Python web app built from an empty
repository):

| | |
|---|---|
| Pull requests shipped (merged) | 72 |
| Agent cost per merged PR | $2.88 (API-equivalent, over the item's life) |
| Median time from request to PR ready for review | 31 minutes |
| Median time from request to merge | 50 minutes |
| Human touches per item (answers, approvals, change requests, merges) | 2.3 |
| Items that needed only the merge | 22% |
| Task-compliance judge: PRs that met the request | 62 of 85 judgements (73%) |
| Estimated people cost against agent cost | about 13 to 1 ($2,871 against $227) |

On the demo project, a small Java service:
- Easy bugs were fixed in about 40 seconds for $0.22–$0.48 per run.
- A bug filed with only a label went from issue to a PR ready for review in about 4 minutes, for
  $1.51, with no human action until the merge.
- A reservations feature went through 7 spec questions, a spec with 22 validation criteria, and
  then a change of +1,803 lines across 29 files with 76 tests, CI green, for $3.51 in agent runs.

More in [Results](docs/results.md).

## Status

Version 0.1.3. It runs unattended as a service on Linux (systemd) and Windows (Task Scheduler),
with health alerts and daily backups. What changed in 0.1.3: the factory cleans up after finished
work (worktrees, branches, old logs, sandboxes, unused images and build cache), and a round of fixes
for items stuck after a restart or a GitHub error, change requests, the judges, and Windows hosts.
Version 0.1.2 made it pause before the Claude usage limit and resume after the reset, and 0.1.1
added a per-project cap on parallel work (see [Running it](docs/running-it.md#parallel-work)).
Container isolation works with Docker or Podman on Linux and Windows. macOS isn't supported in
container mode. Known limits are listed in [Results](docs/results.md#known-limits).

## Documentation

- [How it works](docs/how-it-works.md): the pipeline stage by stage, states, labels, project packs,
  and the improvement loop.
- [Examples](docs/examples.md): real output from a demo project.
- [Safety](docs/safety.md): guardrails and container isolation.
- [Running it](docs/running-it.md): parallel work, running unattended, health, backups, cleanup
  and measuring.
- [Results](docs/results.md): what was measured, and the known limits.

## Built with

The agents are [Claude Code](https://claude.com/claude-code).
