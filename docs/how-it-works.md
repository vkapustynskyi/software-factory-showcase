# How it works

The factory is a deterministic Python program that moves each request through fixed stages. In each
stage it starts one AI agent with a written brief and a narrow set of tools. The agent does the
thinking and returns a structured result. The factory decides what happens next, in code. Agents
never push, never open PRs, never merge, and never decide routing. GitHub is where people see and
steer the work: issue comments, labels and pull requests.

```mermaid
flowchart LR
    classDef you fill:#fde68a,stroke:#b45309,color:#1f2937
    classDef agent fill:#c7d2fe,stroke:#4338ca,color:#1f2937
    classDef code fill:#e5e7eb,stroke:#4b5563,color:#1f2937

    I([You label an issue sf:ready]):::you --> FM(Foreman):::agent
    FM -->|trivial| IM
    FM -->|when in doubt| T(Triage):::agent
    T -->|needs info| Q([You answer questions]):::you
    Q --> T
    T -->|needs a spec| S(Spec):::agent
    S -->|questions| SQ([You answer]):::you
    SQ --> S
    S --> SP[Spec PR]:::code
    SP --> SA([You approve the spec]):::you
    SA --> IM
    T -->|small and safe| IM(Implement):::agent
    T -->|automatable, held| G([You add sf:go]):::you
    G --> IM
    T -->|park| P[Parked]:::code
    IM --> R(Review):::agent
    R -->|clear findings| IM2(Implement fixes):::agent
    IM2 --> V
    R --> V[Tests, run by the factory]:::code
    V --> D[Draft PR, wait for CI]:::code
    D -->|CI fails| F(Implement fixes):::agent
    F --> V
    D -->|CI green| H[Hand-off: PR ready for review]:::code
    H --> HR([You review]):::you
    HR -->|Request changes| RV(Revise):::agent
    RV --> V
    HR -->|merge| DONE[Done, issue closed]:::code
```

Yellow is you, blue is an agent, grey is the factory's own code. Every arrow is decided by code: an
agent's result is an input to the routing, never the routing itself.

The same flow for one feature, by who does what. Only the factory touches GitHub:

```mermaid
sequenceDiagram
    actor You
    participant GH as GitHub
    participant F as Factory (code)
    participant A as Agents (in containers)
    You->>GH: Label the issue sf:ready
    F->>GH: Poll, pick it up
    F->>A: Triage brief
    A-->>F: Outcome: needs a spec
    F->>GH: Triage comment and labels
    F->>A: Spec brief
    A-->>F: Questions, with options and a recommendation
    F->>GH: Post the questions
    You->>GH: Answer
    F->>A: The answers
    A-->>F: Spec files
    F->>GH: Push, open the spec PR
    You->>GH: Approve the spec
    F->>A: Implement brief
    A-->>F: Commits and tests
    F->>A: Review brief
    A-->>F: Findings
    F->>F: Guard the paths, run the tests
    F->>GH: Push the code to the same PR, a draft until CI
    GH-->>F: CI green
    F->>GH: Ready for review, hand-off comment
    You->>GH: Merge
```

## 1. Intake and the foreman

The factory checks every configured repository once a minute for open issues with the intake label
(`sf:ready` by default). A task can also be started from the command line.

A quick, read-only foreman agent looks at each new request first. The rule is "skip triage for
trivial work; when in doubt, triage". A request goes straight to implementation only when the
foreman is confident, names the files it expects to touch, and none of them is in the project's
protected or high-risk areas.

## 2. Triage

The triage agent reads the issue, its discussion and the code, and returns one of four outcomes:

| Outcome | Meaning |
|---|---|
| automatable | Clear and doable without a human deciding anything |
| needs spec | The goal is clear, but product or design decisions are open |
| needs info | The request can't be understood yet; it asks specific questions |
| park | Out of scope or not worth doing now |

It posts one comment on the issue (updated in place on later triages) with what it found, the cause
for bugs, and a "done when" list.

Whether automatable work is built without a person is decided **by code**, not by the agent: size XS
or S, every eligibility check met (clear definition of done, known cause, localized, no security or
data risk, testable), no high-risk or protected files, and the project allows it. Anything else
waits for a human to add `sf:go`, and the comment says why.

## 3. Spec

For "needs spec" work, the spec agent asks up to three rounds of questions on the issue. Each
question comes with the options it sees and a recommendation, and "go with your recommendations" is
a valid answer. Code, not the agent, checks that every question is answered or delegated before a
spec is written. A reply that asks back ("what do you mean by X?") gets an explanation and the
question again.

The agent then writes `product.md` and/or `tech.md` with validation criteria and opens a spec PR.
Comments on it make the agent revise the spec. Nothing is built until a human approves it.
Implementation continues on the same branch, so one PR carries the spec and the code.

## 4. Implement

The implement agent works in its own git branch. It follows the brief: the request, the triage
findings, the approved spec, and the project's pack. For bugs it writes a regression test first.

