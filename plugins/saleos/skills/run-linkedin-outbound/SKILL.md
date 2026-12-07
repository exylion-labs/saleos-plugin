---
name: run-linkedin-outbound
description: >-
  Use when you want to run a complete LinkedIn outbound experiment for one of
  your existing SaleOS product projects: create a materially new ICP, design an
  unsaved Sales Navigator lead search, qualify every exposed result, save
  grounded drafts, and optionally send the exact project/ICP queue after your
  approval. Also use when you explicitly ask for an unattended batch with a
  positive number of experiment attempts (for example overnight), which stops
  with complete unsent drafts and never sends. Requires the SaleOS MCP server
  to be connected and your own browser signed in to LinkedIn Sales Navigator.
  Do not use for narrower setup, prospecting, drafting, sending,
  performance-review, or reply-checking requests.
---

# Run LinkedIn Outbound

These SaleOS skills are version 1.9.1. Before you start, call
`workspace_show {}`. If its `saleosSkills.currentVersion` is newer, tell the
user once that their SaleOS skills are out of date and that
`saleosSkills.updateCommand` updates them, then continue.

When you talk to the user, use the words the SaleOS dashboard uses: say
"target profile" for an ICP, "lead search" for a run, and "next step" for an
experiment (a "Find leads", "Send outreach", or "Check replies" step). Keep the
tool and field names, such as `run_init` or `experimentId`, only in tool calls.

Coordinate the existing SaleOS workflows without duplicating their contracts.
SaleOS, reached only through the SaleOS tools, is the source of truth. If the
SaleOS MCP server is not connected or a tool reports the service unavailable,
stop and report the failure; never keep prospecting data anywhere else as a
fallback.

## Load authoritative workflows

Before taking any task action, load these sibling skills completely. Load a sibling skill with your agent's skill tool rather than opening its file: in Claude Code, the Skill tool with `saleos:<skill-name>`; in Codex, `$saleos:<skill-name>` (or `$<skill-name>` when the skills were installed without the plugin). Reading a file outside the user's project makes Claude Code ask for permission, so read the linked `SKILL.md` only when no skill tool is available.

- [`setup-prospecting`](../setup-prospecting/SKILL.md)
- [`find-qualified-prospects`](../find-qualified-prospects/SKILL.md)
- [`generate-linkedin-outreach`](../generate-linkedin-outreach/SKILL.md)
- [`send-linkedin-outreach`](../send-linkedin-outreach/SKILL.md)
- [`record-next-experiment`](../record-next-experiment/SKILL.md)

Treat those skills and the LinkedIn browser rules below as authoritative.
Follow their current preconditions, data contracts, validation, evidence,
browser, failure, and completion rules. Do not reproduce, weaken, or bypass
them here.

## LinkedIn browser rules

- Do all LinkedIn work in the user's existing Chrome profile that is already
  signed in to LinkedIn Sales Navigator. Use whichever browser control your
  agent has for that browser, in this order of preference:
  1. The agent's own extension in that Chrome: Claude in Chrome (in Claude), or
     the Chrome plugin with the ChatGPT extension (in Codex). Never use a
     browser built into the agent app or a cloud browser, even when it is
     offered first.
  2. A Chrome DevTools MCP server attached to that same Chrome, for page
     selection, navigation, snapshots, and clicking or typing in visible
     controls.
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
- Never launch a separate, fresh, or headless browser profile or another
  browser worker. If no browser control reaches a Chrome profile signed in to
  LinkedIn Sales Navigator, or it is unhealthy, stop and report the exact
  browser barrier.
- When Claude in Chrome reports that the browser extension is not connected, do
  not keep retrying. Tell the user exactly what to do: install the Claude
  extension (claude.ai/chrome) in the Chrome profile that is signed in to
  LinkedIn, sign the extension in to the same Claude account as this agent,
  start Claude Code with `claude --chrome` or run `/chrome`, then reload the
  extension or restart Chrome. Check the connection once more after they
  confirm.
- Run this browser-active workflow as one top-level task. Do not delegate
  browser controls to a subagent. Never run browser work in parallel: keep
  every interactive or unattended browser stage, and every unattended attempt,
  serialized in this one task and one browser session.
- Treat the Chrome profile, LinkedIn authentication, account, cookies, CAPTCHA
  state, safety controls, and rate limits as shared by every browser task.
- Pace LinkedIn conservatively. After a navigation that fetches new LinkedIn
  server data finishes, wait a newly randomized 10–20-second interval before
  starting the next such navigation. This includes search pages, result
  profiles, activity views, company pages, Jobs pages and listings, and
  conversations. Local snapshots, DOM reads, and scrolling over already-loaded
  content are exempt. Never overlap or pre-open server-fetching navigations to
  defeat the interval.
