# Results

All numbers come from the factory's own records. Cost is the API-equivalent price of the agent
runs. Human time is estimated from the number of human touches.

## One week on four projects

The weekly report for November 22–29, 2026. The factory worked on its own codebase and on three
pilot projects at once, with several work units in parallel (up to 12 by the end of the week):

- **The factory itself:** Python, a test suite of about 650 tests, CI on Linux and Windows.
- **An existing Angular front end:** a Storybook, a design-system redesign in phases, and bug
  fixes.
- **An existing Java / Spring Boot back end:** security and multi-tenancy fixes, integration tests,
  and an AWS SDK migration. Its integration tests need Docker, so they run only in CI.
- **A new Python web app, built from an empty repository** one planned story at a time.

| | |
|---|---|
| Pull requests shipped (merged) | 108 |
| Agent cost per merged PR | $3.58 |
| Median time from request to PR ready for review | 30 minutes |
| Median time from request to merge | 57 minutes |
| Human touches per item | 2.4 |
| Items that needed only the merge | 20% (22 of 108) |
| Agent cost for the week | $395 |
| Estimated people cost | $4,531 (3,625 minutes) |
| Efficiency: shipped per $100 of agent and people cost | 2.2 |

By project:

| Project | Shipped | Only the merge | Agent cost per PR | To hand-off (median) | Request → merge (median) |
|---|---|---|---|---|---|
| The factory (Python) | 20 | 4 | $5.76 | 30 m | 2.1 h |
| Angular front end | 44 | 12 | $2.75 | 34 m | 38 m |
| Java back end | 30 | 6 | $3.09 | 30 m | 2.7 h |
| New Python app | 14 | 0 | $4.14 | 12 m | 26 m |

The new app's stories were each released with the `sf:go` label, which counts as a touch, so none
of them needed "only the merge".

Where people were needed:

| Touch | Count | Estimated minutes |
|---|---|---|
| review + merge | 108 | 2,160 |
| spec approval | 35 | 525 |
| spec answers and comments | 38 | 380 |
| request changes | 25 | 250 |
| unblock a stop | 14 | 210 |
| `sf:go` label | 45 | 90 |
| triage answers | 2 | 10 |

Where the agent money and time went:

| Stage | Runs | Cost | Agent time |
|---|---|---|---|
| implement | 182 | $254 | 23 h |
| review | 135 | $58.85 | 18 h |
| spec | 71 | $41.26 | 1.9 h |
| triage | 104 | $27.77 | 1.1 h |
| foreman | 109 | $6.10 | 7 m |
| evaluations | 4 | $4.00 | 21 m |
| onboarding | 3 | $1.99 | 10 m |
| judges | 248 | $1.25 | 42 m |
| improve | 1 | $0.48 | 1 m |
| local tests | 152 | $0 | 10 h |

Quality, from the judges (an item can be judged more than once, for example after a revision):

| Judge | Judged | Passed | Average score |
|---|---|---|---|
| task-compliance: did the PR do what was asked | 133 | 101 (76%) | 0.88 |
| review-quality: were the review agent's findings actionable | 108 | 90 (83%) | 0.84 |

### Stops and failures

The report lists every run that failed and every stop that asked a person for help. There were 40
in the week:

| Cause | Count | What happened next |
|---|---|---|
| The Claude usage limit, all within half an hour on one morning | 24 | Retried after the reset. Since version 0.1.2 the factory pauses before the limit and resumes by itself. |
| A factory restart during a run | 5 | Retried by hand. |
| A run timed out after 30 minutes | 4 | Retried. |
| Fixing CI: the failure was in the PR description's format, or a stale log | 4 | Fixed by hand. |
| The agent stopped and asked: a spec too large for one run, a dependency conflict | 3 | The spec was split into four slices; the dependency recipe was worked out and added to the project's rules. |

Each one either stopped the item with a comment saying why, or failed the run and left the item
to be retried; none was handed off as if it had succeeded.

### People cost more than agents

People cost about 11 times as much as the agent runs ($4,531 against $395), and review and merge
took 2,160 of the 3,625 human minutes. In the first measured week it was $302 against $10, with
160 of 242 minutes in review. So the biggest gains are still in what the hand-off gives the
reviewer, not in cheaper agent runs.

On the three pilot projects, the owner delegated most reviews, spec approvals and merges to a
supervising Claude Code session, which got an independent review from a second model before each
merge. The factory counts those as human touches all the same, so the people cost is the price the
factory assumes for a touch, not time a person actually spent.

### Compared with an earlier week

An earlier week in which the factory worked mostly on its own codebase: 19 PRs, $5.94 agent cost
per PR, a median of 31 minutes to hand-off and 2.2 hours to merge, 2.7 human touches per item, and
21% that needed only the merge. The time to hand-off and the share of items that needed only the
merge held steady with five times the work on four codebases. The factory's own PRs cost about the
same as before ($5.76); the pilot projects' PRs cost $2.75–$4.14.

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
