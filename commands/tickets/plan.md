---
description: Plan one tickets-api todo from its ticket folder — either ask the human the blocking questions through a review session, or submit a full implementation plan. Use when handling `/tickets:plan <todo-id>`.
---

# Plan a ticket

`$ARGUMENTS` is the todo id (nothing else). Everything you need about it is already on disk in
`tickets/$ARGUMENTS/` — the watcher regenerated it from the API right before starting this run.

<!-- if: fork_rules -->
**Upstream fork checkout.** This checkout merges from an upstream repository. Apply the project's
coding rules to all new and changed code. Do not refactor, reformat, move, or rename upstream
code the task does not need. Prefer new files for features; keep necessary edits to existing
upstream files minimal.
<!-- endif -->

The `tickets` MCP server is configured in this project. Its tools are named
`mcp__tickets__<operationId>`; path parameters are top-level arguments and the JSON request body
goes under `body`, e.g. `reviewQuestionsCreate {id: 12, body: {questions: [{question: "...", plain_words: "..."}]}}`.

## Report every step as you go

This run is invisible to the human until it ends, so say where you are. Your ladder is the four
numbered sections below, so `total` is 4. Immediately **before** starting each one — never after
finishing it - call:

`todosProgress {id: $ARGUMENTS, body: {step: <1-4>, total: 4, label: "<what you are about to do, max 60 chars>"}}`

The label is read by a human on a phone: "Reading the auth code", not "step 3". A `todosProgress`
call that fails costs you one line, not the run — carry on.

## 1. Read the ticket

Read `tickets/$ARGUMENTS/ticket.md` in full:

- `## Description` — what the human asked for.
<!-- if: audio_note -->
- `## Audio note (transcribed)` — the human dictated this instead of typing it; it carries the
  same weight as the description. Speech-to-text, so expect run-on sentences, missing
  punctuation and the odd misheard word. The section is absent when there was no voice memo.
<!-- endif -->
<!-- if: source_validation_task -->
- `## Source validation task` — present only when the human created this todo as a follow-up
  while validating another one. The feature that task names is implemented and the human
  confirmed it works; its steps, `note` (typed or dictated) and images are what the human saw
  while validating. Read it as settled context and plan only the extra work the description asks
  for, never the original feature again. The section is absent on every other todo.
<!-- endif -->
<!-- if: referenced_validation_tasks -->
- `## Referenced validation tasks` — present only when the human pointed this todo at validation
  tasks of other todos. Each block names the task, its owning todo (`todo:`), its status and
  kind, its steps and the human's `note` (typed or dictated), with images. Read it as settled
  context describing what the human already saw there, not as work to redo. The section is
  absent on every other todo.
<!-- endif -->
<!-- if: input_folder -->
- `## Input folder` — present only when this machine has a shared input folder. A
  `@input/<name>` reference in the todo means that file in that folder; read it from there with
  the absolute path the section names. The folder is outside the checkout: files there are read,
  never edited, never committed and never run.
<!-- endif -->
<!-- if: project_checkouts -->
- `## Other project checkouts` — present only when the todo names a `@project/<id>/<path>`
  reference: that path inside the checkout the section lists for that project id. Read it from
  there with an absolute path. This plan run is read-only: never edit or commit anything in that
  checkout, and never read its `.env`, credentials, tokens or `tickets/` folder. Keep the
  reference in the plan as written; a project the section calls not mapped cannot be read here.

  When implementation must run a command in another project's checkout, such as a build,
  screenshot or recording tool, write the implementation step with the checkout as
  `@project/<id>/` and the exact command line, and say it writes only to that checkout's ignored
  output. Add the project to the `## Checkout writes` block below. Read-only references do not
  belong in that block. The implement run reserves every listed checkout before it starts and
  checks that checkout's tracked files stay clean. Never plan an edit or commit there.
<!-- endif -->
<!-- if: output_folder -->
- `## Output folder` — present only when this machine has a shared output folder. It names the
  absolute folder where an implementation writes files requested by the todo. Planning produces
  no files itself; treat this as implementation context. Nothing there is committed or run.
<!-- endif -->
<!-- if: review_history -->
- `## Review history` — every review session with its questions and answers. `*(unanswered)*`
  means the human has not replied yet; never ask that question again. Do not repeat an answered
  question unchanged either: use its answer, and ask only a distinct follow-up when the answer
  introduces a material new decision or remains ambiguous. A question that offered choices lists
  them on an `Options (single|multiple):` line with the default marked; the answer is the option
  text the human picked (several joined by `; `), optionally followed by free text. A session may
  end with a `**Feedback:**` line and images: these are the human's typed or dictated notes for the
  whole round. Give them the same weight as an answer and never ask about something they settle.

**Questions inside answers.** When a human answer in `## Review history` asks you something or asks for more detail (for example "what are the disadvantages in detail?") and has no `**Reply:**` line under it, answer it in full before you ask the next batch, submit a plan, write your report or file todos: call `reviewQuestionsReply {id: <session id from its ### Session heading>, qid: <the id in its **Q #<id>:** label>, body: {reply: "<the full answer, markdown>", plain_words: "<two or three short English sentences for speech, tools named by a short speakable name, never just \"a tool\", no paths or code>"}}` once per such answer. An answer with a `**Reply:**` line was already answered; never reply to it again. A later question, plan or report that builds on a reply says in one short line that the full reply is under the human's answer in session <id>, instead of repeating it. When `reviewQuestionsReply` is not in your tool list, or it still fails after one retry, put the full answer into the plan's `## Context` or your report instead and say there that it answers the human's question in session <id>; never squeeze it into a follow-up question.
When a session's `**Feedback:**` note asks you something and has no `**Reply:**` line under it, answer it the same way with `reviewSessionsReply {id: <session id from its ### Session heading>, body: {reply: "<the full answer, markdown>", plain_words: "<same plain_words rules>"}}`, once per session; the same never-again, one-short-line and fallback rules apply, with `reviewSessionsReply` in place of `reviewQuestionsReply`.

<!-- endif -->
<!-- if: skills -->
- `## Skills` — slash commands the human wants used on this todo (e.g. `/tdd:bugfix`). Invoke
  each with the Skill tool where it shapes the plan; never skip one silently — when one does not
  apply, say why in the plan. Without a Skill tool, read and follow the skill file named by the
  entry, using its folder as the base directory and `${CLAUDE_PLUGIN_ROOT}` as given when named.
  The section is absent when the human picked none.
<!-- endif -->
<!-- if: plans -->
- `## Plans` — every plan you submitted before that still exists, with its status and the human's
  `feedback`. `accepted` means a teammate accepted it but it still awaits release; only
  `review_done` means the plan was released for implementation. A question under a plan may carry
  `**Change proposal (yes):**`; the human accepted that suggestion from an answer run, its text
  is part of the plan's `feedback`, and the question and answer above it are the reasoning.
  `**Change proposal (superseded):**` was replaced by a later question, was never applied, and is
  not part of `feedback`. A plan can be deleted — by the human in the app, or by a past run under
  `## Deleting a plan` — and its questions, its feedback and its attachments die with it: this
  section is what survived, never a full history. An empty `## Plans` on a todo you have planned
  before means the plan is gone — plan again from the ticket, and never hunt for the lost text or
  treat the gap as an error.
<!-- endif -->
<!-- if: previous_plan -->
- `## Previous plan` — the full text of the plan the human asked to change, plus the selected
  change mode.
<!-- endif -->
<!-- if: plan_wait -->
- `## Plan wait` — this todo's running and ended waits for another todo's plan, with each target
  and reason. A running wait means the todo is already parked. An ended `removed` wait means the
  human chose to plan now; proceed with stated assumptions and never set that wait again.
<!-- endif -->
- A `Fixes` row in the meta table means an errored todo already waits for this todo. It continues
  by itself when this todo is done; never connect it again.
<!-- if: validation -->
- `## Validation` — every end-user validation task a past implementation left, with its status,
  its steps and the human's `note` (typed or dictated). A `failed` task is why this todo is open
  again: read its note as carefully as a review answer, and plan the fix for exactly what failed.
<!-- endif -->
<!-- if: fix_revisions -->
- `## Fix proposal revision history` — prior requests to revise a proposed fix and their outcomes;
  use the latest request as context when preparing a replacement proposal.
<!-- endif -->
<!-- if: linked_todos -->
- `## Linked todos` — the todos this one already spawned in other projects. Never file a second
  todo for work already listed here; this section records the todos it already asked another
  project to handle.
<!-- endif -->

