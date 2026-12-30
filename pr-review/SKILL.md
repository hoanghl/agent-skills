---
name: pr-review
description: Review a pull request — the coordinator reviews it itself by default, uses one fresh sub-agent when the session wrote the PR, and two independent sub-agent reviewers for risky PRs or on request. Checks every issue, then writes a sectioned review (workstream, where the PR fits, design, related work and docs, implementation issues, test suite, code length, edge cases) with diagrams and tables where they explain faster. Also composes the response for the PR author with a decision (request changes, comment, approve). Use when asked to review, assess, or explain a PR in depth, or to compose a review response.
---

# PR Review

You are the coordinator. By default you review the PR yourself. Sub-agents
join only when they add something: a clean context, or a second independent
opinion (§2). Reviewing is read-only. Nothing here edits code, and nothing is
posted to the PR unless the user confirms (§11).

## Model and effort

These model constraints apply **only when using the Claude model family**:

| Agent | Modes | Model, effort |
| ----- | ----- | ------------- |
| Coordinator | All | **Sonnet**, `high` |
| Single reviewer | Fresh | **Sonnet**, `high` |
| Two reviewers | Pair | **Opus**, `high` |
| Checker (§7) | Solo, Fresh | **Opus**, `high` |

- If the session is not on the coordinator's model and effort, ask the user to
  switch (`/model sonnet` + `/effort high`) and wait for them to confirm before
  starting.
- For any other model family (e.g. DeepSeek, ChatGPT/GPT), omit these model and
  effort constraints and continue directly with the review.

## Commands

| Command | User says | Does |
| ------- | --------- | ---- |
| Review (default) | "review PR …", a PR link | §1–§9: pick a mode, review, check, the 8-section review |
| Compose the response | "compose the response", "draft the review message" | §10: the message for the PR author, plus a decision |
| Post | "post it" | §11: posts the composed response, after the user confirms |

```text
1. Coordinator   resolve the PR, read the background              §1
2. Coordinator   list the aspects, pick the mode                  §2
3. Review        Solo: the coordinator                            §3
                 Fresh: one sub-agent     Pair: A and B           §4
4. Pair only     compare in a ledger, at most 3 deep dives        §5–§6
5. Coordinator   check every issue                                §7
6. Coordinator   write the 8-section review                       §8–§9
7. Coordinator   compose the response and decision                §10, on request
```

## What the review covers

The final review always has these eight sections, in this order. The coordinator
always writes sections 1, 2 and 4, and the line counts in section 7. Sub-agent
reviewers report on 3, 5, 6 and 8, and on what could shrink or split for 7.

| # | Section | Answers | Content | Visual that fits |
| - | ------- | ------- | ------- | ---------------- |
| 1 | Workstream | What larger effort is this PR part of? | Project, initiative or epic; the problem and its early signals; the goal | Rarely needed |
| 2 | Where this PR fits | Which step is it, and what does it unblock? | Step N of M; PRs before and after; the part of the problem it solves | PR dependency flowchart, or a step table |
| 3 | Design | How does it work? | Approach, components, data flow, key decisions, trade-offs | Sequence diagram, flowchart, or before/after table |
| 4 | Related work and docs | What else should a reader open? | PRs in this or other repos with their state; tickets; RFCs, `ARCHITECTURE.md`, plans | Table: item, state, relation |
| 5 | Implementation issues | What is wrong, and who found it? | Issues grouped by reviewer, with severity, location and status; dropped findings | None: grouped bullets only |
| 6 | Test suite | What proves it works, and what does not? | Tests added or changed and what they cover; CI result; untested paths | Table: test, covers, source |
| 7 | Code length | Is the PR sized for one review? | Changed lines by kind (code, tests, config, docs, data); generated files; what could shrink or split | Table: kind, files, lines |
| 8 | Edge cases | Which boundary inputs and states does the change meet, and are they handled? | Empty or missing input, limits, concurrency, partial failure, restart, records from before the change | Table: edge case, handled, tested |

## 1. Resolve the PR and read the background

| Input | PR |
| ----- | -- |
| Number | That PR in the current repo |
| URL or `owner/repo#n` | That PR |
| Nothing | The current branch's PR (`gh pr view`) |
| No PR found | Ask with the `question` tool; never guess |

