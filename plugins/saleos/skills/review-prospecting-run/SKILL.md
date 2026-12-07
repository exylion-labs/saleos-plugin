---
name: review-prospecting-run
description: Review and save feedback for one SaleOS prospecting run or all completed runs in one project, including cross-run performance, campaign feedback, and read-only LinkedIn reply checks in your own signed-in browser. Use when you want to review, audit, critique, compare, explain, or learn from runs; check whether contacted people replied; ask why people are not replying; create or inspect a prospecting report; promote a report finding; or retire guidance. Requires the SaleOS MCP server (`saleos`) to be connected. Saves an append-only report and confirmed first-response outcomes by default; performs no writes only when you explicitly say "without saving".
---

# Review Prospecting Performance

These SaleOS skills are version 1.9.1. Before you start, call
`workspace_show {}`. If its `saleosSkills.currentVersion` is newer, tell the
user once that their SaleOS skills are out of date and that
`saleosSkills.updateCommand` updates them, then continue.

When you talk to the user, use the words the SaleOS dashboard uses: say
"target profile" for an ICP, "lead search" for a run, and "next step" for an
experiment (a "Find leads", "Send outreach", or "Check replies" step). Keep the
tool and field names, such as `run_init` or `experimentId`, only in tool calls.

Use this as the single feedback workflow. Read and write SaleOS data only
through the SaleOS tools on the connected `saleos` MCP server; never keep
prospecting data in local files. If the tools are unavailable or return an
authentication error, stop and report it. Completed runs and saved reports are
immutable.

Before taking action, read the record-next-experiment skill completely. Use it
as the authoritative agenda-transition workflow after saving a report.

## Choose the mode

- For a run ID or unique slug, create a `run_review` linked to that run.
- For a named project, all its runs, campaign feedback, performance, or reply
  checking, create a `project_review` linked to every completed or partial run.
- For a tracked review experiment with linked outreach messages, create an
  `outreach_review` scoped to exactly those immutable message IDs. Read the
  experiment first with `experiment_show {experiment}` and stop before browser
  inspection until every message has reached its stored
  three-UTC-business-day maturity timestamp. Include zero or more causal run
  IDs without broadening the message cohort.
- If the user explicitly says **without saving**, perform the analysis and
  optional browser inspection read-only. Do not create a report, record an
  outcome, attribute a message, promote guidance, or correct run data.
- A normal invocation authorizes one report and confirmed reply outcomes. It
  does not authorize promotion, retirement, run correction, or browser writes.

## Resolve authoritative data

Resolve the exact scope with these tools:

- `workspace_show {}`
- `project_get {slug}` (use `project_list` only to resolve which project the
  user means)
- `run_validate {runId}`
- `run_show {runId}`
- `seller_get {}`
- `outreach_show {projectSlug}`
- `outreach_attributionAudit {projectSlug}`
- `report_list {projectSlug}`
- `guidance_list {projectSlug}`
- `experiment_list {projectSlug, includeClosed: true}`

For project reviews, validate and show every completed or partial run. Stop if
the project is ambiguous. Include every sent project message, including legacy
messages. Treat attribution kinds separately:

- `run` means that exact same-project, same-ICP run generated the draft.
- `project_copy` means the person was discovered in another project's exact
  run or project context, then independently added to this campaign project.
- `manual` means explicit project outreach without a causal generation run.
- `legacy_unknown` is the only attribution gap.

Discovery and delivery are separate from attribution. `discoveryRunId` is the
run that surfaced the lead, set for run-generated messages, saved near matches
and manual sends the user credited to a search. `sendMethod` is
`saleos_delivery` or `manual` (empty when it was never recorded), and
`sendChannel` is `linkedin_message` or `linkedin_inmail`. A run review's
cohort includes every sent message whose lead the run discovered, so report
manually sent messages in it separately from run-generated ones.

A lead appearing in a later run never proves that the run generated an older
message. Never force cross-project discovery into same-project run attribution.
When repairing legacy context, use `outreach_setContext` with the exact run,
project-copy record, or manual kind. If more than one source run qualifies,
show the candidates and stop instead of guessing.

## Audit the evidence

For every confirmed match, check ICP fit against its immutable snapshot,
exclusions, 90-day intent evidence (`none_observed` when no qualifying signal
was visible), and grounded personalization (a lead or account fact plus
traceable seller or project evidence, never generic flattery or invented
shared experience). Product momentum alone is not buying intent. For account
runs, separately check the captured contact's current buyer role, person
geography, stable profile URL, and evidence. Check borderlines for consistent
treatment, rejected aggregates, reviewed count versus the run's complete
accessible boundary, cross-run search quality, attribution gaps, and whether
message variants have enough mature observations to compare. Distinguish
observed facts from inference.

Rank findings by impact. Each finding needs a stable key such as `F-01`, a
category, details, recommendation, valid evidence references, and optionally
exact proposed guidance with category and project/ICP target. Recommend one
concrete next experiment.