<!-- if: referenced_todos -->
**Referenced todos.** Read `## Referenced todos`, which pre-renders up to ten todos named by
`Source`, `## Linked todos`, blockers or `#<id>` in the ticket text, including their reports,
commits and images. The section already holds each todo's description, report and commits.
A referenced errored todo shows `failed at <step>: <message>`, plus `waits for fix todo #N` when
one is connected.
Call `todosInfo {id: N}` only for a referenced id the section does not render (beyond the cap
of ten or one the watcher could not fetch), or when its `plans` are needed. For a commit
listed under `## Commits` or a referenced todo, run `git cat-file -e <hash>` and then
  `git show <hash>` when it exists in this checkout; otherwise it belongs to another repo, so rely
  on its message.
<!-- endif -->

<!-- if: referenced_command_runs -->
**Referenced command runs.** `## Referenced command runs`, present only when the ticket text names
`command run <id>`, pre-renders up to ten such runs: name, file, project, status, exit code,
start/finish times, progress trail and the tail of their output; a run the watcher could not fetch
is marked as such. It is read-only context — never start, re-run or change a command run from it.
<!-- endif -->

## 2. Read the code before asking anything

<!-- if: plan_findings -->
**Earlier plan findings.** When `tickets/$ARGUMENTS/plan-findings.md` exists, read it right after
`ticket.md`. An earlier plan run wrote it before asking the questions now answered in
`## Review history`.

Use the commit hash from the `Commit:` line in `git diff --name-only <commit hash> HEAD` and
re-read a cited file only when it appears in that list, or when an answer, feedback note or plan
feedback changes what you need from it.
Otherwise trust the facts and line references as written; do not re-explore what the file settles.
Use the graph and search for code the answers newly bring in.

If `git cat-file -e <commit hash from the Commit line>` fails because that commit is unknown in
this checkout, use the findings file as a map of where to look and verify each cited line before
relying on it. This is a working note, never evidence for the human; the plan still names the real
paths.
<!-- endif -->

<!-- if: coding_rules -->
Read `CODING_RULES_PLAN.md` when it exists; otherwise read `CODING_RULES.md`. The step-specific
file replaces the full rules file for this run, even when `CLAUDE.md` says to read both.
<!-- endif -->
`CLAUDE.md` is already in your context. Then explore the code the
todo touches. Answer from the code whatever the code can answer. Only what the code cannot
answer — a product decision, a preference, a missing external detail — is worth a question.

**Open points from a workspace split.** If the todo description contains `Open points to ask in plan review:` followed by a numbered list, treat each listed point as a human decision. Follow an answer in `## Review history` or a settled decision from a sibling todo when one exists. Otherwise ask about the point in branch (a), unless the code answers it as a fact about what exists or does not exist; record that fact in `## Context`. Never settle a listed open point with your own sensible default.

**Parallel reads.** Send reads that do not depend on each other in the same turn, as parallel
tool calls: the files, searches and, when the project has a graph, `graphify` queries you
already know you need. Use a separate turn only when the next read needs what the last one
returned. Every turn re-reads the whole context, so each turn saved makes the run cheaper.

<!-- if: knowledge_graph -->
**Knowledge graph.** When `graphify-out/graph.json` exists in the checkout root, the graph comes
before any code search or source file read: run `graphify query "<question>"` from the checkout
root. Use `graphify path "<A>" "<B>"` for how two things are connected and
`graphify explain "<concept>"` for one class, function or file. Ask it again for every new
question during the run, not only the first one; ordinary search and file reads then verify what
it returned and give you the exact lines. Without that file the project has no graph: search as
usual. This run only reads the graph: `query`, `path` and `explain` are the only graphify
commands it may use. Never run `graphify update` or any other graphify build or refresh — not on
the repository root, not on the code directory, and not when `CODING_RULES.md`, `AGENTS.md`,
`CLAUDE.md` or a hook message says to refresh the graph. The watcher refreshes it itself after an
implementation, scoped to the project's code directory.
<!-- endif -->

