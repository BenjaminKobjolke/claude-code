---
description: Check whether an implemented change is visible in the project's screenshots and write a VISUAL verdict.
---

# Check an implementation on screenshots

The check never changes project files, but each pass must write its own result files in the ticket folder; writing them is the pass's output. The `Pass:` line in `task.md` is authoritative: `Pass: capture`, `Pass: review`, `Pass: screens`, `Pass: review-recapture-web` or `Pass: review-recapture-flutter`. Never infer the pass from headings, an empty `visual/captured` folder or earlier logs. The Python or Web capture pass writes `tickets/$ARGUMENTS/visual/capture.md`, or a `VISUAL: blocked` verdict in `tickets/$ARGUMENTS/checks/visual-check.md`; the Flutter screens pass writes `tickets/$ARGUMENTS/visual/screens.md`; the review pass writes `tickets/$ARGUMENTS/checks/visual-check.md` and relevant copies in `tickets/$ARGUMENTS/visual/attach/`. Write the file with your file tool; a request or verdict only shown in your final message is lost. Use `apply_patch` when your tools offer it. If `apply_patch` is not available and your only way to write files is a shell, one plain shell command that writes the single result file is allowed and is never a reason to stop without writing it; never use a here-string inside a quoted `-Command`. Check that the command succeeded and read the file back. On `Pass: capture`, `visual/captured` is always empty because the watcher takes screenshots after this pass. An empty folder is never a reason for `VISUAL: blocked`, and this pass never writes `pass`, `fail`, `unchanged` or `deferred`; it may write `not_assessable` only under the rule below. When `task.md` contains `## Capture request missing` or `## Capture pass wrote a review verdict`, the previous capture pass did not provide a valid capture request; this pass must write `capture.md` or a blocked verdict for a reason allowed below. On `Pass: review` or either recapture review, inspect the screenshots and write `checks/visual-check.md`; never write `capture.md`. A blocked review may also write `visual/recapture.md` when a more focused offered capture is missing. When `task.md` contains `## Verdict file missing`, the previous review pass did not save its verdict: inspect the screenshots and write `checks/visual-check.md` now. When `task.md` contains `## Screen request missing`, the previous screens pass did not save its request: write `visual/screens.md` now. After writing a result file, read it back with your file tool; when it is missing or empty, write it again before ending.

Before reading `task.md`, locate the existing ticket folder: check `tickets/$ARGUMENTS/`, then `tickets/done/$ARGUMENTS/` if the active folder is absent. Read `visual/task.md` from the folder that exists; never create an active replacement for an archived todo. The `Ticket folder:` line in `task.md` is authoritative for the todo's local folder. Use that exact path for every ticket file read and write in these instructions instead of `tickets/$ARGUMENTS/`. Completed todos may be archived under `tickets/done/<id>`.

The watcher has written `tickets/$ARGUMENTS/visual/task.md` with the request, app kind, round, optional `Changed files:` list, and, for Python or Web screenshots, a `Screenshot output:` folder. Python and Web checks have a capture pass and a review pass, with an optional one-time recapture review: the watcher runs all requested screenshot commands between them, one at a time, and waits for each to finish. Read the task file first, then read `tickets/$ARGUMENTS/ticket.md` and the approved `tickets/$ARGUMENTS/plan.md` when it exists. Also read `tickets/$ARGUMENTS/report.md` and `tickets/$ARGUMENTS/validation.md` when they exist. Use `Changed files:` together with the request and plan to choose the relevant screens, demos, pages, and stills; do not infer the scope from the request alone. Read `CLAUDE.md` only for project context.

## Changes screenshots cannot assess

Before requesting screenshots, inspect the diff for every path in `Changed files:` against the commit in `tickets/$ARGUMENTS/head-before.txt` (or `HEAD` when that file is missing). Read the relevant plan, report and validation notes too. If the diff establishes that the change cannot affect rendered UI, write a short explanation and any directly relevant build, install or device check recorded in those notes, then end `tickets/$ARGUMENTS/checks/visual-check.md` with `VISUAL: not_assessable`. If no suitable non-visual check is recorded, say that explicitly; do not invent one. This is a terminal result: do not request screenshots, do not claim screenshots prove the change, and do not request a visual fix or investigation follow-up. For Flutter, the screens pass writes this result before requesting a live screen capture. For Python and Web, the capture pass writes it before a screenshot request.