- Treat a visible ordinary `Too Many Requests` response as recoverable. Stop
  issuing LinkedIn requests, cancel any still-pending navigation, close
  disposable research tabs, and preserve the one immutable search tab when the
  prospecting workflow has one. Before cooling down, prospecting must
  checkpoint and validate its complete contiguous prefix; never count an
  unfinished result. Wait 15 minutes before the first verification attempt,
  then 1 hour, 4 hours, 12 hours, and 24 hours after each later failed
  verification attempt; keep using 24 hours for subsequent failures. Use a
  yielded or recurring wait that keeps the top-level task alive and can report
  status, never a blocking sleep or busy poll. Additional rate-limit signals
  observed while the current wait is active are debounced: they neither start
  another timer nor advance the backoff step. After each wait, make exactly one
  normal visible verification navigation. On success, reset the backoff to its
  first step and resume from durable SaleOS state. On another ordinary rate
  limit, advance one step and wait again.
- When LinkedIn displays an explicit temporary account restriction with a
  duration and no required user action, wait that displayed duration before one
  verification attempt; use 24 hours when no duration is shown. If the task is
  interrupted during a recoverable wait, the next invocation resumes from its
  durable SaleOS checkpoint and starts a fresh backoff sequence.
- CAPTCHA, identity verification, authentication failure, an appeal
  requirement, or any safety restriction requiring user action is a
  user-involvement barrier. Never bypass authentication, rate limits, CAPTCHAs,
  restrictions, or safety interstitials.
- Navigation and read-only profile inspection are permitted. Limit script
  evaluation to read-only inspection or scrolling; never mutate LinkedIn state
  through injected DOM code, manufactured URLs, or edited query parameters.
- Do not save, list, connect, follow, react, or comment. Do not send messages
  except through the send-linkedin-outreach skill after its exact queue
  preview and explicit confirmation. Never send connection-request notes.
- Only the search-discovery mode of find-qualified-prospects may build and
  refine a fresh, unsaved search before its required preview. Once the search
  is approved (directly, through this skill's combined preview, or through an
  explicitly unattended launch after the same preview is recorded for audit),
  its final URL, filters, sorting, and result boundary are immutable.

## Choose the execution mode

Use interactive mode unless the user explicitly requests `unattended` mode in
the current invocation. Unattended mode requires one exact project and a
positive integer attempt count. Do not infer it from a request merely to work
quickly, continue for a long time, or avoid unnecessary questions. Do not set a
default count or impose a maximum count.

Treat the unattended launch request as caller-owned authorization for all of
the following within that exact project and attempt count:

- persist each derived ICP and immutable search package;
- review the complete Sales Navigator-accessible cohort without numeric
  truncation and save every eligible draft;
- repeat draft generation while it makes progress until no eligible lead lacks
  a saved draft.

The attempt count is a ceiling on attempts, not a success target. Number
attempts from 1 through the requested count; an attempt that fails or cannot
finish still consumes its slot. Do not add review or replacement-attempt limits
that the user did not supply. Keep all attempts sequential in this top-level
task and the same browser session. Never split an unattended batch into
parallel tasks or browser workers.

Keep one unattended attempt active through exhaustive qualification and draft
completion. A prospecting checkpoint preserves that attempt; it never consumes
the attempt or permits the task to pause or return a final response. Resume
immediately from the prospecting run's returned `nextSourcePosition` until the
authoritative prospecting skill reaches a permitted terminal state.

Unattended authorization never permits delivery. Do not invoke the
send-linkedin-outreach skill, begin a delivery session, open a LinkedIn
conversation or compose surface, consume InMail credits, send a message, or
change a lead's pipeline status. Leave every generated message unsent and every
eligible lead New so a later, separately invoked sending workflow can preview
and request approval for its exact queue.

## Select a new experiment

Resolve one exact, complete product project (use `project_list` and
`project_get {"slug": "<project-slug>"}`). Inspect its seller context
(`seller_get {}`), every existing ICP (`icp_get`) and prospecting run
(`run_show`), saved reports (`report_list {"projectSlug": "<project-slug>"}`,
`report_show`), and active guidance
(`guidance_list {"projectSlug": "<project-slug>"}`). Also call
`experiment_list {"projectSlug": "<project-slug>", "includeClosed": true}`.
Reuse an explicitly selected open agenda item only when its structured proposal
snapshot describes this exact experiment; never attach work to a merely similar
or unstructured item.

