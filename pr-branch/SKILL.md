---
name: pr-branch
description: Create a work branch from the latest main, named `<user>/<TICKET>-<slug>` from a Linear ticket, check it out in its own Orca-managed worktree, and register an Orca workspace for that worktree. Use when starting a ticket, creating branches, worktrees or Orca workspaces, or when asked to branch off for a task.
---

# PR Branch

One fresh branch per ticket, cut from the latest base, checked out in its own
worktree and opened as an Orca workspace. The current checkout stays where it
was. Never guess a ticket, a repo or an Orca repo, and never branch from a
stale local copy.

Orca CLI: `orca` (or `$ORCA_CLI_COMMAND` when Orca provides one). If the CLI
cannot reach Orca, report the error. Run `orca open` only when `orca status
--json` shows `result.app.running: false` and no `restarting`.

## 1. Resolve the repo

| Situation | Repo |
| --------- | ---- |
| Working directory is a git repo | That repo |
| Not a repo, exactly one clone matches the ticket's project | That clone, and say which one |
| No match, or several candidates | Ask with the `question` tool |

Match on the `origin` URL and the project the ticket belongs to. Never guess
between repos. The Orca repo list (step 2) doubles as the list of clones.

Work against the repo's **main checkout**, even when the working directory is
one of its worktrees:

```sh
REPO=$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")
```

## 2. Resolve the Orca repo

Do this before creating anything, so a failure here leaves nothing half-made.

```sh
orca repo list --json
```

- **Exactly one Orca repo whose path is `$REPO`** → use its `id`, and say
  which (display name and id). Compare real paths.
- **No repo for `$REPO`, several, or the request could belong to more than one
  repo** → ask with the `question` tool: header `Orca repo`, question `Which
  Orca repo is this branch for?`. Offer the repos that point at the same Git
  remote, plus `Register $REPO in Orca`. If the user picks register, run
  `orca repo add --path "$REPO" --json` and use the returned repo id. Never
  pick by name similarity alone.

## 3. Resolve the base

| Situation | Base |
| --------- | ---- |
| User named a base | That branch, as given |
| No base named | `main` |
| Remote has no `main` | The repo default branch (`master`), and say so |

Ask only when the repo has several plausible long-lived branches and no default.

## 4. Resolve the ticket

- **Ticket code present** (in the request, branch name, or task) → read it with
  the Linear `get_issue` tool: `get_issue({ id: "TOM-33" })`. Use its title for
  the slug and its URL in the report.
- **No ticket and no task context** → stop and ask with the `question` tool:
  header `Linear ticket`, question `Which Linear ticket is this branch for?`,
  free-form answer expected.
- **Code does not resolve** → report the failed lookup and ask for the correct
  code. Never invent one.
- **Task context but no ticket** → ask once, offering "no ticket" as a choice.
  If the user confirms none, name the branch `<user>/<slug>` and state that it
  is not tracked to a ticket.

## 5. Name the branch and worktree

```
<branch> = <user>/<TICKET>-<slug>
<name>   = <TICKET>-<slug>
```

- `<user>` — `hoanghl`, unless the user asks for another prefix.
- `<TICKET>` — the code, lowercased: `tom-33`.
- `<slug>` — from the ticket title, 3–5 words.

Slug rules:

- Lowercase ASCII, words joined by `-`, `^[a-z0-9]+(-[a-z0-9]+)*$`.
- Drop prefixes (`Step 1:`, `[FE]`, `feat:`), stopwords (`the`, `a`, `an`,
  `of`, `for`, `to`, `in`, `on`, `and`, `with`), and version noise.
- Keep the nouns and verbs that name the work; 3–5 words, 40 characters max.

Example: TOM-33 "Step 1: Wire protocol and codec" →
branch `hoanghl/tom-33-wire-protocol-codec`, worktree name
`tom-33-wire-protocol-codec`.

## 6. Create the branch and worktree

```sh
git -C "$REPO" fetch origin <base> --prune
orca worktree create --repo id:<repo-id> --name <name> \
  --branch <branch> --base-branch origin/<base> --no-parent --json
```

- **Do not create the git branch or worktree by hand first.**
  `orca worktree create` creates both; pre-creating the branch makes Orca treat
  the name as taken and add a numeric suffix.
- **Never move the current checkout**: no `git switch`, `git checkout -b`, or
  anything else that changes the current branch. The branch is checked out
  only in the new Orca worktree.
- **Uncommitted or untracked files** → never a blocker, because nothing in the
  current checkout moves. Do not ask to commit or stash, and do not call
  untracked files "dirty"; mention them only if they matter to the task.
- **No `origin` remote** → skip the fetch and pass `--base-branch <base>`
  instead of `origin/<base>`.
- **Branch exists locally or on the remote** → do not reuse it silently. Check
  for an existing Orca workspace with `orca worktree show --worktree
  branch:<branch> --json`; if one exists, report it instead of creating
  another. Otherwise ask whether to pick a different slug or stop.
- **Do not pass** `--agent`, `--prompt`, `--activate`, or `--setup` unless the
  user asks for them; leave `--no-parent` so the ticket workspace is
  independent.
- **Create fails** → report the error and follow the CLI's printed next step.
  If the outcome is unknown, check `orca worktree ps --json` or reuse
  `--retry-request <id>` from the error; never start a fresh create, which can
  make a duplicate.

Read the created worktree from `result.worktree`:

- `result.worktree.path` — the Orca-managed worktree path.
- `result.worktree.id` — the exact selector for later commands.
- `result.worktree.branch` — the branch it checked out.

If the path or branch differs from what was requested, report both and do not
remove or recreate anything.

## 7. Report

Short lines plus the ticket link:

```text
Created hoanghl/tom-33-wire-protocol-codec from origin/main (3ad42fc)
Worktree: /Users/hoangle/orca/workspaces/agent-skills/tom-33-wire-protocol-codec
Orca worktree <id>. Open it with: orca worktree activate --worktree '<id>'
```

Then stop: no commits, no push, no PR unless asked.