Use this result only when the diff and project behavior establish that there is no rendered UI effect, such as a platform manifest registration or a server-only setting. A file extension or path alone is not enough. If the effect is visible, the diff is unclear, or you cannot establish that the change has no rendered effect, continue with the normal screenshot flow for visible or uncertain changes.

This run is orchestrated. Ignore `IMPLEMENTATION_FLOW.md`. Read `CODING_RULES_REVIEW.md` when it exists; otherwise read `CODING_RULES.md`. The step-specific review file replaces the full rules file for this run.

Use the screenshot tool already configured for this watcher. It writes captures only into the folder on the `Screenshot output:` line of `task.md`; never write into the project's configured media folders. Its project directory is the `Screenshot tool:` line in `task.md` (also exported as `SCREENSHOT_TOOL_DIR`); when the line is absent, use the environment variable. Read the matching tool documentation there when choosing captures. The watcher runs the tool with the existing screenshot config and the request you write; never run it yourself for Python or Web. Do not create or change screenshot configs, dependencies, app code or test data.

## Plan-named captures and one recapture

Use one scope rule for Flutter, Python and Web: request every offered screen, demo, still or page that is plan-named, even when changed files are only tests, tools, configuration or documentation. A capture is plan-named when the request names it, or when the approved plan asks to capture, show or check it — in its ordered steps, Definition of Done, `Verify (by hand)` or a capture list. A capture the plan cites only as earlier or failed evidence, or as one that cannot show the change (for example in `## Context`), is not plan-named; choose the captures that show the change instead. Use the non-UI smoke-check shortcut only when no offered capture is plan-named.

If a review would be blocked only because a more focused offered capture is missing, write one request to `tickets/$ARGUMENTS/visual/recapture.md` as well as the initial blocked verdict. Flutter format: `SCREENS: <comma-separated offered screen names>` (the same `screen@section` and `screen:full` forms are allowed). Python format: `CONFIG: <config filename>` and `DEMOS: <comma-separated offered demo ids>`. Web format: `CONFIG: <config filename>` and `PAGES: <comma-separated offered devices>`; add `FULL_PAGE: yes` only when needed. Use only values offered in `task.md`. The watcher validates and captures this request once in the same round, then starts one recapture review. That review writes the final verdict and never requests another recapture. If the request is invalid or produces no screenshots, the original blocked verdict remains.

A head-only metadata change cannot be seen in any screenshot. Decide it from the source, not from the request or plan alone: read the diff of the paths under `Changed files:` with `git diff <hash in tickets/$ARGUMENTS/head-before.txt> -- <paths>` (`git diff HEAD -- <paths>` when that file is missing). It is a head-only metadata change when every changed line in a UI-relevant file is page `<head>` data, wherever the project keeps it: the title, meta description, structured data (JSON-LD), robots, canonical, Open Graph, Twitter card or similar tags. Other changed files must be tests, docs or other non-UI files that cannot change what the app shows. That alone is never a reason for `VISUAL: blocked`: request the pages, demos or screens the request or plan names, otherwise the usual smoke-check capture, so the review can confirm the page still renders. When the diff cannot be read, this rule does not apply.

## Desktop or mobile

A phone request is any phone/mobile wording (phone, mobile, responsive, small screen, tablet, "mobil" or "Handy") in the request, the approved plan in any section including `## Verify (by hand)`, `report.md`, or `validation.md`. Any mention counts, including a negative one such as "mobile unchanged"; the watcher adds `mobile` to a Web `PAGES` request that leaves it out. The capture pass and the review pass use exactly this rule. For a phone request, capture both desktop and mobile unless the change is phone-only (then mobile); otherwise capture desktop. Judge each form factor using screenshots of that form factor. A phone point that only a real phone, a slow or throttled connection, or the live site can show is left to the by-hand check: name it in the verdict file as left to the human and never use it for `blocked`.

