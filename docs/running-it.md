# Running it

## Commands

The factory is a command-line tool, `sf`. The ones used most:

| Command | What it does |
|---|---|
| `sf init`, `sf doctor` | Write an example config; check the setup, the bot's access and the container runtime |
| `sf onboard <project>` | An agent studies a repository and drafts its pack, for the owner to approve |
| `sf poll` | Watch the configured repositories and move every item on (the service) |
| `sf new "<task>"` | Start a task from the command line |
| `sf items`, `sf show <item>` | List work items; show one with its runs and events |
| `sf retry <item> [--note]` | Resume a stopped item, optionally with guidance |
| `sf ps`, `sf stop <item>` | List running work; stop one item |
| `sf stats`, `sf report` | Numbers in the terminal; a weekly HTML report |
| `sf improve <project>` | Learn from corrections and propose lessons |
| `sf health` | Check the running service |
| `sf backup`, `sf restore` | Snapshot the factory's data; restore it |

Configuration is one YAML file: the projects (repository, local clone, base branch, reviewers,
container image), the bot account, limits, and measuring assumptions.

## Parallel work

- At most N **work units** run at once (5 by default), counted across all projects and processes.
  A unit is one step on one item, such as triage, or implement through review and test.
- An item waiting for CI or a human holds no slot.
- Each poll cycle starts work in free slots and doesn't wait for it, so a long implementation
  doesn't hold up a quick triage on another project.
- Commands run by hand queue when every slot is taken. A small daemon starts them in order.
- File locks keep one item from being worked on twice, serialize git operations on one repository,
  and allow one poller per data folder. A crashed process never leaves a lock behind.

## Running unattended

The factory runs as a service from a pinned install (a release tag, not a development checkout):
- **Linux:** systemd user units for the poller and for a health check every 10 minutes.
- **Windows:** two Task Scheduler tasks, run headless, with a wrapper that restarts the poller and
  a repeating trigger that restarts the wrapper.

Upgrading means installing the new tag and restarting. Items resume from the factory's database,
so a restart loses nothing.

## Health and alerts

The poller writes a heartbeat after every cycle. `sf health` reports a problem when:
- the poller is down or its heartbeat is stale;
- several cycles in a row failed;
- the container runtime is unavailable;
- an item has been stuck in a working state too long;
- the last backup is too old.

Alerts go to a shell command (mail, chat, anything) and/or a single GitHub issue that is opened when
the factory becomes unhealthy and closed when it recovers. Because the poller can't report its own
death, the health check runs on its own schedule.

In practice: when the poller's window on Windows was closed by accident, the alert issue opened
within 3 minutes.

## Backups

The poller writes a daily snapshot of the factory's data: the database (copied consistently while
it runs), run records, pack drafts, lessons, reports and packs. It keeps the last N. Credentials,
the Claude login and git worktrees are never included. `sf restore` checks a snapshot thoroughly
before changing anything, and recreates the git worktrees of items in progress from the remote.

## Measuring

Every agent run is recorded with its tokens, cost and duration. From those records:

- **`sf stats` and the weekly report:** what shipped, cost per PR, time to hand-off, cycle time,
  how often each item needed a person (answers, approvals, change requests, merges), and
  efficiency: shipped work per $100 of agent and people cost, with the people-cost assumptions set
  in the config.
- **Judges:** small LLM judges score each handed-off PR. `task-compliance` judges the change
  against the request, or against the approved spec when there is one. `review-quality` judges the
  review agent's work.