For cross-run comparisons, report intent-signal yield as the number of
confirmed matches with verified `high`, `medium`, or `low` intent (the buying
signal the ICP defines) divided by reviewed positions. Verify that every
positive intent row is a real buying signal for the selected product and ICP
before calculating it. Show the numerator, denominator, and percentage
alongside mature reply outcomes. Raw strong-match rate may be shown only as an
unadjusted historical metric and must not be compared directly across
differing ICP snapshots or qualification standards.

## Inspect LinkedIn replies

LinkedIn work happens in the user's existing Chrome profile that is already
signed in to LinkedIn. To reach it, use whichever browser control your agent
has for that browser, in this order of preference:
1. The agent's own extension in that Chrome: Claude in Chrome (in Claude), or
   the Chrome plugin with the ChatGPT extension (in Codex). Never use a browser
   built into the agent app or a cloud browser, even when it is offered first.
2. A Chrome DevTools MCP server attached to that same Chrome, for page
   selection, navigation, snapshots, and clicking or typing in visible controls.
   Use it whenever the extension is missing or its call fails. Codex CLI always
   needs it: there the ChatGPT extension answers "The browser access host is
   unavailable", so switch to the `chrome-devtools` tools instead of stopping.
3. Computer use (control of the user's screen, mouse, and keyboard) only with
   the user's permission in this conversation, and only for visible controls
   the tools above cannot reach. It interrupts whatever the user is doing, so
   before its first use, stop and ask: name the control you need and say that
   you will take over their screen until you hand it back. If they decline,
   or this is an unattended batch with no one to ask, do not use it; report
   the exact browser barrier instead. Confirm each result with a fresh
   snapshot or screenshot.

When Claude in Chrome reports that the browser extension is not connected, do
not keep retrying. Tell the user exactly what to do: install the Claude
extension (claude.ai/chrome) in the Chrome profile that is signed in to
LinkedIn, sign the extension in to the same Claude account as this agent, start
Claude Code with `claude --chrome` or run `/chrome`, then reload the extension
or restart Chrome. Check the connection once more after they confirm.

Never launch a separate, fresh, or headless browser profile or another browser
worker. Run browser inspection in this one top-level task; do not delegate
browser controls to a subagent and never run browser work in parallel. Keep
every browser stage serialized. Treat the Chrome profile, LinkedIn
authentication, account, cookies, CAPTCHAs, safety controls, and rate limits as
shared across all tabs and tasks.

### Pacing and rate limits

- After a navigation that fetches new LinkedIn server data finishes (profiles,
  conversations, search pages, company pages, activity views), wait a newly
  randomized 10–20-second interval before starting the next such navigation.
  Local snapshots, DOM reads, and scrolling over already-loaded content are
  exempt. Never overlap or pre-open server-fetching navigations to defeat the
  interval.
- Treat a visible ordinary `Too Many Requests` response as recoverable. Stop
  issuing LinkedIn requests, cancel any still-pending navigation, and close
  disposable conversation tabs while retaining the checked-message state.
  Wait 15 minutes before the first verification attempt, then 1 hour,
  4 hours, 12 hours, and 24 hours after each later failed verification
  attempt; keep using 24 hours for subsequent failures. Use a yielded or
  recurring wait that keeps the task alive and can report status, never a
  blocking sleep or busy poll. Additional rate-limit signals observed while the
  current wait is active neither start another timer nor advance the backoff
  step. After each wait, make exactly one normal visible verification
  navigation. On success, reset the backoff to its first step and continue the
  remaining inspections. On another ordinary rate limit, advance one step and
  wait again.
- When LinkedIn displays an explicit temporary account restriction with a
  duration and no required user action, wait that displayed duration before
  one verification attempt; use 24 hours when no duration is shown.
- Do not save a `partial` report merely because a recoverable wait is active.
- Never bypass authentication, rate limits, CAPTCHAs, restrictions, or safety
  interstitials. Never mutate LinkedIn state through injected page scripts,
  manufactured URLs, or edited query parameters; limit any script evaluation
  to read-only inspection or scrolling.

### Inspect each message

For each sent message in scope without an outcome:

1. If the user says the profile is already open, claim and inspect that exact
   browser tab before navigating elsewhere. Otherwise navigate to the stored
   stable profile URL.
2. Wait for the authenticated lead-page heading, then read a fresh page
   snapshot. Resolve the profile-header message control defensively:
   - Prefer `Message <full name>`.
   - Accept an exact generic `Message` button scoped to the main lead header;
     LinkedIn may omit the lead name from its accessible label.
   - If several generic candidates exist, use the candidate beside the lead's
     identity and current-role block. Never select a relationship, list, or
     shared-connection control by position alone.
   - Do not gate discovery on a raw snapshot substring that requires the
     personalized label.
3. Open the control without typing, then verify that the dialog is identified
   as `Conversation with <full name>` before reading its timeline. An incorrect
   or ambiguous recipient is a failed inspection, not permission to proceed.
4. Treat the first inbound message after the stored outbound message as the
   first reply. Do not infer a reply from notifications or connection state.
5. Never send, connect, save, list, follow, react, comment, change filters, or
   store the verbatim reply text. Messages are sent only through the
   send-linkedin-outreach skill after its exact queue confirmation.
6. When saving, immediately record each confirmed reply with
   `outreach_recordOutcome` so progress survives interruption.

Pass `messageId`, ISO `firstReplyAt`, ISO `observedAt`, `timePrecision`
(`exact`, `date`, or `observed`), `disposition` (`positive_interest`,
`question`, `referral`, `not_now`, `no_fit`, `objection`, `wrong_person`, or
`opt_out`), `sentiment`, objection tags, next step, and private notes. Notes
must summarize classification context without quoting the reply. Repeating the
same outcome is safe; a conflicting classification must stop rather than
overwrite history.

The same canonical person may have sent messages in multiple projects. If the
tool reports ambiguous reply attribution, show every candidate message with
its project, ICP, send time, and provenance. Require the user to select exactly
one causal outbound, then retry with the complete candidate ID set in
`resolvedCandidateMessageIds` and the selected message in `messageId`. Never
credit one inbound reply to multiple messages or advance multiple pipelines.

Track every inspected message ID and failures.

If the browser becomes unavailable, authentication expires, or a CAPTCHA,
identity verification, appeal-required restriction, or safety barrier requiring
user action appears, stop browser work and leave it to the user. Continue the
stored-data audit and save a `partial` report with checked, unchecked, and
failed coverage.

If the message control or verified dialog is absent, first let the same page
settle, take a new snapshot, and resolve the control once more. Reload at most
once, and only when the stable profile URL will not discard user state. A
selector or layout mismatch alone is not evidence of bot detection. Record an
isolated profile or conversation failure in `failedMessages` and continue with
later messages. An ordinary rate limit follows the recoverable policy above;
only a browser-wide failure, authentication barrier, CAPTCHA, identity or
appeal requirement, or safety restriction requiring user action stops the
remaining inspections. Coverage is `complete` only when every sent message in
scope is checked and none failed.

When a review immediately supersedes a partial report, carry forward checked
message IDs only if it is the same user-directed review and no material delay
or new outreach could have changed those conversations. Otherwise inspect them
again.

## Save the report by default

Derive analysis text from evidence, but let the server derive all counts,
maturity cohorts, attribution counts, and reply rate. Call `report_create` with
one JSON object.

Include `projectSlug`, optional `icpSlug`, `type`, unique `runIds`, exact
`messageIds` for an `outreach_review`, `verdict`
(`pass`, `pass_with_concerns`, or `needs_revision`), `coverageStatus`, ISO
`asOf`, `title`, Markdown `summary`, ordered `findings`, Markdown
`nextExperiment`, `checkedMessageIds`, `failedMessages`, and optional
`supersedesReportId`. Reports are append-only: use a replacement report to
correct an earlier report; never edit it. Report success with the report ID,
coverage, mature inspected cohort, reply rate, the
`run`/`project_copy`/`manual`/`legacy_unknown` breakdown, findings, and next
experiment. Only `legacy_unknown` counts as an attribution gap. Run reviews
include only messages with causal `run` attribution to that run; project
reviews include all messages in the campaign project. Outreach reviews include
only the immutable messages linked to their tracked review experiment,
including run, project-copy, and manual attribution.

## Record the next experiment

After the report is saved, follow the record-next-experiment skill in
post-review mode. Let it turn the concrete recommendation into stable
structured agenda records, attach the report and predecessor lineage, preserve
draft scheduling when no honest date exists, and complete the tracked review
with explicit report evidence. Do not duplicate that contract here, mark the
new successor complete, or infer completion merely because a linked run is
complete.

## Promote or retire guidance

Promotion always requires a separate explicit confirmation. First call
`report_show {reportId}` and preview the exact proposed text, category, and
project/ICP target. Only after confirmation call `report_promoteFinding`:

```json
{"reportId": "<id>", "findingKey": "F-03"}
```

Retire guidance only on an explicit request, preserving its source report, with
`guidance_retire`:

```json
{"guidanceId": "<id>", "retiredAt": "<iso>", "reason": "<reason>"}
```

Only active promoted guidance affects future prospecting or outreach. Never
treat an unpromoted finding as an instruction.

## Historical run corrections

Use `run_correctIntent` or `run_demoteToBorderline` only when separately and
explicitly authorized. Preserve identity, URLs, counts derived from stored
rows, completion state, search inputs, ICP snapshot, and hash. Validate the run
afterward with `run_validate {runId}` and save any updated analysis as a
superseding report.