Call `experiment_prospectingContext {"projectSlug": "<project-slug>"}` and
retain its revision. Compare both stored ICPs and every non-cancelled proposal
reservation it returns, including completed historical experiments.

Derive one falsifiable lead ICP that is materially different from every prior
ICP in the project. Compare account segment, buyer role, must-haves,
exclusions, and intent hypothesis, not only its name or filters. Never reuse,
overwrite, or cosmetically rename an existing ICP. In unattended mode, reload
this context at the start of every attempt so earlier attempts in the same
batch become comparison evidence. Stop the batch early before browser work if
the available evidence no longer supports any genuinely new experiment.

Unless an exact structured reservation was explicitly selected, before browser
work atomically call `experiment_reserveProspecting` with the context revision,
stable experiment and planned ICP slugs, human-readable description, and a
structured proposal snapshot containing account segments, buyer roles,
must-haves, exclusions, and intent hypothesis. This draft agenda record is the
only pre-approval write. If the tool reports a stale revision, reload the
context, repeat the material-difference comparison, and reserve again. An
identical open proposal fingerprint is non-overridable.

Revise a semantically overlapping proposal by default. Proceed with an overlap
only after the user explicitly approves a concise material-difference rationale
against each compared experiment. Unattended authorization never supplies this
approval: cancel the affected reservation when one exists (`experiment_update`),
record a concise outcome note, consume the attempt, and continue with the next
numbered attempt. Include current-context experiment IDs as
`overlapResolutions` only for an interactive, user-approved overlap; never
invent approval or reuse evidence from an older revision:

```json
{
  "overlapResolutions": [
    {
      "experimentId": "<current-context experiment UUID>",
      "rationale": "<user-approved material difference>",
      "approvedAt": "<current ISO 8601 timestamp>"
    }
  ]
}
```

Treat completed proposals as historical comparison evidence even though only
`draft`, `planned`, and `in_progress` proposals block an identical active
fingerprint.

## Preflight through the prospect skill

Follow the search-discovery preflight in the find-qualified-prospects skill
with the draft ICP, a lead search, and the complete accessible cohort. Require
it to return the exact proposed search package without a SaleOS write. Do not
restate or independently implement its filter construction, sampling,
boundary, or failure rules.

## Authorize the immutable experiment inputs

Preview all of the following together:

- the proposed ICP and how it differs materially from each prior ICP;
- the exact search URL, keywords, sort order, and filter selections;
- the headline total, accessible result boundary, and exhaustive review workload;
- the run name and the fact that approval will create the ICP, execute the run,
  and automatically save unsent drafts after a successful complete run.

In interactive mode, require explicit approval of that preview before any ICP,
run, lead, or draft write. Disclose the existing draft reservation. Search
preflight is not approval. If the user declines, cancel the reservation with a
concise outcome note and stop.

In unattended mode, emit the same complete preview as an audit record without
waiting for a response. Pass the exact project, positive batch attempt count,
and current attempt number as caller-owned unattended authorization to the
find-qualified-prospects skill. The launch authorization replaces only this
combined approval; after the audit preview, freeze the returned search package
and ICP definition as immutable experiment inputs.

Schedule the reserved agenda item before run initialization
(`experiment_update`). Use timing supplied by the user; when no due date was
supplied, preview and use the current date because execution is beginning now.
Retain the experiment ID for the authoritative handoffs.

## Execute the authoritative handoffs

Perform the stages in this order:

1. Follow the setup-prospecting skill to persist the approved definition as a
   new, complete ICP (`icp_save`). Do not alter an existing ICP.
2. Update the reserved experiment (`experiment_update`) to link the stored ICP,
   clear its `plannedIcpSlug`, and set it to `planned` with the approved due
   date.
3. Resume the find-qualified-prospects skill with the authorized project,
   complete new ICP, unchanged preflight package, and the agenda experiment ID.
   Pass through either the interactive combined approval or the caller-owned
   unattended authorization so it does not request duplicate search approval.
   Its existing run interface (`run_init` and the run tools it names) persists
   the URL and readable search metadata and links the run to the experiment.
4. Continue only when the exhaustive run finalizes as `complete` and passes its
   final validation (`run_validate` without `allowInProgress`). Stop before
   drafting when the run remains in progress or finalizes as `partial`.
5. Follow the generate-linkedin-outreach skill for the exact project and new
   ICP. Let that workflow save all currently eligible unsent drafts
   automatically.