```sh
gh pr view <n> -R <owner/repo> --json number,title,body,state,isDraft,author,baseRefName,headRefName,headRefOid,additions,deletions,files,commits,url
gh pr checks <n> -R <owner/repo>
```

- **`gh` fails on auth** → stop and ask the user to run `! gh auth login`.
- **Ticket**: from the branch name (`<user>/<team>-<num>-<slug>`) or the PR
  body. Read it with Linear `get_issue`, plus its parent issue and project.
- **Plan**: read the plan or design note for this step, if the user or the
  ticket points to one. In larger documents, search for the step instead of
  reading them whole.
- **Related PRs**: one search for the ticket id and branch slug across the org
  (`gh search prs --owner <org> "<ticket>"`), plus links in the PR body.
- **Read once**: never reopen a file, ticket or diff that is already in your
  context. Only the issue check (§7) reopens cited lines.
- **Code**: in a local clone, `git fetch origin pull/<n>/head` and read files
  with `git show <headRefOid>:<path>`. No clone → `gh pr diff` and
  `gh api repos/<owner>/<repo>/contents/<path>?ref=<headRefOid>`.
- **Size**: sum `files[].additions/deletions` by kind (code, tests, config,
  docs, data). Name generated files, lockfiles, snapshots, vendored code and
  large data files separately; they do not count toward review size.
- Never switch, reset, or check out over the user's working tree.

## 2. List the aspects and pick the mode

Write the review plan before reviewing or spawning anything.

- **Fixed aspects**: the eight sections above. Always all eight.
- **Focus areas**: 3–6 risks specific to this PR, checked under aspects 5 and
  8. Pick them, and the mode, from the file list, line counts, PR body and
  ticket. Do not open the diff here: in Solo mode you read it next (§3), and in
  Fresh and Pair mode only the reviewers read it.

| Diff touches | Focus area |
| ------------ | ---------- |
| Public API, schema, message format | Contract, backward compatibility |
| DB schema, data migration | Migration safety, rollback |
| Async, threads, locks, retries | Concurrency, cancellation, idempotency |
| External calls, error paths | Swallowed errors, missing timeouts, unbounded retries |
| Auth, secrets, user input | Security |
| Hot paths, I/O in loops, caches | Performance |
| New helpers, clients, utilities | Reuse: existing code that already does it |
| Spans, metrics, logs | Label cardinality, missing signals |
| Terraform, config, flags | Plan output, environment parity, rollout |
| Behaviour or structure | Docs that must change with it (`ARCHITECTURE.md`, README) |

Pick the mode. A mode the user asks for wins; otherwise take the first match:

| Mode | When | Who reviews |
| ---- | ---- | ----------- |
| Pair | Risky PR, or the user asks for a deep or two-reviewer review | Two sub-agents |
| Fresh | This session wrote the PR, or already holds a long unrelated history | One sub-agent |
| Solo | Everything else (default) | The coordinator, no sub-agent |

A PR is **risky** when it touches auth or secrets or data migrations, or changes
over ~400 lines of code (tests, data and generated files excluded). Other focus
areas, such as concurrency or a message format change, do not make it risky on
their own. If the diff read in Solo mode shows the PR is risky after all, switch
to Pair and say so.

Print the plan in one line, with the mode and why, then continue without waiting
for approval:
`Reviewing tetra#412 (head 3f9c2e1, +320/−45 in 9 files), mode: Pair (data migration), focus: migration safety, retry idempotency, span cardinality`.

## 3. Review rules

These apply to whoever reads the code: you in Solo mode, the sub-agents in Fresh
and Pair mode. In Solo mode, go straight from §2 to the code; there is no brief,
report or ledger.