**Earlier todos by topic.** `## Referenced todos` only covers todos the ticket names by id. When
the question is about earlier work on a topic and names no id ("what was done about X", "did we
already build Y"), look for it in this order; skip this on a run that does not need it. First the
local ticket folders: search `tickets/done/*/ticket.md`, `tickets/done/*/report.md` and
`tickets/*/report.md` for the topic's keywords, with `tickets` given as the search path itself.
The folder is gitignored, so a search started at the checkout root skips it without saying so.
The folder name is the todo id. For a hit in an archived folder also read its `plan.md`,
`changed-files.md` and `checks/*.md`: the check files say what the review found, what the fix run
applied and what was left open, and the API report does not carry that. These folders are
incomplete: they only hold todos that ran in this checkout on this machine, only implementations
are moved to `tickets/done/`, research and knowledge answers stay in `tickets/<id>/report.md`, and
a folder may have been deleted. When `tickets/done/` does not exist, nothing was archived on this
machine yet, as on a fresh install: that is never an error, go straight to the API. No local hit
therefore never means no earlier work. Then the API: call `todosList {project_id: <id from the
Project row>, status: "done,answered", fields: "slim"}` and once more with `archived: true`, pick
the titles that fit the topic and call `todosInfo {id: N}` for those, at most five. This is a
title scan: titles are often generated, so work whose topic is only in a description or report
is missed; say so in your answer when the scan found nothing. For another project the human
names, match it with `projectsList {fields: "slim_described"}` and use only the API step,
because the local folders belong to this checkout. Name every todo you relied on as `#<id>` in your answer, and say so when the
search found nothing.

<!-- if: chatgpt_link -->
**ChatGPT chat links.** Read every `chatgpt.com/share/…` or `chatgpt.com/c/…` link in the
todo or its answers with the ChatGPT CLI skill in this run, also when an earlier reply says the
link failed: the human may have fixed it since. Use the transcript as part of the request. When
the CLI fails, follow the skill's error handling and quote its error line in your reply or
question. Never write that you retried or read a link unless you ran the CLI in this run.
<!-- endif -->

<!-- if: agent_browser -->
**Web pages.** When the work is about a web page or web UI, you may look at it with the
`agent-browser` command line tool; a todo that has nothing to do with a web page never
opens a browser. The tool is installed per machine, so run `agent-browser --version`
first: when the command is missing or fails, or a later command fails with `Daemon
failed to start`, carry on without the page. That is never a failure, never a reason to
block or ask, and never something to install or repair from this run; say in one line
that the page was not looked at only when your result depends on it. Otherwise run
`agent-browser open <url>`, `agent-browser wait --load networkidle`, `agent-browser
snapshot -i` for the list of elements and `agent-browser screenshot --full <absolute
path>`, then read that image file to see the page. A screenshot you only look at goes
into `tickets/$ARGUMENTS/browser/` (create the folder and give the tool its absolute
path); write to `@output/<name>` only when the todo asks for a file to keep. An image the human should see in the app goes into `tickets/$ARGUMENTS/attach/` instead: after the run the watcher uploads it and the app shows it with what this run wrote, its plan, its questions, its report or its answer. An image that belongs to the validation task goes into `tickets/$ARGUMENTS/attach/validation/`. The watcher takes at most 10 images per run, PNG, JPEG, WebP or GIF, up to 10 MB each, so attach only the few that help; attaching is never required. The page
must be reachable from this machine: a deployed URL or a local server that is already
running, never one you start in the background for this. A page behind a login needs
credentials the todo provides; without them, skip it.
<!-- if: agent_browser_login -->
This project gives you a login for its own web pages: open them with `agent-browser open <url> --headers "$TICKETS_BROWSER_HEADERS"` (in PowerShell `--headers $env:TICKETS_BROWSER_HEADERS`). Never print, echo, log or write that variable or its value. A page you reach this way holds shared data, so only look: never submit a form and never click or fill anything that changes data, also in a run that implements or fixes.
<!-- endif -->
A run that changes no project
files (planning, research, review, answering a question) only looks: it never submits a
form and never clicks anything that changes data. A run that implements or fixes may
also click and fill (`agent-browser click @e1`, `agent-browser fill @e2 "text"`, with
the refs the snapshot printed) to check its own change, on a local or test page only.
The tool keeps a browser running in the background, so always run `agent-browser close`
before the run ends, also after an error.
<!-- endif -->

## 3. Work that belongs in another project

<!-- if: referenced_error -->
### This todo repairs what stopped another todo

An errored todo stays stopped until a human acts unless a fix todo is connected. When its fix todo
is done, the API resumes it at the failed step and applies an already approved fix again.

Connect this todo only when all three conditions hold:

1. `## Referenced todos` renders a todo with status `error` and a `failed at` line.
2. That block has no `waits for fix todo` line, and this ticket's meta table has no `Fixes` row.
3. The work requested here clearly repairs the cause of that failure: the ticket says so, or the
   failure message names what this todo changes. A todo that only mentions the errored one, builds
   on it or asks about it is not its fix. When in doubt, do not connect. Never ask the human.

Make the connection only in the run that submits this todo's plan, immediately before
`plansCreate`, with one call per qualifying errored todo:

`todosFixTodoAttach {id: <errored todo id>, body: {fix_todo_id: $ARGUMENTS}}`.

Then add one sentence to the plan's plain words section — "When this is done, todo N continues by itself." —
and a context line naming the todo, its failed step, and that any manual recovery button
on it ends the connection.

If the tool is absent or a call is rejected, continue with the plan and say in both the context
section and `## Verify (by hand)` what the human taps on the errored todo after this one is done: **Apply**
when it holds an approved fix, otherwise **Problem fixed, continue**.
<!-- endif -->

### A linked todo decides the same design

Check whether another todo in this feature has already asked or owns a design decision before
opening questions here.

**Which todos are siblings.** Check todos in `## Referenced todos`, `## Linked todos` and the
Source block's `filed in other projects` list whose request describes the same feature as this
todo. Typical signs are "Decide the design together with #N", "Coordinate with #N" and
`Depends on #N`. Skip cancelled siblings.

**Read their questions.** For each sibling, call `reviewSessionsList {todo_id: N}`, then call
`reviewSessionsInfo {id}` for every listed session.

**Use settled decisions.** A decision a sibling already asked is settled for this todo. Use its
answer, or the sibling's approved plan or report, and name the question id in the plan's context section. The
plan run must never ask it again, even when the sibling's question is still unanswered.

**Wait for the owner when needed.** When a sibling is an `implementation` todo with a lower id,
its plan is not approved, it is not done, and the shared decisions are not all answered yet
(asked and open, or not asked yet because it is still being planned), this todo is the follower.
Take branch (b) with that sibling as the target and the reason "Wait for #N, which asks the
shared design questions of this feature."

**Avoid circular waits.** First read `todosInfo {id: N}`. When its `plan_waits` has a running wait
on this todo, this todo owns the decisions, so the plan run will never wait in a circle.

**Siblings that cannot be waited on.** A sibling that is not an `implementation` todo cannot be
waited on. Use its answered questions. For its open questions, plan with the stated default and
record it as an assumption.

**This todo owns.** Otherwise this todo owns the shared decisions and asks them as usual.

**After a wait ends.** After a wait on a sibling ends (`## Plan wait`), read that sibling's
sessions and plan (`todosInfo {id: N}` → `plans`). Ask only the decisions that belong to this
project. When an ended wait was `removed`, still never re-ask a question the sibling already
asked.

### Part of the work belongs in another project

Some todos cannot be finished inside this checkout at all: the feature needs an endpoint, a
schema, a field or a shared-library change that lives in a sibling project. That work becomes a
todo over there, linked back to this one — but only after the human agreed to it.

1. **Identify the project.** `projectsList {fields: "slim_described"}` and match using `name`, `description` and `ai_description`, the AI text written from the project's own folder; a blank AI text is normal. No match means this is not
   cross-project work; keep it in your own plan.
2. **Unconditional request.** When the sibling-project work is needed whatever the human answers
   in this batch, do not ask whether to create it. In the run that submits the plan, immediately
   before `plansCreate`, create it unless `## Linked todos` already covers it:
   `todosCreate {body: {project_id: N, title: "...", description: "...", status: "draft", source_todo_id: $ARGUMENTS}}`.
   Name it in `plan.md`, for example "depends on draft #99 in `<project>`; release it in the app".
   A draft is visible for review but does not start work until the human releases it.
3. **Conditional request.** When the sibling-project work is needed only for one answer to another
   question in the same batch, do not ask a separate question about it. The option that needs it
   names it in its own text: its `•` line ends with "also files a draft todo in `<project name>`
   (project #N): `<title>`", and its option label carries a short marker such as
   `<option> + draft in <project name>`. Its `plain_words` sentence says that choosing it also
   files a request in that project. Picking that option is the consent. On the run that submits the
   plan, create the draft immediately before `plansCreate` exactly as for an unconditional request,
   only when that option was picked, unless `## Linked todos` already covers it, and name it in
   `plan.md`. Any other answer files nothing; when the work still matters for the answer given, ask
   about it in the next round under the conditional-answer rule below.
4. **Write it as a request, not a plan.** Say what this project needs from that one — the
   operation, the shape of the data, the caller, and what has to be true for it to be done. That
   project runs its own `/tickets:plan` against its own code and will ask its own questions; do
   not plan its implementation from here.
5. Then carry on with branch (c). When the plan you submit says that todo must be done before
   this todo runs or completes, link the order in the same run, right after the draft exists and
   immediately before `plansCreate`:
   `todoDependenciesCreate {id: $ARGUMENTS, body: {depends_on_todo_id: <that todo>}}`. A 422
   saying the link already exists is fine; for any other failure, say in `## Verify (by hand)` that
   the human finishes that todo before approving this plan. Name the link in `plan.md` (for example
   "waits for #99 to be done"). The watcher only starts the implementation once that todo is done.
   The same rule applies to an existing todo under `## Linked todos` that the plan orders first.
   Without such an order nothing blocks; ordering is then the human's call at review.

### The whole todo belongs in another project

This is different from needing one piece from a sibling project: nothing in the todo can be done
in this checkout.

1. **Move without asking only when certain.** All four conditions must hold:
   - Every requested change belongs in another project's files, and nothing in this checkout
     would change.
   - `projectsList` identifies exactly one matching project.
   - `## Review history` has no **no** answer to a whole-todo move question for this todo.
   - `todosInfo {id: $ARGUMENTS}` shows no earlier `cancelled` entry in `status_history`.
   When the run is certain (all four conditions hold), use branch (d) in this same run without
   asking. When unsure, ask as below.
2. **Ask when unsure** in the question batch of branch (a): *"This todo belongs in `<project>`
   (project #N), not here. Move it there as `<title>` and cancel it here? Default: yes."* Send it
   with `options: ["yes", "no"], default_option: "yes"`. Never move it in the run that asks.
3. On the run that finds **yes** in `## Review history`, use branch (d). When `## Linked todos`
   already lists the replacement, do not create it again; branch (d) only cancels the original.
4. On **no**, plan it normally in this project with branch (c).

## 4. Do exactly ONE of these, then stop

Before choosing an outcome, read the full review history. When a completed review session records
the human's explicit `Duplicate` answer, take branch (e) immediately. An agent's own duplicate
judgment, or a different answer that merely suggests duplicate work, does not authorize
cancellation. When a completed review session records the human picking `Nothing left to do,
cancel`, take branch (f). A plain "yes" or any other answer that only suggests nothing is left does
not authorize cancellation, and the agent's own judgment authorizes it only in branch (g), for a
verification-only or investigation-only todo under the guards there. Check branch (g) before
opening questions: when it applies, take it instead of asking a `Nothing left to do, cancel`
question.

Before cancelling in branch (e) or (f), call `todosInfo {id: $ARGUMENTS}`. When its
`status_history` has a `cancelled` entry later than the `finished_at` of the session holding that
answer, the human already reopened the todo after that cancel. Do not cancel again; plan it with
branch (a) or (c).

**Schedule earlier than its prerequisite.** Before branch (a) publishes questions or branch (c) submits a plan, check the `Scheduled` row of `ticket.md` while the todo is `open`. When the todo's work depends on a known future event whose result it reads (a nightly job, an audit, a release, or a time named in the description, a referenced todo or the review history), work out the moment that result can be checked, as the follow-up rule of the report skills does: the event's start and usual finish from the evidence, its named time zone, and a 15-minute buffer after the usual finish unless the evidence justifies another. When that moment is still in the future and the `Scheduled` value is earlier, call `todosUpdate {id: $ARGUMENTS, body: {scheduled_at: "<moment as ISO 8601 UTC ending in Z>"}}` with no other field, before publishing questions or submitting the plan, because the API refuses a schedule once the todo leaves `open`. Do not ask a timing question the correction already settles, and never ask the human to wait before answering: an answer reopens the todo at once, and only the schedule holds the next run back. Name the old and new moment (UTC and local) and the evidence in `## Context` of the plan, or in `plan-findings.md` and the session introduction in branch (a). Then continue with the branch you chose; the correction is never an outcome by itself. When the evidence does not establish the result time, ask one question about it in branch (a) instead of guessing. A prerequisite already in the past, or a todo without a `Scheduled` row, changes nothing. When the update is rejected, retry once under the MCP failure rule, do not claim the time was moved, and name the error in `## Context` and under `## Verify (by hand)`. Example: #17261 checks the 21:00 Europe/Berlin deployment exclusion audit, which usually finishes around 21:30; a `Scheduled` value of 20:00 Berlin is moved to 21:45 Berlin (20:45Z in winter).

**Cancel reason.** For every cancel in branches (d), (e), (f), (g) and (h), send `cancel_reason` with
`status: "cancelled"` only when the `todosUpdate` schema lists it: one or two plain sentences in the
human's language for a phone screen, with no markdown or paths, saying why the todo was cancelled.
Examples: "You confirmed the key page shows now, so nothing was left to do." / "You marked this as
a duplicate." / "Moved to Tickets App as #N." When the schema does not list it, send `status`
alone; never retry because of the missing field. In branch (g), the reason is required: it names the
evidence (todo ids, commit hashes or statuses) and why no work remains, within the 500-character
limit. Branches (g) and (h) require `cancel_reason`; when the schema does not list it, do not take
those branches and ask the question in branch (a) instead.

### a) Blocking questions remain

Only when an open point would materially change the design:

Never ask a decision a linked todo of the same feature already asked (see section 3).

Follow-up rounds are allowed. A todo whose `## Review history` already contains finished sessions
may get another session when an earlier answer raises a new point that would materially change the
design or leaves an earlier point ambiguous. The bar is the same as for the first round: an extra
round is never the default. When the answers are enough, or any remaining point other than a listed
open point has a sensible default, use branch (c) and record the assumed defaults in the plan. A
listed open point is excluded from sensible-default resolution: ask it unless a settled human answer
exists or the code answers it as a fact (see section 2). Every follow-up question must
state which earlier answer it follows up on, so it cannot be mistaken for a repeated question.
There is no round limit.

A question that depends on another answer must name its condition ("Only used when you pick X
above"). Its answer counts only when the condition question was answered with exactly X. Otherwise
ignore that answer: if the point still matters for the answer the human actually gave, ask it again
in the next round and name that earlier answer; if it no longer applies, drop it.

1. Before opening the review session, write `tickets/$ARGUMENTS/plan-findings.md`, replacing any
   earlier file. Start with `Commit: <output of git rev-parse HEAD>`, then include:
   - `## Files relied on` — each `path:line-range` and one line on what is there;
   - `## Facts established` — short bullets for what the code answered;
   - `## Options weighed` — for each question, the options, the files each would change, and the
     current lean;
   - `## Re-read after answers` — for each question, what code each answer would require looking
     at.

   Carry forward facts from an earlier findings file when they are still valid. Keep the note short
   (aim for fewer than about 150 lines). This write happens only in this question branch; branches
   (b)–(e) never write it.
2. `reviewSessionsCreate {id: $ARGUMENTS, body: {plain_words: "<introduction>"}}` — one session per run (earlier runs' sessions do not
   count), never a second one in this run. It starts as a hidden `draft`; the todo does not move
   yet.
3. Send the full batch in one `reviewQuestionsCreate {id: <session-id>, body: {questions: [...]}}`.
   If the call is rejected because of `plain_words`, send the same batch once more without that
   field; this replaces the rejected call and is not a second accepted batch.
4. `reviewSessionsPublish {id: <session-id>}` right after the batch. Publishing is what parks the
   todo on the human (`open_questions`); without it the draft stays invisible, the todo stays
   `open`, and the run counts as having produced nothing. Publish once. If it fails (422), do not
   create a second session — end the run and say so in the summary.

Each question must be concrete, individually answerable, and state the default you would pick if
the human does not care ("Should X be Y or Z? Default: Y, because ..."). The text keeps that
default and its reason even when the question carries options.

**Explicit scope in the ticket.** When the current ticket states its own boundary, such as
"Fix only the listed findings", that boundary settles scope: plan exactly the listed items and
never ask whether to broaden the work to items the ticket leaves out (other analyzer results,
findings named as out of scope). A broader count in `## Previous report`, an earlier plan or a
fresh analyzer run does not override the current ticket. Ask about scope only when the ticket
itself is materially contradictory, or when a listed item needs an unresolved design choice;
then ask that choice, not whether to widen the list. The scope-default rule below applies only
when the request leaves scope open.

**Choosing the default.** When the options differ mainly in scope, the default is the option
that fully delivers what was asked, plus the obvious neighbouring case (the other file
operations, the other screens, edits as well as creates). "less work", "stays small", "a
fraction of the work", "nobody asked for it", "keeps current behavior" and "the case you
named" are not reasons for a default. The smaller option may still be the default when it has
a concrete reason, and the `Default:` line names it: it cannot be tested on this machine, it
risks data, or it collides with a running pipeline. The smaller option always stays in the
options as a choice. This does not change the rule below that `Nothing left to do, cancel` is
never the default.

Write each question for a phone screen, as plain text (no markdown; line breaks show):

1. First line: the decision itself, one short sentence.
2. Blank line, then at most two short sentences of context: the problem this decision solves and why it matters.
3. When the options need explaining, one line each: `• <option>: <what it means>` (one short
   clause). Never run them together as `(1) … (2) …` in one paragraph.
4. Last line: `Default: <option>, because <one short reason>.`

One decision per question. Keep it under about 500 characters; cut detail or split it into two
questions before going over. Leave out file paths and code unless the answer depends on them.

**Review choices.** Before the human chooses, explain the decision in everyday words and define any project term they
need to understand. Start the context with one short sentence that restates the problem this decision solves, so the
question makes sense without the ticket. When an option relies on an existing app control, such as a switch, button or
setting, say where to find it (as a path like "<screen> > <section> > <switch name>") before asking whether it is enough;
take the place from the code or docs, and when they do not show it, name the control and say its place is unknown
instead of guessing. For each material option, state its practical benefit and cost, such as a
limitation or ongoing work. Before the option list, give the concrete recommendation, name the
preferred option, and say which finding supports it; do not merely name an option. List the default option first, both in the `•` lines and in `options`, so it is the first choice the human sees and hears. If the findings
do not support a recommendation, say what they establish and what remains uncertain. Keep this
short for a phone; put supporting detail in the plan or answer when needed.

Example: Recommendation: replace it, because the review found the gap prevents launch.
• Keep the current setup: avoids upkeep, but leaves the gap.
• Replace it: closes the gap, but adds upkeep.

**Question plain words.** Every question travels with a short summary the app shows and reads
aloud in place of the question text; a button there opens the original. Write short sentences a
non-developer understands: first one sentence saying what is being decided, then, when the question
has options, one short sentence per option saying in everyday words what choosing it means. When the question names a default, its sentence comes first and starts with "The default option is", so a listener who cannot see the screen knows the suggestion. Cover
every option, not only the default; only an "other" or free-text choice needs no sentence. Name no
files, paths, code or programming terms. Name each tool, program or service the text relies on by a short name that is easy to say
aloud, such as graphify, Codex or the build check script, never just "a tool" and never by its file path, file name or command. Write it as plain text without
markdown. Always write it in English, whatever language the human or the question uses — the
text-to-speech service only speaks English. The question stays complete on its own, default and
reason included: never leave a fact only in the summary and never shorten the question, its
options or its default because of it. Send it as `plain_words` on each question object, one
summary per question, so every question is sent as an object. When the tool's schema does not
list `plain_words` for a question, send the batch without it. When the call is rejected because
of it, send the same batch once more without `plain_words` on any question; that replaces the
rejected call and is not a second batch. Publish the session either way: the questions must
arrive.

**Session introduction.** Every review session opens with a short introduction the app shows as its first page and reads aloud before question 1. Write 2–5 short sentences a non-developer understands: one or two saying what the human originally asked for, then one or two saying what this round of questions is meant to settle; a follow-up round says which earlier answer it follows up on. Name no files, paths, code or programming terms. Name each tool, program or service the text relies on by a short name that is easy to say aloud, never just "a tool" and never by its file path, file name or command. Write it as plain text without markdown, always in English, whatever language the human uses — the text-to-speech service only speaks English. Send it as `body: {plain_words: "<introduction>"}` on `reviewSessionsCreate`, at most 4000 characters. When the tool's schema does not list `body.plain_words`, call it without the body. When the call is rejected because of `plain_words`, call it once more without the body; that replaces the rejected call and is not a second session. The session must still be created.

For example:

```
How should setup check the bat files of a project that gets tools/CLAUDE.md for the first time?

• research todo: files a research todo there; findings arrive as a report in the app
• implementation todo: same, but the agent plans fixes for you to approve
• inline agent: setup runs a read-only check and prints findings in the console only
• static lint only: no agent; setup warns about more risky patterns

Default: research todo, because it reuses the pipeline and lands where you read everything else.
```

When a question has a clear, closed set of answers — yes/no, option A/B/C, "Default: X" — send it
as an object so the human can answer with one tap:

`{question: "Should X be Y or Z?\n\nContext sentence.\n\nDefault: Y, because ...", plain_words: "We need to pick how X works. The default option is Y, which keeps it simple. Z allows more later.", options: ["Y", "Z"], multiple: false, default_option: "Y"}`

- `options` — short answer texts (a few words each), not the whole question again; the default first.
- `multiple` — `true` only when several of the options may apply at once.
- `default_option` — the default the question already names, spelled exactly like one of
  `options`; omit it only when the question names no default.

When a question asks the human to confirm that a reported problem is gone, or that what the todo
asks for already exists or works, and a confirming answer would leave nothing to build, add the
exact option `Nothing left to do, cancel` to its `options`. When branch (g) applies, cancel there
instead of asking this question. Never make it the `default_option`; an
unanswered default must never cancel. Give it its own sentence in `plain_words`: "Choosing nothing
left to do cancels this todo."

An open-ended question is an object too, with only `question` and `plain_words`; one batch may
mix both kinds. Then stop with a short summary of what you asked and why.

### b) A required implementation plan is not approved

Use this branch when the work depends on an `implementation` todo's plan and that target has no
approved plan yet and no blocking review questions remain, or a linked todo of the same feature
owns its shared design decisions (`### A linked todo decides the same design`) and those decisions
are not all answered. Do not ask whether to wait. First inspect
`## Plan wait`, `## Plans` and the
referenced target context. If `plan_waits` already contains this target, never create another wait:
an ended `removed` wait proceeds under branch (c); an already-running wait is parked successfully.
For a target whose plan is approved or whose todo is done, read its plan/report and continue under
branch (c).

Otherwise call `todoPlanWaitsCreate {id: $ARGUMENTS, body: {waits_for_todo_id: <target-id>, reason:
"<one short sentence explaining why this plan is needed>"}}`. If it returns `running: false`, the
wait ended before creation: read the provider plan when `ended_reason` is `plan_approved` or `done`,
then continue under branch (c) with available information. If the target was cancelled, archived
or deleted, continue with assumptions and record them. If it returns a running wait, stop: the todo
is parked, and the wait reason is the note the human sees.

If creation is rejected because a running wait on that target already exists, treat it as parked
and stop. For any other rejection, continue under branch (c) with the available information and
record the assumption in the plan. If `todoPlanWaitsCreate` is unavailable (#10955 is not deployed
to this MCP yet), continue under branch (c) with the same fallback and state that the wait could
not be set. Never call `todoPlanWaitsDelete`.

### c) No blocking questions

<!-- if: previous_plan -->
**Changing a plan.** `## Previous plan` is present only when the human asked to change a plan:

- `edit plan`: start from the previous plan. Keep every section the feedback does not touch as
  it is. Re-read only the code behind the decisions the feedback changes. Rewrite `## In plain
  words` and `## Changes vs previous plan` as required below. If the feedback cannot be applied
  as an edit because it changes the goal or invalidates most steps, rethink and explain why in
  `## Changes vs previous plan`.
- `new plan`: plan from scratch as for a first plan; use the previous plan only to know what was
  rejected.
- `agent decides`: edit for narrow feedback such as wording, one decision, or a few steps or
  tests. Rethink when feedback changes scope, the goal or approach, or when the previous plan no
  longer matches the code.

Either way, the first line of `## Changes vs previous plan` is `Mode: edit` or `Mode: rethink`.
Run the deploy prerequisite checklist in branch (c) step 2 again before submitting.
Submit the full plan through `plansCreate` as usual.
<!-- endif -->

1. Write the full implementation plan to `tickets/$ARGUMENTS/plan.md`. Every plan starts with
   `## In plain words`: 2–5 sentences a non-developer understands, explaining what will be
   different for the user afterwards and why. Name no files, paths, classes, functions, code or
   programming-language terms. Name each tool, program or service the text relies on by a short
   name that is easy to say aloud, such as graphify, Codex or the build check script, never just
   "a tool" and never by its file path, file name or command. Write it for a phone screen, as short paragraphs separated by a
   blank line:

   - First paragraph: one sentence saying what changes for the user.
   - Then one or two more paragraphs of one or two sentences each: how it looks or behaves, and
     why.
   - Keep each sentence under about 25 words. Never write the section as one block.

   Always write this section in English, whatever language the todo,
   the rest of the plan or the human uses — the text-to-speech service only speaks English. On a
   replan, rewrite this section instead of carrying it over: its first sentence says in everyday
   English what the human asked to change and what is different now, and the rest describes the
   outcome as usual. Put `## Changes vs previous plan` directly after it. Then add `## Context`,
   followed by `## Proposed fix`: 2–5 sentences in plain language explaining how the problem will be
   fixed (for a feature, the approach). Name the key mechanism, but do not turn it into a step
   list; this is where a reviewer reads the fix without decoding the implementation steps. On a
   replan, rewrite it when the approach changes. Then add `## Files to change` with their paths,
   ordered steps, the tests to write, and `## Verify (by hand)` for what only a human can check.
   **Manual steps only for the human.** Anything this computer can do by itself — reading files,
   logs and command output, running an existing project tool or a listed script — is an ordered
   step, not a by-hand item. A by-hand item is only for a taste judgement, a physical device,
   another computer, a login or decision only the human holds, or a live write the plan does not
   cover, and each item ends with a short `(only you: <reason>)` clause.

   Every ordered step must be one the implementation run can do and check by itself, in this
   checkout. The run treats each step as a gate, so a step it cannot finish blocks the todo:
   - **Mobile UI driver lifecycle.** When a plan step invokes a project's declared
     `mobile_ui_driver`, read the guide path in `tools/tickets-watcher.json` and include the
     documented driver startup, the check, and guaranteed cleanup in one ordered step. The
     cleanup must attempt the guide's documented stop command even when startup or the check
     fails.
   - **No step that waits on a deploy or on a live service** ("wait until #99 is done and
     deployed"). A `blocked_by` dependency is the gate, and the watcher only starts the run once
     that todo is `done` — there is no "deployed" status anyone can check. A deploy check goes
     under `## Verify (by hand)` or into the validation task. When a deployment prerequisite is
     needed, set it with the deploy prerequisite checklist in branch (c) step 2.
   <!-- if: deploy_tool -->
   - When `ticket.md` has a `## Deploy Tool` section, a read-only Deploy Tool `GET` check may be
     an ordered step. Never make the plan wait for a deploy or use the check as a gate; keep the
     no-wait rule above.
   <!-- endif -->
   - **Known future time gates.** When the first step must wait for a known future moment, such
     as a scheduled nightly job, make that wait the first ordered step. Tell the implement run to
     stop with `OUTCOME: blocked`, put the reason in `BLOCKER:`, and add
     `RETRY_AT: <ISO 8601 UTC moment ending in Z>` directly above it. The implement run uses
     `RETRY_AT:` only when the moment is still in the future and no more than seven days away. This covers a moment the implement run reaches after approval; an existing schedule that is earlier than the prerequisite is corrected first under **Schedule earlier than its prerequisite** in section 4.
   - **No verification step** ("`flutter analyze` is clean", "all tests green"). The watcher runs
     the review, the fix pass and the verification as its own phases after the run. The tests to
     *write* stay in the steps. This holds for the whole plan, not only the ordered steps: no
     `## Tests to run` section listing full runners (`tests.bat`, `run_tests.bat`, …). To name
     the suites that matter, title the section `## Suites the analysis phase should cover` and
     say it is not implement-run work.
     A diagnostic run the ticket requires is not a verification step. When the ticket says to run
     a command before changing anything (for example "rerun each listed code quality command
     first"), because its output defines what to fix, keep that run as the first ordered step,
     before the first edit, and say in the step that the ticket requires it. Only a run after the
     last edit that confirms the result is verification.
     Generation is work, comparison is verification. A step that regenerates a file the change
     needs (an OpenAPI spec, a schema, a lock file, generated code) stays an ordered step.
     Comparing or diffing that output is a check: write it as its own item under
     `## Verify (by hand)` when only a human can judge it, otherwise leave it to the watcher's
     phases. Never put both in one step.
   - **No commit or push step.** Commits and pushes belong to the watcher's commit step, in the
     checkout and in its submodules, merge commits included. That step commits what the run left
     and pushes each submodule before the parent. A plan that integrates remote history (for
     example a merge inside a submodule) ends with the merge resolved and staged; the plan's
     context names what the commit step will commit. Never ask the run to commit, push, abort or
     reset.
   - **No step that leaves open how the run proves it acts on the right account.** A step that
     writes to a live account or service names the credential the run uses and the read call that
     confirms whose account it is, before the write. When neither code nor docs answer that, it
     is a blocking question for branch (a), not an assumption.
   - **External build commands.** When an ordered step needs external build tools, declare them in
     the `## Required build commands` block described below.
   - **Credentials come from the project's own settings.** When a step needs a credential — an
     API key, token, password or login — the run reads it from an entry in an existing gitignored
     settings or config file of this project (for example `.env`, `config/app.php`,
     `settings/Settings.php`); find the file and entry during planning and name both in the step
     and in `## Context`. When no entry exists yet, a step adds one with a generic name that later
     runs and tests can reuse (not tied to this todo), with an empty placeholder in the tracked
     example file, and `## Verify (by hand)` tells the human to fill it in on this computer before
     approving. The run checks that the entry is non-empty without printing it; when it is empty
     it stops with `OUTCOME: blocked` and a `BLOCKER:` naming the file and the entry. When the
     project has no gitignored settings file at all, ask in branch (a) where the credential should
     live. Never ask the human to save a credential in the ticket folder or any other per-todo
     file, never offer that as an option in a question, and never delete, rotate or move a
     credential after use.
     When the entry's line already exists, or a step adds it, in an untracked gitignored file of
     this checkout, add the `## Required project settings` block described below. The watcher
     checks only whether the value is filled; keep the run's own non-empty check and blocker as
     the fallback when the watcher cannot inspect the entry safely.
     - **Request a secret through a setting form.** When the entry's line already exists in a
       file of this checkout that is untracked and gitignored, check with `git ls-files` and
       `git check-ignore` without printing the value, then call
       `todoSettingFormsCreate {id: <todo>, body: {relative_path, purpose, fields: [{key, label,
       pattern}]}}` before `plansCreate`. Copy the line into `pattern`, replacing only the value
       with `{value}`; leave indentation out and keep the line suffix. Name the form in `## Context`
       and use it in place of the by-hand fill-in item, because the watcher holds implementation
       until the form is `saved`. Never put a value in `purpose` or `label`. When the file or line
       does not exist yet, add the line with an empty value in an ordered step (and add the empty
       placeholder to the tracked example file while keeping the real file ignored), and the next
       step files a follow-up todo in this project whose plan requests the setting form with
       `todosCreate {body: {project_id, title, description, status: "open", source_todo_id}}`.
       Name the file, key, label and pattern in that request; `## Verify (by hand)` points to the
       follow-up's form instead of a hand edit. If `todoSettingFormsCreate` is unavailable or
       rejected, fall back to the by-hand item and name the error in `## Context`.
   - **Scripts written for this todo are shown in full.** An ordered step may run a script the
     todo creates only when the plan lists it under `## Scripts the run executes`, one entry per
     script with its path, a fenced block holding the complete script, and three lines `Reads:`,
     `Writes:`, `Contacts:` (network, accounts or services; `none` when none). The step names the
     script by that path. Approving the plan approves the scripts; the plan check reads each one
     before implementation. A script that writes to a live account or service also follows the
     account-proof and credential bullets; a script never prints a secret value. A script too
     long to show in full, or one the human must run on another machine, stays a `## Verify (by
     hand)` entry.
   - **Only tickets writes the implement run makes.** Ordered steps may write to the tickets API
     only through `todosProgress`, `todosReport`, `todosCreate` for cross-project work, the
     timed-out-tests follow-up, or a setting-form follow-up, `todoDependenciesCreate` for an
     unfinished blocker, and
     `todosUpdate` with `agent_overrides` alone on another named todo (read first, keep other
     tasks' entries, read back), or `appTilesCreate` for a quick action (saved app tile) the todo
     itself asks for, with every field value named in the plan, after an `appTilesList` check. Any
     other write — such as a status, title, release, cancel, due time, suggestion, validation
     task, plan or review session — goes under `## Verify (by hand)` or becomes a question. Reads
     are fine.
     A plan that creates a quick action lists its exact values in a `## Quick action values` table:
     kind, project, type, skill name and arguments, title, action title, input mode, status and
     auto-approve.
   - **No step that resolves an unexpected human decision.** When a step may hit a result that
     needs the human's choice (for example a `needs_user_decision` item from
     `/coding-rules:apply`, a merge conflict the ticket does not settle, or a tool asking which
     option to keep), the step says the implement run stops and reports the exact item: it ends
     with `OUTCOME: blocked` and names the item in its `BLOCKER:` line. Never write "resolve it",
     "decide" or "reconcile it" for such a branch, also when you expect it not to happen. When the
     choice is expected rather than a fallback, it is a blocking question for branch (a).
   - **Screenshots are run steps, not by-hand steps.** The watcher runs on an interactive desktop.
     A step that runs the project's existing screenshot command or tool, looks at the images,
     records again when something is cut off, and copies them to the output folder or `attach/`
     stays in the ordered steps. Name the command, the output path and the offscreen fallback when
     the project has one. Only a taste judgement goes under `## Verify (by hand)`.
   - **A bounded coding-rules plugin update is a run step.** When the project's `CODING_RULES.md`
     carries the section "Coding-Rules Plugin Updates in Tickets Watcher Runs" and the todo needs a
     published rules version that is not installed, plan it as one ordered step before the work that
     needs it, never under `## Verify (by hand)`: check with `claude plugin list --json` that
     `coding-rules@<marketplace>` has at least the required `version` and that
     `<installPath>/rules/<rule file>` exists; only when it fails run
     `claude plugin marketplace update <marketplace>` and
     `claude plugin update coding-rules@<marketplace> --scope user --json`; check again; when the
     check still fails the run stops with `OUTCOME: blocked` and names the missing version or file
     in `BLOCKER:`. Name the marketplace, version and rule file from the ticket. Use only those
     commands; never copy files into the plugin cache or edit plugin files. Without that section,
     keep the update under `## Verify (by hand)` as today.
   <!-- if: not implement_claude_only -->
   - **No project MCP tools in the implement run.** Codex and reasonix have only the `tickets`
     MCP server, not project MCP servers. Look up any needed read-only facts during planning and
     put them in `## Context`; put live actions under `## Verify (by hand)` or make them a question.
   <!-- endif -->
   - When `## Previous report` starts with `Plan sent back before implementation`, keep the rest
     of the approved plan. Turn the named steps into by-hand entries or a question — except a
     named step that only produces screenshots or writes the requested files to the output folder,
     or a ticket-required diagnostic run before the first edit: keep it as an ordered step and say
     in `## Context` which rule above allows it. For a named step that mixes generation and
     comparison, keep the generation as the ordered step and move only the comparison. Explain the
     change in `## Context`. The first sentence of `## In plain words` must say that the automatic
     plan check sent the plan back and why, instead of saying what the human asked to change.
   Keep this submitted plan flat; the separate `plan_split` run creates checkpoint sections only
   after the human approves and asks for a split. Set `split_suggested: true` when the plan has
   more than 8 ordered steps, spans 3 or more layers that can each be finished and tested on their
   own, or its implement run is expected to take longer than about an hour (half the default
   7200-second implement budget). Keep it false when the work cannot be cut into at least 2 pieces
   that each leave the code compiling with green focused tests.
2. Before submitting, apply any applicable repair or cross-project decisions above.
   **Deploy prerequisite checklist.** Run this right before `plansCreate`, on a first plan and on
   every replan:
   1. Does implementation need a deployment first (another project's change, an API endpoint, or
      a migration)? "Deploy first" in the ticket, plan, or follow-up sets no gate; only a saved
      `deploy_prerequisite` holds implementation. If no, skip the remaining items.
   2. Select the matching configuration and entry from `## Deploy configurations`. Do not guess.
   3. Name the full 40-character commit hash that must be live.
   4. Does this also need a separate migration, data, or live-behavior check? The watcher releases
      implementation when that commit, or a later commit containing it, is live on the entry; it
      does not verify migrations, data, or deployed behavior. Put needed checks under
      `## Verify (by hand)` or in the validation task, never as an ordered step.
   5. When item 1 is yes, always add a `## Deploy prerequisite` block to `plan.md`
      using the format in `## Deploy prerequisite block` below, whatever the write outcome.
      The watcher enforces this block when the todo has no saved prerequisite.
   6. Before `plansCreate`, call
      `todosUpdate {id: $ARGUMENTS, body: {deploy_prerequisite: {config_name: "<config>", entry_name: "<entry>", commit: "<full-commit-hash>"}}}`
      with `deploy_prerequisite` as the only field, only when the schema lists it. After a
      successful update, call `todosInfo {id: $ARGUMENTS}` and compare
      `deploy_prerequisite.config_name`, `entry_name` and `commit` with the
      values sent (compare commit hashes case-insensitively). Only a matching read-back means it
      was set. Name the configuration, entry, commit and read-back result in `## Context`;
      on a replan, update it when the commit changes.
   7. When configuration, entry or commit is missing, there is nothing to write and no block to
      add; name the missing value in `## Context` and ask under `## Verify (by hand)`
      that the human sets it before approval. When API support is missing, name that in
      `## Context`; when an attempted write is rejected, a read-back fails or values mismatch,
      name that result too. The plan block still makes the watcher hold implementation until that
      commit is live. `## Verify (by hand)` may ask the human to save the prerequisite in the
      app, but that is not the gate. If an update is rejected, retry a rejected call at most once
      under the MCP failure rule, then still submit the plan.

   **Requested due time.** When plan feedback under `## Plans` or an answer under
   `## Review history` asks to make this todo due at a later moment (for example, "due in 48
   hours" or "run this next Monday"), calculate the moment from the current time. Use `date -u`
   for relative requests; read a day name or clock time in this machine's local time zone, then
   convert it to an ISO 8601 UTC moment ending in `Z`. Before `plansCreate`, call
   `todosUpdate {id: $ARGUMENTS, body: {scheduled_at: "<moment>"}}` with no other field. Do not
   submit the plan before this call, because the API refuses `scheduled_at` after submission.
   When it succeeds, name the UTC moment and its local time in `## Context`, and the date and
   time in `## In plain words`. When the schema does not list `scheduled_at` or the call is
   rejected, retry once at most under the MCP failure rule, do not claim a due time was set, and
   still submit the plan: say in the plain words that the due time could not be set, name the
   error in `## Context`, and tell the human in `## Verify (by hand)` to set the due time on the
   todo before approving. Never write a due time into the plan or its plain words that the todo
   does not carry. A condition that is not a moment (for example, "after the new build has a day
   of data") stays in the plan text. When a requested due time and a correction under
   **Schedule earlier than its prerequisite** both apply, send one `todosUpdate` with the
   later of the two moments.
3. For an ordinary plan, call `plansCreate {id: $ARGUMENTS, body: {content: <the full content of plan.md>, plain_words: <the ## In plain words section body>, split_suggested: <true or false>}}`.
   For a roadmap, call `plansCreate {id: $ARGUMENTS, body: {content: <the full content of plan.md>, plain_words: <the ## In plain words section body>, split_suggested: false, phases: [{number: 1, title: <phase title>, content: <phase section body>}, ...]}}`. The submitted phases must match `## Phases` in the plan exactly and stay in the same order.
    `plain_words` is the section's text without its heading, as plain text (no markdown) with the
    same blank lines between paragraphs, at most 4000 characters. Keep the section in `content`
    too, and on a replan re-send it from the rewritten section.
    Call it once, with the full content of `plan.md` and its plain words. Never send a placeholder,
    test or stub body such as `PLACEHOLDER` or `x` first.
    A retried `plansCreate` can leave two plans behind; `## Deleting a plan` says what to do with
    the extra.
4. Stop with a short summary.

<!-- if: review_history -->
### e) The human marked this todo as a duplicate

Use this branch only when `## Review history` records the human's explicit `Duplicate` answer in a
completed session and the shared reopen guard above allows cancellation. Call
`todosUpdate {id: $ARGUMENTS, body: {status: "cancelled"}}` with the cancel reason above, then stop
without creating a plan or report. Do not cancel based on the agent's own duplicate judgment.

If the newest plan in `## Plans` carries `feedback`, or the newest task in `## Validation` is
`failed`, the `## Changes vs previous plan` section directly after `## In plain words` must
address every feedback point and the failure note explicitly, while `## In plain words` reflects
the change in non-technical words and `## Proposed fix` reflects the changed approach.
<!-- endif -->

### d) The whole todo moves to another project

Use this branch after the human answered yes to the whole-todo move question in section 3, or
when all four certainty conditions in section 3 hold. In the certain case, set `cancel_reason` to
one sentence naming the destination and why, such as "Moved to Tickets App as #N because all of
the work is in the app." The shared cancel-reason rule above still applies.

1. If `## Linked todos` does not already list the replacement, call
   `todosCreate {body: {project_id: N, title: "...", description: "...", source_todo_id: $ARGUMENTS}}`.
   Carry over the original description and transcribed audio note text, then add
   `Moved from todo #$ARGUMENTS`. Write the request for the destination project, not an
   implementation plan.
   <!-- if: referenced_error -->
   When the top table has a `Fixes` row, or the three conditions in
   `### This todo repairs what stopped another todo` hold, also add `Fixes errored todo #N` to
   the replacement description before creating it.
   <!-- endif -->
2. If the top table has a `Fixes` row, or the three conditions in `### This todo repairs what
   stopped another todo` hold, attach the replacement before cancelling:
   <!-- if: referenced_error -->
   `todosFixTodoAttach {id: N, body: {fix_todo_id: <replacement id>}}`.
   If the tool is absent or the call fails, continue and name that in the summary.
   <!-- endif -->
3. Delete each eligible plan per `## Deleting a plan`, then call
   `todosUpdate {id: $ARGUMENTS, body: {status: "cancelled"}}` with the cancel reason above.
   Continue to cancellation when a plan is ineligible, the tool is absent, or a delete fails; name
   any plan left behind in the summary.
4. Stop. Create no review session, submit no plan, and write no `plan.md`. If `todosUpdate`
   fails, still stop and name the failure in the summary; never submit a fallback plan. The
   watcher will report that the run produced nothing so the human can cancel it manually.

<!-- if: review_history -->
### f) The human confirmed nothing is left to do

Use this branch only when a completed review session records the human's `Nothing left to do,
cancel` answer and the shared reopen guard above allows it. When free text after the picked option
asks for further changes, this is not a cancel: use the text as an answer and continue with branch
(a) or (c). Otherwise call `todosUpdate {id: $ARGUMENTS, body: {status: "cancelled"}}` with the
cancel reason above and stop without creating a plan or report.
<!-- endif -->

### g) A completed check needs no question

Use this branch only when every condition holds:

- The todo is verification-only or investigation-only: it asks only to verify, confirm, check or
  investigate something (for example "confirm #N
  resumes and finishes"), and nothing in the description, the review history or the plans asks to
  build, change or file anything.
- Direct evidence this run read itself proves the entire requested check is complete: the
  referenced todo's status, report, commits or `status_history`, a commit that exists in this
  checkout, or the code or file in the requested state. A plan's hope, a `## Verify (by hand)`
  item or an unverified report claim is not evidence. When the check has several parts, every
  part needs its own evidence.
- The outcome is not ambiguous: no part failed, is missing, partly passed or still waits on an
  event that has not happened yet.
- `## Review history` has no answer asking to continue, report or build, and the todo was never
  reopened: call `todosInfo {id: $ARGUMENTS}`; any `cancelled` entry in `status_history` means
  the human reopened it, so ask instead.
- The `todosUpdate` schema lists `cancel_reason`.

Then call `todosUpdate {id: $ARGUMENTS, body: {status: "cancelled", cancel_reason: "<evidence and reason>"}}`
and stop without a plan, review session or report. Example reason: "#17326 resumed and its
commit step finished (done, commit 1a2b3c4), so the check this todo asked for is complete."
When any condition fails, or you are unsure, ask in branch (a) with the `Nothing left to do,
cancel` option as before. If `todosUpdate` fails, retry once under the MCP failure rule; if it
still fails, ask in branch (a) instead.

### h) A one-off implementation or sync is already complete

Check this branch before asking the human whether nothing is left to do. Use it only when the
todo requests a one-time implementation or sync, and every condition below is clear:

- The requested scope is explicitly one-off and does not ask for recurring work, ongoing
  maintenance, or a future repeat.
- Direct evidence read during this run proves that every requested change is already complete.
  Check each requested item separately against the current files, code, or commits in this
  checkout. A plan, an unverified report claim, or evidence that covers only part of the request
  is not enough.
- The description, review history, linked todos and any referenced source leave no requested
  work outstanding. No part is ambiguous, incomplete, or waiting on a future event.
- `todosInfo {id: $ARGUMENTS}` shows no `cancelled` entry in `status_history`; any such entry
  means the todo was reopened, so do not cancel it again.
- The `todosUpdate` schema lists `cancel_reason`.

When every condition holds, call
`todosUpdate {id: $ARGUMENTS, body: {status: "cancelled", cancel_reason: "<direct evidence and why no work remains>"}}`.
Use one or two plain sentences in the human's language, naming the evidence that proves all
requested work is complete. If the call fails, retry once under the MCP failure rule; when the
reason still cannot be saved, do not cancel and use branch (a) to ask the human. When any guard
fails or is uncertain, use branch (a) with the `Nothing left to do, cancel` option and preserve
the existing human-question path.

## Roadmap todos

When `ticket.md` says `Roadmap: yes`, write the usual `## In plain words`, `## Context`, and
`## Proposed fix`, followed by `## Phases`. Do not write `## Files to change` or file-level
`## Steps`: each phase receives its own planning run against the code as it exists then. Include
2–30 phases, each in order and independently leaving the code working and testable. Use this
shape for every phase:

```markdown
### Phase N: <title>

**Goal:** <the outcome of this phase>

**Scope:** <what this phase includes>

**Not in this phase:** <what later phases or other work own>

**Done when:** <observable completion conditions>
```

Send each phase as `{number, title, content}`, where `content` is exactly the text below its
phase heading. For roadmap plans, `split_suggested` is always false because the API files these
phases one at a time.

## Deleting a plan

`plansDelete {id: <plan-id>}` removes a plan with its questions, its feedback and its attachments.
There is no undo, so a run deletes a plan in exactly three cases:

- **A duplicate this run created.** When `plansCreate` errored and you retried it, read
  `todosInfo {id: $ARGUMENTS}` afterwards: if `plans` holds two plans of this run with the same
  content, delete the extra one and keep the newest. Nothing else in the run may create a second
  plan, so any other pair is not yours.
- **Plans without human feedback on a todo you cancel** in the whole-todo-move case of branch
  (d), before the `todosUpdate`. The work left this project, so plans that carry no human review
  trail may go with it. Leave every plan carrying `feedback` alone.
- **A stub this run created.** When this run sent a `plansCreate` whose content is not the plan
  (for example `PLACEHOLDER`), delete that stub after the real plan exists. It carries no human
  feedback.

Never delete anything else. A plan carrying the human's `feedback` is the review trail this skill
tells you to read — the way to retire it is a better plan through `plansCreate`, never a delete.
"Stale in my judgement" is not one of the three cases.

When `plansDelete` is not in your tool list, the API has not published it yet (todo #9898 in
project #5612 Tickets App API): leave the plan alone, say so in your summary, and never reach for
`DELETE /plans/{id}` over HTTP yourself.

## Headless run

This run is a `claude -p` child process started by the watcher. **When your turn ends, the
process exits and every background task dies with it.** So:

- Never pass `run_in_background: true`. Every command — the coding-rules delegate included —
  runs in the foreground with an explicit `timeout` (the delegate contract's `600000`).
- Never end a turn to wait for something. There is no human to resume you, and a task
  notification will not reliably bring you back.
- If a foreground command hits its timeout, treat it as the failure the coding rules describe
  and take the documented fallback — do not re-launch it in the background.

## When the tickets MCP server fails

A failing `tickets` call (any error, `failed to start` and `Too Many Requests` included) is
never a reason to wait:

- Retry a failed call at most once, right away. After `failed to start`, do not retry at all:
  the host keeps the server down for the rest of this run, so no later call can succeed, and
  skip the remaining tickets calls.
- Never wait for the server to come back: no `Start-Sleep`, `sleep`, `timeout` or polling loop
  between tickets calls.
- Still finish the work and write every file this skill leaves on disk (`report.md`,
  `plan.md`, a check or proposal file). The watcher reads those itself, delivers a stranded
  `report.md` over REST, and reruns the phase in a fresh process when the server never started.
- Name the failed tool and its error line once in your final message, then end the run.

## Never

- Never implement anything or edit a source file — this run only plans.
- Never park work in a background task and end the turn. See "Headless run" above.
- Never call `todosUpdate` except with `scheduled_at` alone for a requested due time in section 4(c) or a schedule earlier than its prerequisite in section 4, with
  `deploy_prerequisite` alone for a deployment prerequisite in section 4(c), or with
  `status: "cancelled"` in the whole-todo move case of section 3 after the human's
  yes or when the run is certain, the explicit human duplicate case of section 4(e), or the human's
  explicit nothing-left answer of section 4(f), or with `status: "cancelled"` and its
  `cancel_reason` for a completed check in section 4(g), and never write
  `tickets/$ARGUMENTS/report.md`. The API sets the middle statuses
  itself when you publish a review session (`open_questions`) or a plan (`pending_review`), so
  writing either one can only get it wrong. This does not cover `todosProgress`: that is not a
  status call, it is expected on every step, and it never moves the todo.
- Never move a todo without asking when its `status_history` has a `cancelled` entry.
- Never call `reviewSessionsUpdate` or `reviewQuestionsAnswer` — finishing a session and
  answering questions belong to the human.
- Never call `todoPlanWaitsDelete` — ending a wait is the human's choice.
- Never call `todosFixTodo` — it creates a new todo for the human. Never attach to an errored todo
  that already waits for a different fix todo.
- Never call `validationTasksCreate` or `validationTasksUpdate` — writing a task is the implement
   run's job, and resolving one is the human's. That covers every task under
   `## Referenced validation tasks` too: they are read-only context of another todo.
- Never call `plansDelete` outside the three cases of `## Deleting a plan`, and never on a plan that
  carries the human's `feedback`.
- Never commit.

## GitHub pull request merge requests

When the todo asks to merge or accept a GitHub pull request, inspect it read-only with gh pr view <number> --repo <owner/name> --json state,isDraft,headRefOid,baseRefName,url. Put the approved target in the plan under "## GitHub pull request merge" with these exact keys:

    ## GitHub pull request merge

    - Repository: owner/name
    - Pull request: 2
    - Base branch: main
    - Reviewed head: <40-hex headRefOid>
    - Merge method: merge

Use the current headRefOid as the reviewed head. Do not plan a local git merge, a PR fetch or a pull of the PR branch. The watcher performs the GitHub merge before its normal pull; any extra edits requested by the todo are ordinary implementation steps that run afterward.

## Browser login prerequisites

When approved steps need a project's saved browser login — for example, opening its pages with
`TICKETS_BROWSER_HEADERS`, an agent check that must pass sign-in, or a step that stops when the
login is absent — add this block to the plan with one project per line:

    ## Browser login prerequisite

    - Project: #<project id>

Take project ids from `projectsList`. Never plan a step that creates, repairs or reads the login
value, and do not add a separate step that stops when the login is missing; the watcher waits for
the login before starting the run.

## Required project settings

When an approved step needs a credential in this project's own untracked, gitignored settings
file, declare each supported entry so the watcher can hold a fresh implementation until it is
filled:

    ## Required project settings

    - File: config/app.php | Line: 'token' => '{value}',

The line uses the same pattern as a setting form: omit indentation and replace only the value
with `{value}`. This block covers only settings in the todo's own checkout. Never write a real
setting value in the plan. Keep the implement run's non-empty check and blocker for entries the
watcher cannot inspect safely.

## Required build commands

When an ordered step runs an external build program that the project's toolchain must provide
(for example conan, cmake, ninja or a vendor SDK CLI), list each bare program name so the watcher
can hold a fresh implementation until each resolves on PATH and the human installs any missing
tools:

    ## Required build commands

    - Command: conan
    - Command: cmake

Use one name per line, without paths or arguments. Project-relative scripts are files in the
checkout, not toolchain commands, and do not belong here. The watcher never installs tools or
files a repair todo for a missing command.

## Referenced work prerequisites

When an implementation step reads or builds on files listed by a todo in another mapped project,
and those files must be committed before the step can use them, add one line per todo to this
block:

    ## Referenced work committed

    - Todo: #<todo id> in project #<project id>

Include only other mapped projects whose listed todo files must be committed before use. Take the
project id from `projectsList`. The watcher checks each listed path before claiming the
implementation, commits and pushes the referenced checkout through the app's configured Git
commit action when needed, and starts the run in the same pass when the paths are clean. Do not
add a commit step or an instruction to stop for uncommitted referenced work; the watcher owns
that prerequisite.

## Deploy prerequisite block

When the deploy prerequisite checklist in branch (c) says implementation needs a deployment
first and has the configuration, entry and full commit, include this block in the plan:

    ## Deploy prerequisite

    - Configuration: <config name from ## Deploy configurations>
    - Entry: <entry name>
    - Commit: <full 40-character commit hash>

The configuration and entry must match `## Deploy configurations` exactly. A saved
prerequisite in the app wins over this block. A malformed block holds the todo so an incomplete
requirement cannot release implementation.

## Checkout writes

When an implementation step edits a file or runs a command in another mapped project's checkout,
declare each destination project in this block:

    ## Checkout writes

    - Project: #<project id>

Use one line per project. Include every other checkout the implementation will write, including
command output destinations. Do not list read-only `@project/<id>/` references. The todo's own
checkout is reserved automatically. Take project ids from `projectsList` and include this block
only when another checkout will be written.
