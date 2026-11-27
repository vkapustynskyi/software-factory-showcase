# Safety

Agents write and run code. The factory assumes that code, and the issue text agents read, may be
hostile, and limits what an agent can reach and what it can change.

## Guardrails

- **Agents hold no credentials.** No GitHub token and no Anthropic API key in their environment.
  Only the factory process pushes, as a bot account.
- **Narrow tools per agent.** Each agent may use only the tools its definition allows. Triage,
  review and onboarding are read-only. Everything else is denied without prompting.
- **Untrusted input is marked.** Issue and PR text is wrapped as untrusted data in every brief. Text
  from bots is ignored.
- **Caps on every run.** A time limit and an estimated cost limit per run, and optionally a turn
  limit.
- **Protected and high-risk paths.** A change to a protected path stops the item and nothing is
  pushed. A change to a high-risk path is allowed but labels the PR, and keeps triage from
  implementing such work without a human's go.
- **An isolated agent profile.** Agents run with the factory's own Claude Code profile. The
  operator's personal settings, skills, plugins, hooks, MCP servers and memory are never loaded, and
  neither are the target project's `.claude` settings.
- **Humans decide.** The factory never merges, never approves a spec or a project pack on anyone's
  behalf, and never hands a human a draft PR. Only its own `Closes #N` footer closes an issue: it
  removes closing keywords from agent-written text, so an agent can't close the wrong issue.

## Agent runs in containers

By default every agent run (implement, review, spec, triage, and the rest) and every project
command the factory runs (tests, builds) executes in a throwaway container, with Docker or Podman,
on Linux or Windows. Nothing an agent wrote runs on the host.

A container **can reach**:
- its own private clone of the repository: the item's branch and the base branch, with no other
  branches, no tags and no remote;
- a per-run folder holding the Claude login and the run's session files;
- its brief, skills and the project's docs, read-only;
- the network.

It **cannot reach**:
- the host user's home folder, SSH keys, git credentials or GitHub CLI token;
- the host's environment variables (it gets a fixed allowlist) or the bot token;
- the factory's data: other work items, other runs, logs, the database;
- the main repository's `.git`;
- the container runtime's socket.

Containers run as a non-root user with all capabilities dropped.

**Commits come back as a bundle.** The agent commits in its clone. A second container, with no
network, writes the new commits as a git bundle. The host fetches it and fast-forwards, and refuses
anything that isn't a descendant of where the run started. The host never runs git inside a
repository an agent has written to.

**Checked, not assumed.** `sf doctor isolation` runs an end-to-end check: it plants canary files and
a secret on the host, then has a real agent, with the same mounts as a normal run, try to read them
and search the filesystem. Any sign of the secret fails the check. It also checks that the
project's image has the toolchain the project's build needs.

## Known limits

- The network is open: an agent could send what it can read (the repository, its Claude login)
  elsewhere.
- The Claude login is mounted so the agent can authenticate, so treat it as a credential agents
  hold.
- A container escape, or a bug in the runtime, breaks the boundary.
- On a public repository, anyone can comment. The factory reads comments and reviews from any
  non-bot account as human input, so it is meant for private repositories, or ones where only
  trusted people can comment, until it can filter by collaborator and cap spending.
- macOS isn't supported in container mode.