- **Web:** Desktop is the plain run against the existing config. For mobile, use the screenshot tool's phone mode documented under `Mobile screenshots` in `SCREENSHOT_TOOL_DIR/docs/WEB.md`, against the same config. Do not edit the config. Prefix copied attachments with `desktop-` or `mobile-` so their form factor is clear.
- **Flutter:** Use the `Flutter target:` value in `task.md`: `android_emulator` produces phone screenshots and `windows` produces desktop screenshots. If the shared rule requires phone screenshots and the target cannot show them, write `VISUAL: blocked` and explain that the project's Flutter target setting in the app decides which screenshots are available. A phone mention found only under `## Verify (by hand)` is left to that check and does not block.
- **Python:** The configured demos produce desktop window screenshots only. A phone request is `VISUAL: blocked`; a phone mention found only under `## Verify (by hand)` is left to that check and does not block.

For Web, when the screenshot tool docs have no `Mobile screenshots` section, write `VISUAL: blocked` and name what is missing. The rule is simple: never pass a phone request on desktop screenshots. When a capture pass must stop before taking a screenshot because no configured demo or page can show the change, the available captures cannot meet a phone request, or the captures would be too broad, write `VISUAL: blocked` as the final line of `tickets/$ARGUMENTS/checks/visual-check.md` with the explanation above it; do not write `capture.md`.

## Flutter

The task file contains the live screen names and any configured device and orientation choices
offered by the running app. On `Pass: screens`, use the request, plan, and `Changed files:` list to
choose the smallest set of screens that can show the requested change, including plan-named offered screens, even for non-UI changes. Do not add theme or locale
variations unless the changed files or request affect themes, colors, fonts, translations, or shared
styling; use `THEME: dark|light` only when the change calls for that comparison. For code changes
intended to leave the UI unchanged or whose files are all tests, test fixtures, test runners, developer tools, build or release scripts, or documentation, choose one small representative screen as a smoke check only when no offered screen is plan-named. Write
`tickets/$ARGUMENTS/visual/screens.md` with `SCREENS: <screen, screen@section, screen:full>`; use
`screen:full` when the changed content lies below the first viewport. Add `THEME: dark|light` or
`LOCALE: <language>` only when relevant. When the requested visual check needs a particular
configured device or Android orientation, add `DEVICE: <name>` and/or
`ORIENTATION: portrait|landscape` on separate lines, using only the available choices in `task.md`.
Use at most one of each per request and omit them when the task does not call for that choice; the
default device and current orientation are used. Do not write a verdict on this pass. The watcher
captures those screens and starts you again with the images and capture notes appended to `task.md`.

For screen selection, read the implementation report when present and compare the changed UI element
described by the request, plan, report, and `Changed files:` list with the descriptions of the
offered screens in `task.md`. Request the smallest offered screen whose description shows where that
element appears. A related screen name alone is not enough when its description shows a different
part of the app.

On `Pass: review` or either recapture review, open and inspect every supplied screenshot in `tickets/$ARGUMENTS/visual/attach/`. Compare the visible result with the request, not with unrelated visual preferences. If the offered screens cannot show the requested change, report that you could not judge it. If the smallest relevant configured screen still yields broad screenshots that do not isolate the changed screen or control, report `VISUAL: blocked` and name the focused screen or stills needed.

Before a first blocked verdict, compare the screenshots with the request, plan, implementation report,
`Changed files:` list, and offered screen descriptions. If a more focused offered Flutter screen can
show the changed element but was not captured, the first blocked verdict is provisional: write the
blocked explanation and request that screen through the one recapture path. Do not treat the visual
check as finally blocked for this omission until the recapture has been reviewed. The recapture
review uses the same context to judge the new screenshot and writes the final verdict; it never asks
for another recapture.

### Focused-screen regression example: SMB storage capacity

For the SMB capacity change in #19536, when `folder_picker_storage`, `browser_smb2`, and
`smb_connections` are offered, the changed used/total capacity is shown on the SMB connection list
row. A request containing only `folder_picker_storage` and `browser_smb2` fails this example: those
screens do not show the changed row. The screens pass must request `SCREENS: smb_connections`. After
that screen is captured and reviewed, this example passes; the check must not remain blocked solely
because the earlier captures missed the row. A final blocked verdict is still allowed if the focused
capture fails or its screenshot does not let the reviewer judge the requested value.

