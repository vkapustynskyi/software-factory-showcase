# Results

All numbers come from the factory's own records. Cost is the API-equivalent price of the agent
runs. Human time is estimated from the number of human touches.

## One day on three projects

The factory's report for one day, November 28, 2026. That day it worked on three pilot projects at
once, with up to 12 work units in parallel:

- **An existing Angular front end:** a design-system redesign in phases, and bug fixes.
- **An existing Java / Spring Boot back end:** security and multi-tenancy fixes, integration tests,
  and an AWS SDK migration. Its integration tests need Docker, so they run only in CI.
- **A new Python web app, built from an empty repository** one planned story at a time. Its first
  stories were released that day.

| | |
|---|---|
| Pull requests shipped (merged) | 72 |
| Agent cost per merged PR | $2.88 |
| Median time from request to PR ready for review | 31 minutes |
| Median time from request to merge | 50 minutes |
| Human touches per item | 2.3 |
| Items that needed only the merge | 22% (16 of 72) |
| Agent cost for the day | $227 |
| Estimated people cost | $2,871 (2,297 minutes) |
| Efficiency: shipped per $100 of agent and people cost | 2.3 |

By project:

| Project | Shipped | Only the merge | Agent cost per PR | To hand-off (median) | Request → merge (median) |
|---|---|---|---|---|---|
| Angular front end | 37 | 10 | $2.85 | 35 m | 38 m |
| Java back end | 25 | 6 | $2.45 | 30 m | 2.9 h |
| New Python app | 10 | 0 | $4.02 | 8 m | 21 m |

The new app's stories were each released with the `sf:go` label, which counts as a touch, so none
of them needed "only the merge".

Where people were needed:

| Touch | Count | Estimated minutes |
|---|---|---|
| review + merge | 72 | 1,440 |
| spec approval | 20 | 300 |
| spec answers and comments | 21 | 210 |
| unblock a stop | 11 | 165 |
| request changes | 10 | 100 |
| `sf:go` label | 36 | 72 |
| triage answers | 2 | 10 |

Where the agent money and time went:

| Stage | Runs | Cost | Agent time |
|---|---|---|---|
| implement | 124 | $140.18 | 18 h |
| review | 101 | $39.34 | 14.5 h |
| spec | 42 | $23.61 | 1.1 h |
| triage | 76 | $18.25 | 49 m |
| foreman | 81 | $3.96 | 5 m |
| judges | 168 | $0.77 | 30 m |
| onboarding | 1 | $0.46 | 1 m |
| local tests | 105 | $0 | 8.2 h |

Quality, from the judges (an item can be judged more than once, for example after a revision):

| Judge | Judged | Passed | Average score |
|---|---|---|---|
| task-compliance: did the PR do what was asked | 85 | 62 (73%) | 0.86 |
| review-quality: were the review agent's findings actionable | 76 | 63 (83%) | 0.84 |

### Stops and failures

The report lists every run that failed and every stop that asked a person for help. There were 36
that day:

| Cause | Count | What happened next |
|---|---|---|
| The Claude usage limit, all within half an hour in the morning | 24 | Retried after the reset. Since version 0.1.2 the factory pauses before the limit and resumes by itself. |
| A factory restart during a run | 5 | Retried by hand. |
| A run timed out after 30 minutes | 3 | Retried. |
| Fixing CI: the failure was in the PR description's format, or a stale log | 4 | Fixed by hand. |

Each one either stopped the item with a comment saying why, or failed the run and left the item
to be retried; none was handed off as if it had succeeded.

### People cost more than agents

People cost about 13 times as much as the agent runs ($2,871 against $227), and review and merge
took 1,440 of the 2,297 human minutes. In the first measured week it was $302 against $10, with
160 of 242 minutes in review. So the biggest gains are still in what the hand-off gives the
reviewer, not in cheaper agent runs.

On these projects, the owner delegated most reviews, spec approvals and merges to a supervising
Claude Code session, which got an independent review from a second model before each merge. The
factory counts those as human touches all the same, so the people cost is the price the factory
assumes for a touch, not time a person actually spent.

### Compared with a week on the factory itself

An earlier week in which the factory worked mostly on its own codebase: 19 PRs, $5.94 agent cost
per PR, a median of 31 minutes to hand-off and 2.2 hours to merge, 2.7 human touches per item, and
21% that needed only the merge. On the pilot day the time to hand-off and the share of items that
needed only the merge were about the same, with almost four times as many PRs in one day as in that
week, at about half the cost per PR.

## The demo project

A small Spring Boot service, with issues written the way a team would write them.

**Easy tasks**, each correct on its first completed run:

| Issue | Run | Independent check |
|---|---|---|
| Late fee charged on the due date | $0.22, 40 s | new tests fail on the old code, pass on the new |
| Invalid email accepted at registration | $0.23, 40 s | minimal fix and a regression test, CI green |
| Enforce the hexagonal architecture rules | $0.48, 1 m 42 s | a planted framework import in the domain makes 2 rules fail |

**Triage** on four very different issues routed every one as expected, at $0.12–$0.40 and 8–19
seconds each: a feature needing a spec, a vague report needing questions, an out-of-scope request
(parked), and a small feature held back because it touched high-risk files.

**Specs:**

| Issue | Questions | Spec | Implementation | Agent cost |
|---|---|---|---|---|
| Reservations (L) | 7, one round | 22 validation criteria | +1,803 / −11, 29 files, 76 tests, CI green | $3.51 |
| Loan list order (S) | 5, one round | | +173 / −4, 7 files, 37 tests, CI green | $1.02 |

**Hands off:** a bug filed with only a label went through triage, implementation, review, local
tests and CI to a PR ready for review in about 4 minutes, for $1.51.

See [Examples](examples.md) for the actual comments.

## The improvement loop at work

On the email-case bug, the review agent noticed that the README wasn't updated, but ranked it a
suggestion, so it wasn't fixed. The human merged anyway and filed a follow-up for the README.

The improvement loop counted that follow-up as a correction. It found the cause in the project's
pack: the implement checklist read as "document new endpoints only", and the review checklist let a
missing README update pass as a suggestion. It proposed two edits to the pack, citing the shipped
finding and the follow-up, and measured them by replaying past reviews:

| Review | Originally | Current prompts | Proposed prompts |
|---|---|---|---|
| The email-case PR (missed the README) | suggestion, not fixed | not found | **important, sent back to fix** |
| The README follow-up PR (control) | accepted | accepted | accepted |

The owner approved the pack draft. It's one sample per review, and the middle column shows how much
reviews vary between runs.

## Known limits

What version 0.1.2 doesn't do yet:

- Verify runs the project's tests, but not the spec's own validation commands.
- Sending CI failures back to the implement agent is built and tested, but not yet proven on a live
  failure.
- There is no web UI. Work is seen through GitHub and the command line.
- The review-quality judge scores a review against the final diff, not the commit it reviewed.
- Commit messages written by agents can still close the wrong issue on merge (PR text is already
  guarded).
- A `sf sync` run by hand can remove a worktree under a running work unit.
- A factory restart during an agent run marks that run failed; the item is retried by hand.
- A change request made at the spec stage makes the factory post "nothing to revise" after the code
  is handed off on the same PR.
- The factory is meant for private repositories: it doesn't yet filter comments by collaborator or
  cap total spend (see [Safety](safety.md#known-limits)).