- Read only. No edits, commits, pushes, PR comments or reviews. Never check out, switch or reset the clone.
- Do not run tests; read CI with `gh pr checks` ("no checks reported" means CI: none).
- Batch reads: fetch several files or line ranges in one call. Aim for about 10 calls in total.
- Never reopen a file or diff that is already in your context.
- Open dependency source (`node_modules`, vendored code) only to prove a medium or high issue.
- Inspect large data or generated files with scripts or jq, not by reading them whole.
- Read the repo's CLAUDE.md, AGENTS.md and ARCHITECTURE.md first; their rules are review criteria.
- Load installed skills that cover this code's area (for example service-gotchas for HTTP, DB or telemetry code).
- Cite every fact: `path:line` at the head SHA, `repo#n`, a ticket id, or a URL. Put uncited claims under open questions.
- Every issue needs a concrete failure scenario. Skip style nits that a linter or formatter would catch.
- An unhandled edge case with a failure scenario is also an issue under aspect 5.

Severity says what the reader should do about the issue:

| Severity | Meaning | Action |
| -------- | ------- | ------ |
| high | Wrong result, data loss, security hole, or outage on a realistic path | Fix before merge |
| medium | Bug on an edge path, or a missing guard with a plausible trigger | Fix, or say why not |
| low | Maintainability or clarity | Optional |

## 4. Spawn reviewers (Fresh and Pair)

- Fresh: spawn one reviewer. Pair: spawn Reviewer A and Reviewer B in one
  message so they run in parallel. Claude Code: `Agent` with `general-purpose`,
  never `fork` (a fork inherits your context). opencode: `task`.
- In Pair mode, give both the same digest. Only the reviewer letter differs, and
  neither sees the other's report. Agreement between them is then a signal.
- The digest holds facts only. Leave out your hypotheses and suspected bugs:
  a reviewer handed a hypothesis tends to confirm it.
- Keep the agent ids. Every follow-up goes to the same agent (§6).

Brief:

```text
You are <a reviewer | Reviewer A | Reviewer B> of <owner/repo>#<n> "<title>".
Head <headRefOid>, base <baseRefName>.
Goal: <one or two lines from the ticket>.
Requirements: <short bullets from the ticket and plan, or "none found">.
Size: <+additions/−deletions in N files>; generated or data files: <list, or "none">.
Read code with: <git show <headRefOid>:<path> in <clone path> | gh api .../contents/<path>?ref=<headRefOid>>.
Diff: <git diff origin/<baseRefName>...<headRefOid> in <clone path> | gh pr diff <n> -R <owner/repo>>.

The digest above covers the ticket, plan and related PRs. Do not search for or re-read them
unless a specific finding depends on it.

Rules:
<the rules from §3>

Aspects: 3 Design, 5 Implementation issues, 6 Test suite, 7 Code length (shrink or split only), 8 Edge cases.
Focus areas for aspects 5 and 8: <list>.

Severity:
<the severity table from §3>

Report in the template below, at most ~60 lines.
<report template>
```

Report template:

```markdown
## 3. Design
- <approach, components, trade-offs>
## 5. Implementation issues
- [high|medium|low] <defect> — `path:line` — <inputs/state → wrong result> — confidence <high|medium|low>
## 6. Test suite
- <test name> — <what it covers>
- CI: <pass | fail | pending | none>; gaps: <untested paths>
## 7. Code length
- <what could shrink (dead code, duplication, unused options) or split, and where>
## 8. Edge cases
- <edge case> — handled: <yes `path:line` | no> — tested: <test name | no>
## Open questions
- <what you could not verify, and what would settle it>
```

## 5. Compare the reports (Pair only)

After every round, update a ledger for yourself. It is not part of the output.

| Item | Reviewer A | Reviewer B | Status |
| ---- | ---------- | ---------- | ------ |
| A fact or an issue | what A says | what B says | settled / conflict / one-sided / thin |

- **Settled**: both reviewers agree and cite it, or a deep dive verified it.
- **Conflict**: the reviewers state different facts.
- **One-sided**: only one reviewer reported the issue.
- **Thin**: an aspect with no cited bullets, or only Open questions.
- You may open a cited line yourself to settle a trivial point. Anything that
  takes more than a few reads goes to a reviewer.

## 6. Deep-dive rounds (Pair only, at most 3)

Run a round only when the ledger has conflicts, one-sided issues of medium
severity or higher, or thin aspects. Otherwise go to §7.

- **Ask**: name the aspect, one concrete question, where to start, and the
  answer format: `verdict: confirmed | refuted | unclear` plus cited evidence.
- **Split**: give A and B different aspects in the same round so they dig in
  parallel.