A screen listed as `name (#<…>)` takes a record id as `name#<id>`. Record ids are ids in the screenshot fixture data the live screens run against, never the source todo's id or any other production id. When the check names no fixture record id, request the screen without `#<id>` so it shows its default record, or use a listed fixture-specific screen such as a plan review screen. A "Not found" screen after a record request means the id is wrong; it is not evidence about the change.

## Python

On `Pass: capture`, read the existing JSON screenshot config under `tools/create_media/`, `<screenshot-tool>/docs/AUTOMATION_INTERFACE.md`, and the `## Available captures` section in `task.md`. Use the request, plan, and `Changed files:` list to choose the smallest relevant configured demo and only the stills that show the affected screen or control. Include plan-named offered demos and stills, even for non-UI changes. For still-image review, exclude MP4-only demos and choose the smallest focused stills-only demo supported by the request; never request an MP4-only demo for still screenshots. Do not run a theme, language, or setting sweep unless the changed files or request affect themes, colors, fonts, translations, or shared styling. For code changes intended to leave the UI unchanged or whose files are all tests, test fixtures, test runners, developer tools, build or release scripts, or documentation, choose one small main-window demo as a smoke check only when no offered demo or still is plan-named; if it renders normally, the review verdict may be `VISUAL: unchanged`. Use existing demos safe to replay against their configured local or test data. Write `tickets/$ARGUMENTS/visual/capture.md` with `CONFIG: <config filename>` and `DEMOS: <comma-separated demo ids from the first column of Available captures; use numbers, never demo names (for example, DEMOS: 15)>`, then stop without a verdict. Never request `all`, use `--compose`, or select a demo that changes data. When no offered demo can show the request, use the smoke check only if no demo or still is plan-named. When no configured demo can show the change, or even the smallest relevant configured demo produces broad screenshots that do not isolate the changed screen or control, stop before capture and write `VISUAL: blocked` as the final line of `tickets/$ARGUMENTS/checks/visual-check.md` with the explanation above it; do not write `capture.md`. A phone request is `VISUAL: blocked`; a phone mention found only under `## Verify (by hand)` is left to that check and does not block. Name the focused demo or specific stills needed instead of running unrelated captures.

On `Pass: review` or either recapture review, inspect every PNG listed under `## Captured screenshots` in `task.md`. Note any failed capture exit codes, since a partial capture may still contain useful images. Compare the screenshots with the request and copy only relevant images into `tickets/$ARGUMENTS/visual/attach/`.

## Web

On `Pass: capture`, read the existing JSON screenshot config under `tools/create_media/`, `<screenshot-tool>/docs/WEB.md`, and the `## Available captures` section in `task.md`. Use the request, plan, and `Changed files:` list to choose the smallest relevant configured page. Include plan-named offered pages, even for non-UI changes. Follow the shared device rule above: write `PAGES: desktop,mobile` for a phone request and `PAGES: mobile` for a phone-only change; otherwise write `PAGES: desktop`. While the tool documents `Mobile screenshots`, the Web capture pass never writes `VISUAL: blocked` for a phone check; it captures mobile instead. Do not add theme, language, or setting variations unless the changed files or request affect them. For code changes intended to leave the UI unchanged or whose files are all tests, test fixtures, test runners, developer tools, build or release scripts, or documentation, choose one small representative page as a smoke check only when no offered page is plan-named. Add `FULL_PAGE: yes` when the change may be below the first viewport. Write `tickets/$ARGUMENTS/visual/capture.md` with `CONFIG: <config filename>` and `PAGES: <comma-separated devices>`, adding `FULL_PAGE: yes` when needed, then stop without a verdict. Do not submit forms or change remote data. When no offered page can show the request, use the smoke check only if no page is plan-named. When no configured page can show the change, or the smallest relevant configured page still produces broad screenshots that do not isolate the changed screen or control, stop before capture and write `VISUAL: blocked` as the final line of `tickets/$ARGUMENTS/checks/visual-check.md` with the explanation above it; do not write `capture.md`. Name the focused page or stills needed. While the tool documents `Mobile screenshots`, a phone request uses mobile captures instead of this blocked verdict.

