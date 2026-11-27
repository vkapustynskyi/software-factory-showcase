# Examples

Real output from the factory, copied unchanged except for links. Most of it comes from a demo
project: a small Spring Boot library-lending service (books, members, loans, late fees) with a
hexagonal architecture and ArchUnit tests. Issue and PR numbers refer to that private repository.

- [A bug, start to finish, with no human action](#a-bug-start-to-finish)
- [A feature that needs decisions: triage, spec questions, spec PR](#a-feature-that-needs-decisions)
- [A vague report: questions first](#a-vague-report)
- [Held back: high-risk files need a human's go](#held-back-for-a-human)
- [Parked: out of scope](#parked)
- [Trivial: the foreman skips triage](#trivial-work)
- [A revision: replying to a change request](#a-revision)

## A bug, start to finish

The issue was filed with only the `sf:ready` label:

> **Same member can register twice with different email case**
>
> Registering `Alice@Example.com` and then `alice@example.com` creates two members. Email addresses
> are case-insensitive for us, so the second registration should be refused like any other
> duplicate (409, "already exists").

Within a minute, the triage comment on the issue:

> ### Factory triage: Ready to implement
> *bug · size S · confidence high*
>
> Registering `Alice@Example.com` and then `alice@example.com` creates two members, because the
> duplicate-email check compares the exact string. [...] Found by reading the code; I did not run a
> reproduction. The DB is H2 with `create-drop`, so there is no stored data to migrate.
>
> **Cause:** `MemberService.register` (src/main/java/com/example/library/application/service/MemberService.java:21-24)
> passes `command.email()` unchanged to `members.existsByEmail(...)` and to `Member.register(...)`.
> [...] Suggested fix: lower-case the email with `toLowerCase(Locale.ROOT)` in the core before the
> existence check and before saving.
>
> **Done when:**
> - A regression test reproduces the defect: registering `Alice@Example.com` and then
>   `alice@example.com` (the same address in any case) throws `BusinessRuleException` in a
>   Spring-free `MemberServiceTest`.
> - An end-to-end MockMvc test shows that a second registration whose email differs only in case
>   returns HTTP 409 ProblemDetail.
> - A member registered as `Alice@Example.com` is stored lower-cased.
> - Registering two genuinely different emails still succeeds (201), and an exact duplicate still
>   returns 409.
> - Lower-casing uses a locale-independent conversion (`Locale.ROOT`) in domain or application code;
>   no framework types are added to domain/application.
> - `./mvnw -B verify` passes, with `ArchitectureTest` unchanged.
>
> **Next:** the factory is implementing this now and will open a pull request.

The PR description, written by the implement agent:

> ## Verification
> - Regression tests in `MemberServiceTest` (Spring-free): an email that differs only in case throws
>   `BusinessRuleException`, the email is stored lower-cased, an exact duplicate is still rejected
>   while different emails are accepted, and lower-casing works with a Turkish default locale.
> - MockMvc tests in `LibraryApiIntegrationTest`: a case-only duplicate returns a 409 ProblemDetail,
>   a mixed-case registration is returned lower-cased by GET, and different emails get 201 while an
>   exact duplicate gets 409.
> - The new tests failed before the fix (5 failures) and pass after it. `./mvnw -B verify` passes
>   with 87 tests, 0 failures, `ArchitectureTest` included.

And the hand-off, once CI was green:

> ### Factory hand-off: ready for review
>
> **Agent review:** accepted.
> Not acted on (suggestions and nits):
> - **suggestion** `README.md:22`: The README API table says only `Register a member {name, email}`.
>   It does not say that emails are now stored lower-cased and that duplicates are detected
>   regardless of case.
>
> Criteria checked by the reviewer: 6 of 6 met.
>
> **Local verification:** `./mvnw -B verify` passed in 11s.
> **CI:** passed: build (success).
>
> 3 agent run(s) since the last hand-off, about $1.51.

About 4 minutes from the label to the hand-off. The human merged it, then filed the README gap as a
follow-up. The improvement loop later turned that into a lesson: see
[Results](results.md#the-improvement-loop-at-work).

## A feature that needs decisions

> **Let members reserve books that are currently out**
>
> Members keep asking to reserve a book when all copies are on loan, so they get it when it comes
> back. Can we add reservations?

Triage found it clear but full of open product decisions:

> ### Factory triage: Needs a spec
> *feature · size L · confidence high*
>
> [...] Adding reservations is a new feature that touches every layer: a domain model, ports, a
> service, a JPA entity and adapter, REST endpoints and DTOs, and wiring in `ApplicationConfig`. It
> also changes the core lending rules in `LoanService`, a high-risk file, because borrow and return
> have to respect the reservation queue. The request leaves the main product rules open (queueing,
> holds, expiry, limits, notifications), so a human needs to decide them before this is built.
>
> **A human needs to decide:**
> - Queue semantics: should reservations be first-come-first-served per book? [...]
> - Hold behaviour on return: should a returned copy be held for the next reserver automatically
>   (blocking other borrowers), or should the reservation only notify them or give them priority?
> - Hold expiry: how long does a held copy wait for pickup [...]?
> - Limits: is there a maximum number of active reservations per member? [...]
> - Lifecycle and API: which states are needed [...]? Which endpoints are wanted [...]?
> - Notifications: should members be notified when their book is ready? [...]

The spec agent then asked one batched round, each question with options and a recommendation
(three of seven shown):

> ### Factory spec: questions (round 1 of 2)
>
> 2. What happens on return when the book has waiting reservations? (a) A hold: the returned copy
>    is set aside for the first person in the queue. Nobody else can borrow it (409) until that
>    member borrows it, cancels, or the hold expires. (b) Priority only: the copy is free, and the
>    first borrower wins. **Recommend (a).** Option (b) does not guarantee the reserver gets the
>    book. Note that copies are counted, not tracked one by one, so a hold reserves 'one copy of
>    book X'. Available copies = total − active loans − active holds.
> 3. Hold expiry: how many days does a held copy wait for pickup, and what happens after that?
>    **Recommend:** a new `LoanPolicy.holdDays = 3`. [...] There is no scheduler, so the service
>    applies expiry lazily, using the Clock, whenever reservations or availability are read or
>    changed. Is 3 days right? Is lazy expiry acceptable, or do you want a scheduled job?
> 7. Notifications when a hold becomes READY: there is no notification mechanism today.
>    **Recommend: out of scope.** [...]
>
> **Next:** answer in this issue (one reply is enough; "go with your recommendations" works too).
> The factory then writes the spec.

The human's whole answer:

> 3. 14 days
> 6. No auth is a real gap in the project and must be added someday, so this must also be updated
>    when auth is added. Mark it with a todo, or add a taks.
>
> Other than that lgtm.

> ### Factory spec: opened for review
>
> Wrote product.md and tech.md for book reservations. The human answered round 1 with a 14-day
> hold and a TODO for the missing auth, and accepted the other recommendations. The spec defines a
> FIFO queue per book: a returned copy is held automatically for the next member, unclaimed holds
> expire lazily and pass on, and each member can have at most 3 active reservations. It has 22
> validation criteria at the boundaries. [...]
>
> Spec PR: #14

After the human approved the spec, the implementation ran on the same branch: +1,803 / −11 lines
across 29 files, 76 tests, CI green. Agent cost for triage, spec and implementation: $3.51.

## A vague report

> **Loans list is wrong sometimes**
>
> The loans list showed the wrong thing for one of our members yesterday. Please fix.

Triage traced both loan-list paths, found no definite defect, and asked five specific questions.
The reporter answered in one line:

> It was GET /api/members/{id}/loans; the returned book showed up before the older loan.

The reply triggered a new triage, which now found the cause and a product decision a human has to
make:

> ### Factory triage: Needs a spec
> *bug · size S · confidence high*
>
> **Cause:** No ordering anywhere on the path. `LoanService.loansOf` (LoanService.java:63-65) returns
> `loans.findByMember(memberId)`. `LoanPersistenceAdapter.findByMember` (LoanPersistenceAdapter.java:35-37)
> maps `LoanJpaRepository.findByMemberId(UUID)` (SpringDataRepositories.java:18), a derived query
> with no ORDER BY or Sort. The primary key is a random UUID (`LoanJpaEntity.id`), so H2 returns rows
> in an order that has nothing to do with when they were borrowed.
>
> **A human needs to decide:**
> - Sort direction and key: oldest first by borrowedOn (what the reporter seems to expect), newest
>   first, or active loans before returned ones?
> - Tie-break for loans borrowed on the same day: borrowedOn is only a date. [...]

The spec questions came next, and the human answered "Go with your recommendations". The spec PR
and its implementation followed: +173 / −4 lines, 37 tests, CI green, $1.02 in agent runs.

## Held back for a human

A clear, small request that touches files the project marks high-risk:

> ### Factory triage: Ready to implement
> *feature · size S · confidence high*
>
> [...] Everything needed already exists: `MemberResponse` in `WebDtos` already has id, name and
> email, `MemberRepository.findById` already exists, and `ApiExceptionHandler` already maps
> `NotFoundException` to 404. The missing parts are a query port, its implementation in
> `MemberService`, and the controller method. [...]
>
> **Next:** waiting for a human. Add the `sf:go` label to have the factory implement it.
> Not implemented automatically because: touches high-risk areas:
> src/main/java/com/example/library/adapter/in/web/MemberController.java,
> src/main/java/com/example/library/adapter/in/web/WebDtos.java.

The decision to hold it was made by code, from the pack's high-risk list, not by the agent.

## Parked

> **Build a mobile app for members**
>
> It would be great if members could browse the catalogue and see their loans in a mobile app (iOS
> and Android).

> ### Factory triage: Parked
> *feature · size XL · confidence high*
>
> **Why:** Out of scope for this repository and a project of its own. This repo is a backend-only
> Spring Boot lending service, and a native iOS/Android client would live in a separate codebase
> with its own toolchain. The read endpoints the app needs already exist (`GET /api/books`,
> `GET /api/members/{id}/loans`). If the app goes ahead, any backend work it needs, such as member
> authentication or CORS, should be filed here as separate, specific issues.
>
> **Next:** nothing. Comment here if this should be reconsidered; the factory will triage it again.

## Trivial work

> **README: add a 'Running the tests' section**
>
> Add a short 'Running the tests' section to README.md: the command that runs all tests
> (./mvnw verify), and that it needs JDK 25. Docs only; no code changes.

> ### Factory: implementing directly
> Docs-only addition of a short README section with the exact command (./mvnw verify) and JDK 25
> requirement given in the request; no code, behaviour, or high-risk areas involved.
>
> The foreman judged this trivial (expected to touch `README.md`), so the factory skipped full
> triage and is implementing it now.

> ### Factory hand-off: ready for review
>
> **Agent review:** no findings.
> Criteria checked by the reviewer: 4 of 4 met.
>
> **Local verification:** `./mvnw -B verify` passed in 49s.
> **CI:** passed: build (success).
>
> 4 agent run(s) since the last hand-off, about $0.42.

## A revision

This one is from the factory working on its own code. A human requested changes: a timeout while
waiting for a git lock was treated as a hard failure, where it should just be retried on the next
cycle. The factory revised the PR, tested it locally and on CI (Linux and Windows), and replied:

> ### Factory hand-off: ready for review
>
> **Local verification:** `PYTHONPATH=src python -m pytest -q -n auto -p no:cacheprovider` passed in 16s.
> **CI:** passed: test (ubuntu-latest) (success), test (windows-latest) (success).
> **Fix rounds:** your review 1.
>
> **Replies to your review:**
> > 1. **A lock timeout is transient.** [...]
>
> Done. `is_transient` (src/sf/github.py) now treats a `LockTimeout`, and a `GitError` caused by
> one, as transient. The new test `test_a_git_lock_timeout_in_poll_leaves_the_item_alone` makes
> `repo_lock` time out inside `check_ci` and checks that the item stays `ci_wait` with no `error`
> event and that the cycle counts one error. `test_a_git_lock_timeout_is_transient` covers the
> classifier directly. Both fail without the fix. The delivery guard uses the same helper, so a
> lock timeout during push is re-raised too, and doesn't become a "delivery failed" stop.
>
> 1 agent run(s) since the last hand-off, about $2.24.