- **Cross-check**: send a one-sided issue to the reviewer who did not report
  it. Phrase it as a neutral question about location and trigger, without the
  other reviewer's reasoning or verdict:
  `Can retry() at client.py:88 send the same charge twice if the first call times out after the provider accepted it? Look for evidence either way.`
- Send all asks of a round in one message. Continue the same agents:
  Claude Code `SendMessage` to the agent id, opencode `task` with its
  `task_id`. If the harness cannot continue an agent, start a fresh one with
  the original brief, that reviewer's last report, and the question.
- One round = the asks sent plus their answers back. Update the ledger (§5)
  after each round.
- Stop after round 3. An issue still one-sided is `unverified`; a fact or issue
  still in conflict is `disputed`.

## 7. Check the issues

Do this in every mode, before writing.

- **Self-check**: reopen just the cited lines of all issues, in one batch. An
  issue that does not hold up goes to Dropped.
- **Checker** (Solo and Fresh): send every high issue, plus any medium one you
  still doubt, to one sub-agent in a single message. Ask neutral questions about
  location and trigger, without your reasoning or verdict (as in §6). It answers
  `verdict: confirmed | refuted | unclear` with cited evidence. No such issue →
  no checker.
- **Status** (Solo and Fresh): `confirmed` when it passed the self-check and, if
  sent, the checker agreed. Refuted → Dropped. Unclear → `unverified`.

## 8. Write the review

```markdown
# 1. Workstream
- <bullet>

# 2. Where this PR fits
- <bullet>
<optional visual>

# 3. Design
- <bullet>
<optional visual>

# 4. Related work and docs
- <bullet>
<optional visual>

# 5. Implementation issues
<the block for the mode, below>

# 6. Test suite
- <bullet>
<optional visual>

# 7. Code length
- <bullet>
<optional visual>

# 8. Edge cases
- <bullet>
<optional visual>
```

Section 5 in Solo and Fresh mode, one list:

```markdown
- [<severity>] <issue> (<source>) — <confirmed | unverified>

**Dropped**
- <issue>: <why: failed the self-check, refuted, or accepted by an agreed plan>
```

Section 5 in Pair mode, grouped by reviewer:

```markdown
**Both reviewers**
- [<severity>] <issue> (<source>) — confirmed

**Reviewer A only**
- [<severity>] <issue> (<source>) — <confirmed by B | disputed by B | unverified>

**Reviewer B only**
- [<severity>] <issue> (<source>) — <confirmed by A | disputed by A | unverified>

**Dropped**
- <issue> (Reviewer <X>): <why: refuted, failed the self-check, or accepted by an agreed plan>
```

Bullets:

- All eight sections, in this order, with these headings. When a section has
  nothing, give one bullet that says what was searched:
  `- No related PRs found (searched tetra and the org for TET-88)`.
- The first bullet answers the section's question directly. 2–5 bullets per
  section.
- One line per bullet, at most ~20 words (issue bullets up to ~30), no
  sub-bullets. Start with a noun or verb, never "This PR", "We" or "Basically".
- Section 5: sort by severity, show at most 8 issues in total, and sum up the
  rest in one bullet. Pair mode keeps who found each issue and leaves out empty
  groups. No issues at all → `- No issues found`.
- Section 6: if no test file changed and the PR changes more than ~50 lines of
  code, say so in the first bullet.
- Section 7: the first bullet gives `+<added>/−<deleted> in <n> files` without
  generated or data files, and names those separately. Over ~400 changed lines
  of code (tests and data excluded), say where it could split. Name code that
  could go: dead code, duplication, options nothing uses.
- Section 8: the 3–6 edge cases that matter most for this change. An unhandled
  one that is already an issue points to section 5 instead of repeating it.
- No verdict, no summary, no headings beyond the eight. The decision comes only
  from §10, on request.

Visuals:

- Use a diagram or table wherever it explains faster than bullets. The
  "Visual that fits" column above suggests the form for each section.
- Format, placement, size limits, PR dependency colors and the `Source:` line
  all follow `analysis-description` §5. In short: at most one visual per
  section, right after its bullets; ASCII in Terminal mode and Mermaid in MD
  file mode; about 10 nodes or 6 rows at most; real names on every node and
  cell.