Guards after the run:
- a change to a **protected** path stops the item, and nothing is pushed;
- a change to a **high-risk** path is allowed, but the PR is labelled `sf:high-risk`;
- the agent must have committed and reported success, or the item stops.

## 5. Review

A separate review agent checks the change adversarially, against the request and the spec. It can
read the code and run tests but can't edit anything. The factory routes its findings:

| Finding | What happens |
|---|---|
| Clear and important | Sent back to the implement agent once, in the same session |
| Needs a human decision | Posted on the PR as a review comment |
| Suggestion or nit | Listed in the hand-off comment |

A review that fails to run is not a review that found nothing: the factory retries it, and if it
still fails, stops the item rather than hand over an unreviewed change.

## 6. Verify and CI

The factory runs the project's test command itself and doesn't take the agent's word for it.
Failures go back to the agent with the output.

Before every push the factory brings the branch up to date with the base branch. It never rebases or
force-pushes. If a human pushed to the branch, it builds on their commits. Conflicts go to the agent,
and the factory checks the result: no conflict markers, the base in the history, the review run
again on the whole change.

The bot then pushes and opens the PR as a **draft**, because the factory is still working on it.
Failed CI goes back to the agent with the job logs. Only the newest run of each check counts: when
a check runs again on the same commit (for example after the PR description was edited) and
passes, its earlier failure no longer holds the PR back.

## 7. Hand-off

When CI is green, the PR is marked ready for review, reviewers are requested, and the factory posts
a hand-off comment: what the review found and fixed, the test and CI results, and the cost. A PR
handed to a human is never a draft.

Work the agents noticed outside the request is filed as separate follow-up issues, a few per item at
most, so it isn't lost and doesn't grow the PR.

## 8. The human review

- **Request changes**: the factory revises the PR, replies to each comment, tests again, waits for
  CI and hands it back.
- **The base branch moves and the PR conflicts**: the factory merges the base, resolves the conflict
  with the agent, reviews and tests again, and hands it back.
- **Merge**: the item is done and the issue is closed.

## When the factory stops

If it can't continue (tests keep failing, the agent is blocked, a protected path was touched, the
branch diverged), the factory comments on the PR or issue, labels it `sf:blocked`, and waits.
`sf retry <item> --note "..."` resumes it with guidance. Network errors and GitHub outages don't stop
anything: the next cycle tries again.

## Labels

| Label | Set by | Effect |
|---|---|---|
| `sf:ready` | human | The factory takes the issue |
| `sf:go` | human | Implement an issue that triage held back |
| `sf:spec-approved` | human | Approve the spec (an approving review works too) |
| `sf:triaged`, `sf:automatable`, `sf:needs-spec`, `sf:needs-info`, `sf:parked` | factory | Triage ran, and its outcome |
| `sf:spec-review`, `sf:in-review` | factory | A spec PR or a PR is waiting for a human |
| `sf:high-risk` | factory | The PR changes a high-risk area |
| `sf:blocked` | factory | The factory stopped; a human is needed |
| `sf:follow-up` | factory | A follow-up issue the factory filed |

## Project packs

Nothing project-specific lives in the factory. Each project gets a **pack**, a folder its owner
controls:

| File | Used for |
|---|---|
| `pack.yaml` | Commands (build, test), protected and high-risk paths, code owners, where specs go |
| `context.md` | What the project is, given in every brief |
| `rules.md` | Project rules, added to every agent's instructions |
| `knowledge.md` | Learned facts and pitfalls |
| `roles/<role>.md` | An extra checklist for one agent (implement, review, triage, spec) |
| `skills/` | Project skills the agents can use |

An onboarding agent studies a repository and drafts its pack. Every pack change is a draft until
the owner approves it, and the previous version is kept. Pack rules add to the factory's rules and
never relax them. Nothing is needed inside the project's repository.

## The improvement loop

The factory learns from human corrections:

1. **Collect** corrections: requested changes, commits people pushed to factory branches, PRs closed
   unmerged, triage labels changed, failing judge scores, review findings that shipped unfixed, and
   follow-up issues people filed about shipped work.
2. An **improve agent** proposes lessons, working on copies.
3. **Guards**: a new rule needs evidence from two different work items, and a generic lesson may not
   name the project.
4. **Measure**: past reviews are replayed with the current and the proposed prompts, to show what
   the change does.
5. **A human approves**: project lessons arrive as a pack draft, generic ones as a PR to the
   factory itself.

Rules a person already knows can be added by hand, with an id, and retired later.

## Work item states

| State | Waiting for |
|---|---|
| triaging, speccing, implementing, reviewing | the factory |
| needs info, spec questions | answers on the issue |
| ready to implement | `sf:go` |
| spec review | approval of the spec PR |
| CI wait | CI |
| PR open | the human review and merge |
| blocked, failed | a human (`sf retry`) |
| done, closed, parked | – |
