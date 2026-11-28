# Results

All numbers come from the factory's own records. Cost is the API-equivalent price of the agent
runs. Human time is estimated from the number of human touches.

## One week of real work

A week in which the factory mostly worked on its own codebase (Python, a test suite of about 600
tests, CI on Linux and Windows):

| | |
|---|---|
| Pull requests shipped (merged) | 19 |
| Agent cost per merged PR | $5.94 |
| Median time from request to PR ready for review | 31 minutes |
| Median time from request to merge | 2.2 hours |
| Human touches per item | 2.7 |
| Items that needed only the merge | 21% |
| Agent cost for the week | $120 |
| Estimated human time | 742 minutes |

Human touches over those 19 items: 19 merges, 12 spec answers, 9 spec approvals, 8 change requests,
6 go-aheads, 1 unblock.

Where the agent money went:

| Stage | Runs | Cost |
|---|---|---|
| implement | 34 | $79.57 |
| review | 19 | $13.12 |
| spec | 19 | $12.75 |
| triage | 18 | $6.98 |
| improve and its replays | 5 | $4.48 |
| foreman | 18 | $1.62 |
| onboarding | 2 | $1.54 |
| judges | 45 | $0.32 |
| local tests | 27 | $0 |

Judges: 22 of 27 PRs passed task compliance, and 14 of 18 reviews passed review quality.

Human time costs far more than the agents. In the first measured week, people cost about $302
against $10 of agent runs, and reviewing and merging took 160 of the 242 human minutes. So the
biggest gains are in what the hand-off gives the reviewer, not in cheaper agent runs.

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

What version 0.1.1 doesn't do yet:

- Verify runs the project's tests, but not the spec's own validation commands.
- Sending CI failures back to the implement agent is built and tested, but not yet proven on a live
  failure.
- There is no web UI. Work is seen through GitHub and the command line.
- The review-quality judge scores a review against the final diff, not the commit it reviewed.
- Commit messages written by agents can still close the wrong issue on merge (PR text is already
  guarded).
- A `sf sync` run by hand can remove a worktree under a running work unit.
- A change request made at the spec stage makes the factory post "nothing to revise" after the code
  is handed off on the same PR.
- The factory is meant for private repositories: it doesn't yet filter comments by collaborator or
  cap total spend (see [Safety](safety.md#known-limits)).