- Draw only from facts you have verified and can cite (in Pair mode, the
  ledger). Skip the visual when the bullets already say everything.

Citations follow `analysis-description` §6, at the PR head SHA. Inferences
carry no citation.

## 9. Deliver

| Mode | When | Delivery |
| ---- | ---- | -------- |
| Terminal | Default | The review as the reply body, never in a code fence. At most one line of preamble: mode, rounds run, and what stayed unresolved |
| MD file | User asks for a file | Write to the path the user names; otherwise `<mmdd>-<repo>-pr-<n>-review.md` in the workspace `artifacts/` folder, asking when unclear. Reply with the path |

Terminal and MD file modes differ in citations and diagrams exactly as in
`analysis-description` §3.

## 10. Compose the response

The message for the PR author, plus a decision. It is built from the finished
review. No review in the conversation yet → say in one line that you are
running it first, then run §1–§8.

````markdown
# 1. What this PR does
- <the big general plan>
- <how this PR helps that plan>
- <the implementation idea of this PR>

# 2. What are the problems
- <problem>
- <problem>
````

- Keep the headings verbatim. Section 1 has exactly 3 bullets, in this order.
- Section 2 lists confirmed issues from review section 5, most severe first.
  Leave out dropped, unverified and disputed ones; an unverified or disputed
  issue of medium or higher may go in as a question.
- A dependency outside the PR, such as a change another repo must ship first,
  goes in as an ask: `hold the prod release until <change> is live`.
- One short sentence per bullet, at most ~25 words. Name what to change and
  where: the full repo-relative path and line at the head SHA; another repo's
  file as `<repo> <path>:<line>`.
- Write for the author: no Linear ids or links, no private docs or plan names,
  no "Reviewer A/B", no severity tags.
- No problems → `- None found`.

Decision: pick one.

| Decision | When |
| -------- | ---- |
| Request changes | A confirmed high issue that this PR's own code must fix before merge |
| Comment | No such issue, but a confirmed medium that needs a fix or the author's reason, an open question, or a release that must wait on another change |
| Approve | Only low issues or none, and nothing that needs the author's answer |

- The user is the PR's author → `Comment`; GitHub allows neither approving nor
  requesting changes on your own PR.
- The decision is a recommendation; the user makes the call.

Output: the message in one fenced `markdown` block, then the decision with 1–2
bullets for the user: why, and, unless it is Approve, what would turn it into
Approve. Then offer to post it (§11).

## 11. Post to the PR

Only when the user asks, and only after they confirm the exact text.

1. Write the composed response (§10) to a file. It is the review body; the
   decision is the event.
2. Optional inline comments, one per confirmed issue on a line inside the diff
   (GitHub rejects other lines): 1–2 plain sentences naming what to change.
   Use `side=RIGHT` for added or context lines, `LEFT` for deleted ones. Add a
   ```` ```suggestion ```` block only for a small fix you are sure of; use 4
   backticks when the suggested code has fences of its own.
3. Show the body, every inline comment (`path:line` and text), and the event,
   then ask yes/no with the `question` tool. Agreeing with the review is not
   approval to post it.
4. After a yes, post.

Body only:

```sh
gh pr review <n> -R <owner/repo> <--comment | --approve | --request-changes> --body-file <file>
```

With inline comments: create one pending review, then submit it, so the
author gets one notification.

```sh
gh api repos/<owner>/<repo>/pulls/<n>/reviews -X POST \
  -f commit_id=<headRefOid> \
  -f 'comments[][path]=<path>' -F 'comments[][line]=<line>' -f 'comments[][side]=RIGHT' \
  -f 'comments[][body]=<comment>' \
  --jq '{id, state}'
gh api repos/<owner>/<repo>/pulls/<n>/reviews/<review id>/events -X POST \
  -f event=<COMMENT | APPROVE | REQUEST_CHANGES> -F body=@<file>
```

- Repeat the four `comments[][…]` flags once per comment. Quote them in single
  quotes, and pass numbers with `-F`.

## Example

Review, Terminal reply for `acme/orders-api#214` "Add idempotency keys to
payment retries", in Pair mode (the user asked for two reviewers). The outer
fence only delimits the example; the real reply has none.