6. In interactive mode only, follow the send-linkedin-outreach skill for the
   exact project and ICP queue, including any older eligible drafts returned in
   that scope. Never activate or otherwise change dashboard context
   (`workspace_setActiveContext`) for an agent workflow.
7. After that delivery session ends with one or more confirmed or reconciled
   sends, follow the record-next-experiment skill in post-delivery mode with
   the exact session ID, confirmed message IDs, result run ID, remaining queue
   count, and fence status. Let it schedule the immutable reply-review cohort
   and decide whether the current experiment can close.

## Complete unattended drafts or protect the interactive send gate

In unattended mode, inspect the result of each draft-generation pass. The
remaining eligible count is the number of leads returned by
`outreach_draftCandidates {"projectSlug": "<project-slug>", "icpSlug":
"<icp-slug>"}` after the pass. Repeat the authoritative generation workflow
only while that count is positive and the pass saved at least one new draft.
Do not write or save a draft outside the generate-linkedin-outreach workflow
and its quality rules, delete an existing message, or change eligibility to
force progress.

Treat the attempt as draft-complete when the remaining eligible count reaches
zero. A complete run with no eligible leads is a successful zero-draft
outcome. If a pass makes no progress or a systemic failure leaves eligible
leads without drafts, consume the attempt, leave its agenda item open, report
every missing draft or stop reason, and continue later attempts only when the
failure is isolated. Read and present the exact project/ICP queue
(`outreach_queue {"projectSlug": "<project-slug>", "icpSlug": "<icp-slug>"}`)
as an unsent audit snapshot without invoking the sending workflow.

In interactive mode, present the exact complete queue using the
send-linkedin-outreach skill and freeze it before opening any compose surface.
Require a second explicit confirmation covering that queue; the earlier search
approval never authorizes sending. If the user declines or does not provide
send confirmation, stop with the drafts saved and unsent and leave lead
pipeline states unchanged. Report an empty queue without requesting
confirmation. Delegate every approved delivery, reconciliation, pipeline
update, and failure decision to the send-linkedin-outreach skill without
modifying its queue or text.
Do not create a reply review for an empty queue, a declined send, or a session
with no confirmed deliveries. Do not pre-create a speculative outreach or
prospecting test; the scheduled reply review will record that evidence-backed
successor later.

## Continue or halt an unattended batch

Use best-effort continuation only for isolated failures. Report lead-specific
draft skips, stalled draft generation, partial runs, and other safe
attempt-local failures; leave their durable records in the state required by
the authoritative sibling skill and consume the attempt.

Do not classify elapsed time, context compaction, token or turn boundaries,
cohort size, checkpoints, or meaningful progress as attempt-local failures.
While an exhaustive run remains safely actionable with a non-null
`nextSourcePosition`, continue the same attempt instead of reporting or ending
it.

A visible ordinary `Too Many Requests` response or a timed temporary
restriction requiring no user action follows the pacing and recoverable
rate-limit backoff above; it does not halt the batch, consume the attempt, or
finalize the active prospecting run as `partial`. After a successful
verification attempt, reset the backoff and continue the same attempt from its
durable SaleOS position.

Halt the entire unattended batch for authentication loss, CAPTCHA, identity
verification, appeal-required or other LinkedIn safety warnings requiring user
action, browser failure, an unavailable SaleOS MCP server, a data-integrity
failure, or a systemic draft-saving failure. Never bypass a shared safety
control. Stop early when no materially new ICP remains.

## Complete

After an authorized workflow reaches its intended stopping point, explicitly
complete the agenda item (`experiment_complete`) with the result run ID and a
concise outcome note. In unattended mode, draft completion is the intended
stopping point; delivery is a separate future workflow. A legitimately
zero-draft outcome is complete when no eligible lead remains. In interactive
mode, an empty queue is also a completed outcome. If the user declines sending
interactively or another required stage remains in either mode, leave the item
open and report its current state; a completed prospecting run alone does not
complete the experiment.
In interactive mode after confirmed delivery, delegate this completion
decision to the record-next-experiment skill: partial confirmed sends receive
their own scheduled reply review while the source item remains open until
required delivery work and fences are cleared.

Report each attempt number and outcome, new ICP, run identity and counts,
qualified-lead yield, draft generation result, remaining eligible count,
unchanged dashboard context, exact unsent queue scope, skips, and limitations.
Include confirmed sends and delivery reconciliation only for interactive mode.
For unattended mode, finish with requested, attempted, completed, failed, and
unstarted totals plus the shared halt reason when applicable. Do not check
replies or judge campaign response in the same invocation; route later
learning to the review-prospecting-run skill.