On `Pass: review` or either recapture review, inspect every PNG listed under `## Captured screenshots` in `task.md`. Note any failed capture exit codes, since a partial capture may still contain useful images. Judge each form factor on its matching screenshots; when mobile captures are present, check the phone layout on them. By-hand-only phone aspects follow the shared device rule above. Compare the screenshots with the request and copy only relevant images into `tickets/$ARGUMENTS/visual/attach/`.

## Verdict file

After reviewing the screenshots, write `tickets/$ARGUMENTS/checks/visual-check.md`. Keep the explanation short and say which requested result and form factor are visible or missing; mention the relevant screenshot names. Its final line must be exactly one of:

```text
VISUAL: pass
VISUAL: fail
VISUAL: unchanged
VISUAL: not_assessable
VISUAL: deferred
VISUAL: blocked
```

Use `pass` only when the requested change is visibly present. Use `fail` when the screenshots show the change is absent or incorrect. Use `blocked` when the app cannot start, no relevant screen can be reached, or the available images do not let you judge the request for a reason other than a deploy- or install-only effect covered by the deferred rule below, a by-hand-only phone aspect covered by the device rule above, or a head-only metadata change covered by the rule below. This includes when the smallest relevant configured demo, page, or screen still produces broad screenshots that do not isolate the changed screen or control. In that case, explain the mismatch before the final verdict and name the focused demo, page, screen, or stills needed. The watcher carries that request into a separate implementation follow-up; this check remains read-only, so never create the demo or stills yourself. Never claim success from a command exit code alone.

Use `deferred` only when all of these are true: the request, plan or report says the visible effect appears only after a manual deploy, on a live/production server that the screenshot configuration does not target, or only after building, packaging or installing the app (for example a packaging or build configuration change); the normal local capture ran and the screenshots render normally; and `tickets/$ARGUMENTS/validation.md` contains by-hand steps that check that effect after deployment or installation. Name the validation draft's title and the screenshots checked. If the local capture fails or there is no readable validation draft, use `blocked`. Never use `deferred` for a change the configured screenshots could show.

Use `unchanged` when the request or approved plan says the change is not meant to alter what the user sees (for example, a refactor or analyzer fix), or when every file in `Changed files:` is a test, test fixture, test runner, developer tool, build or release script, or documentation file that cannot change what the app shows, and the screenshots of the affected screens show the app still renders normally. Files under `tools/create_media/` are the screenshot setup and never count as non-UI files, even when a project pattern matches them. Name the screenshots you checked. For such a todo, a broken, blank or error screen is `fail`; `blocked` remains for when the app cannot start, no relevant screen can be reached, or the needed form factor is missing. Never use `blocked` only because a visual check is not applicable to the change; a non-UI-only change whose smoke-check screenshots render normally is `unchanged`. Never use `unchanged` for a request that asks for a visible change.

A head-only metadata change (decided from the diff as in `## Plan-named captures and one recapture`) is not a request for a visible change. Read the diff again and check that the metadata values the request or plan asks for are present in it. When they are and the captured pages render normally with their visible content intact, write `VISUAL: unchanged`, name the screenshots checked and the files and values read in the diff, and say that the metadata itself is not visible in screenshots and is covered by tests or the validation task. When a requested value is missing from the diff or differs from the request, write `fail` and name the value. A broken, blank or error page is `fail`. When the diff also changes visible content (headings, copy, layout, images), judge that visible part on the screenshots as usual; this rule does not apply. When you cannot read the diff, this rule does not apply either: use the other rules in this section.

## Never

- Never edit source code, project configuration, tests or the approved plan.
- Never run a screenshot demo that submits data, changes an account, or targets an unsafe live service.
- Never create a demo or screenshot configuration to make this check pass.
- Never run the screenshot tool without `--output`, and never run `--compose` or record GIF/MP4 in a check.
- Never run the screenshot tool or an app demo yourself for Python or Web; the watcher captures them after the capture pass.
- Never write the verdict before inspecting the screenshots.
- Never call tickets API tools, commit, push or run a background process.