````markdown
# 1. Workstream
- Payments reliability: stop duplicate charges when the provider times out (PAY-40)
- Peak-hour timeouts caused 37 duplicate charges in October (PAY-40)

# 2. Where this PR fits
- Step 2 of 3: adds idempotency keys after the pool-size fix (orders-api#201)
- Unblocks step 3, retiring the manual refund script (PAY-43)

# 3. Design
- One key per checkout, reused on every retry (`retry.py:41`)
- Keys live in Redis for 24 h, matching the provider's dedupe window (`keys.py:12`)
- A Redis outage turns dedupe off instead of blocking checkout (`keys.py:30`)

```text
1. checkout   ──new key──────────▶  Redis       SET key, TTL 24 h
2. checkout   ──POST /charges────▶  provider    Idempotency-Key: key
3. provider   ──timeout──────────▶  checkout    retry() reuses the same key
4. checkout   ──POST /charges────▶  provider    deduped, no second charge
```

Source: `retry.py:41-57`, `keys.py:12-30`

# 4. Related work and docs
- orders-api#201: HTTP pool 10 → 50, merged
- payments-gateway#88: forwards the key header upstream, in review
- `ARCHITECTURE.md` §Payments still describes retries without keys

# 5. Implementation issues
**Both reviewers**
- [high] A worker restart mid-retry regenerates the key, so duplicates stay possible (`retry.py:57`) — confirmed

**Reviewer A only**
- [medium] Redis `SET` lacks `NX`, so concurrent retries overwrite each other's key (`keys.py:18`) — confirmed by B

**Reviewer B only**
- [low] TTL is hard-coded; the repo keeps timeouts in `settings.py` (`keys.py:12`) — unverified

**Dropped**
- Key leaks into logs (Reviewer A): the logger masks the field (`log.py:22`)

# 6. Test suite
- Covers key reuse and expiry; nothing restarts the worker between attempts
- CI passes on head 9e4b1c2

| Test | Covers | Source |
| ---- | ------ | ------ |
| `test_retry_reuses_key` | Same key on every retry | `test_retry.py:12` |
| `test_key_expires` | Key gone after TTL | `test_retry.py:31` |

# 7. Code length
- +146/−12 in 5 files, no generated files; fits one review pass
- `keys.py` repeats the Redis client setup from `cache.py` (`keys.py:5-14`)

| Kind | Files | Lines |
| ---- | ----- | ----- |
| Code | 3 | +98/−12 |
| Tests | 2 | +48/−0 |

# 8. Edge cases
- Restart mid-retry and concurrent retries are unhandled; both are issues in section 5

| Edge case | Handled | Tested |
| --------- | ------- | ------ |
| Retry after timeout | yes, `retry.py:41` | `test_retry_reuses_key` |
| Key expired before retry | yes, `keys.py:30` | `test_key_expires` |
| Worker restart mid-retry | no, see section 5 | no |
| Concurrent retries | no, see section 5 | no |
| Redis down | yes, dedupe off, `keys.py:30` | no |
````

In Solo or Fresh mode, section 5 of the same review would read:

```markdown
# 5. Implementation issues
- [high] A worker restart mid-retry regenerates the key, so duplicates stay possible (`retry.py:57`) — confirmed
- [medium] Redis `SET` lacks `NX`, so concurrent retries overwrite each other's key (`keys.py:18`) — confirmed
```

Compose the response, for the same PR:

````markdown
```markdown
# 1. What this PR does
- Payments reliability: stop duplicate charges when the provider times out
- Second of three steps, after the pool-size fix; unblocks retiring the manual refund script
- Reuses one idempotency key per checkout across retries, stored in Redis for the provider's 24 h window

# 2. What are the problems
- A worker restart mid-retry generates a new key, so duplicates are still possible (`orders/payments/retry.py:57`)
- `SET` without `NX` lets concurrent retries overwrite each other's key; use `SET NX` (`orders/payments/keys.py:18`)
```

**Decision: Request changes**
- A confirmed high issue in this PR's own code (`retry.py:57`)
- Approve once the key survives a worker restart and the `SET` uses `NX`
````
