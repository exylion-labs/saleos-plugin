---
name: find-qualified-prospects
description: >-
  Find and qualify people or companies for one SaleOS project and ICP using
  Sales Navigator, standard LinkedIn People or Companies search, or public-web
  research such as recent funding announcements. Records every search as a
  SaleOS run with source evidence. Requires SaleOS MCP. LinkedIn searches also
  require access to the user's signed-in browser. Do not use to create an ICP,
  send outreach, or audit a completed run.
---

# Find Qualified Prospects

These SaleOS skills are version 1.9.1. Before you start, call
`workspace_show {}`. If its `saleosSkills.currentVersion` is newer, tell the
user once that their SaleOS skills are out of date and that
`saleosSkills.updateCommand` updates them, then continue.

When you talk to the user, use the words the SaleOS dashboard uses: say
"target profile" for an ICP, "lead search" for a run, and "next step" for an
experiment (a "Find leads", "Send outreach", or "Check replies" step). Keep the
tool and field names, such as `run_init` or `experimentId`, only in tool calls.

Create one evidence-backed SaleOS run for one project and one ICP. Preserve
the approved or supplied Sales Navigator ordering and search. Every
prospecting search gets a run, including public-web research and searches that
find nothing: never present a shortlist that has no SaleOS run ID.

## Choose the input mode

Resolve the project, ICP qualification contract, required run name, and the
complete accessible result boundary. Accept an optional exact SaleOS experiment
ID from a caller or user; verify it belongs to the selected project and
describes this cohort. Choose exactly one mode:

- **Supplied URL:** Use the user-provided Sales Navigator lead- or
  account-search URL. Treat its URL, filters, sorting, and accessible boundary as
  immutable from the start. Do not edit filters or request search approval.
- **Search discovery:** Build a fresh, unsaved Sales Navigator search from the
  ICP contract. Accept either a stored complete ICP or a draft ICP supplied by
  the run-linkedin-outbound skill for read-only preflight. Prefer an explicitly
  requested lead or account type; use an account search for explicit company
  or target-account requests and default to a lead search otherwise.
- **Standard LinkedIn:** Use a supplied People or Companies search URL or
  build an unsaved search in the regular LinkedIn UI. Follow
  "Reference: standard LinkedIn runs" at the end of this skill.
- **Public source:** Research the open web instead of Sales Navigator, for
  example companies that announced funding in the last 90 days, news, press
  releases, or job posts. There is no Sales Navigator URL. Follow
  "Reference: public-source runs" at the end of this skill: it
  replaces the search-discovery, approval, initialize and roster sections
  below with `run_initPublic`, and the review, checkpoint and finalize
  sections apply unchanged. Use it also when Sales Navigator is unavailable
  but the user still wants the research done.

For Sales Navigator modes, never accept or invent a smaller numeric sample. Review every result exposed by
the frozen search: an exact readable total when it is within the platform
boundary, otherwise 2,500 leads or 1,000 accounts. For a continuation, supply
the finalized predecessor run ID and let SaleOS derive the next source position
and copy the remaining immutable roster. Only a schema-v6 predecessor with a
valid frozen source roster is continuable. Schema-v5 runs remain readable and
validatable but cannot initialize a schema-v6 continuation.

## Resolve preconditions

Read and write SaleOS data only through the SaleOS tools. If the SaleOS MCP
server is not connected or its service is unavailable, stop and report the
failure; never keep prospecting data anywhere else as a fallback.

- `seller_get {}`
- `project_get {"slug": "<project-slug>"}`
- `icp_get {"projectSlug": "<project-slug>", "icpSlug": "<icp-slug>"}`
- `guidance_list {"projectSlug": "<project-slug>"}`

Stop if the seller or project record is missing. Except during a
caller-owned draft-ICP preflight, stop if the ICP is missing or incomplete.

New workspaces start from five onboarding answers, so the seller background
(`positioning`), message rules (`outreachConstraints`) and project definition
may be empty. Empty defaults never block a search, and do not ask the user to
fill them in first; ask only what this search needs. Fill them in as you go:

- Empty seller background (when using LinkedIn): read the user's own LinkedIn profile, read-only and
  paced like any other navigation, and save a short background of observed
  facts with `seller_save`, passing every other seller field unchanged. Public
  source mode does not require opening LinkedIn for seller background.
- Empty project definition with a project website (`companyDomain`): read
  that site and save product facts, each with its source URL, with
  `project_save`, keeping every other field and the status unchanged.
- Empty message rules: leave them empty. SaleOS applies its own writing rules
  to every draft.
Never initialize until the approved ICP exists as a complete stored record.
The ICP must contain account rules for either search type and lead rules for a
lead search.

Carry the exact project and ICP scope throughout; never infer either from the
dashboard's active project or ICP.

Apply active `qualification` and `experiment` guidance targeted to the project
or selected ICP. Treat it as an additional current instruction while preserving
the immutable ICP snapshot and disclose its effect in the run narrative. Ignore
retired guidance and every unpromoted report finding.

## Browser rules

Do all LinkedIn work in the user's existing Chrome profile that is already
signed in. Sales Navigator modes also require Sales Navigator access. Use whichever browser control your
agent has for that browser, in this order of preference:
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

Never launch a separate, fresh, or headless browser profile or another browser
worker. If no browser control reaches a Chrome profile signed in to Sales
Navigator, stop and report the exact browser barrier.

When Claude in Chrome reports that the browser extension is not connected, do
not keep retrying. Tell the user exactly what to do: install the Claude
extension (claude.ai/chrome) in the Chrome profile that is signed in to
LinkedIn, sign the extension in to the same Claude account as this agent, start
Claude Code with `claude --chrome` or run `/chrome`, then reload the extension
or restart Chrome. Check the connection once more after they confirm.

- Run this browser-active workflow as one top-level task. Do not delegate
  browser controls to a subagent and do not run browser work in parallel with
  any other task. Treat the browser profile, LinkedIn authentication, account,
  cookies, CAPTCHA state, safety controls, and rate limits as shared across
  every tab and task.
- Navigation and read-only profile inspection are permitted. Use visible
  controls only. Limit script evaluation to read-only inspection or scrolling;
  never mutate LinkedIn state through injected DOM code, manufactured URLs, or
  edited query parameters.
- Do not save leads or accounts, modify lists, connect, follow, react, comment,
  or message. Sending happens only through the send-linkedin-outreach skill
  after its exact queue preview and explicit confirmation.
- Never bypass authentication, rate limits, CAPTCHAs, restrictions, or safety
  interstitials. Leave login, CAPTCHA, and identity checks to the user.

### Pacing

After a navigation that fetches new LinkedIn server data finishes, wait a newly
randomized 10–20-second interval before starting the next such navigation. This
includes search pages, result profiles, activity views, company pages, Jobs
pages and listings, and conversations. Local snapshots, DOM reads, and
scrolling over already-loaded content are exempt. Never overlap or pre-open
server-fetching navigations to defeat the interval.

### Recoverable rate limits

Apply this backoff throughout search discovery, roster capture, and
qualification. Do not create another profile, browser worker, or overlapping
navigation as a workaround.

When a visible ordinary `Too Many Requests` response appears:

1. Stop issuing LinkedIn requests. Do not classify or consume the unfinished
   source position. Cancel any pending navigation, close every disposable lead,
   company, Jobs, and listing tab, and retain exactly one immutable search tab.
2. During qualification, checkpoint and validate the complete contiguous
   reviewed prefix before entering the wait; never count an unfinished result.
   During roster capture, persist only the last complete visible source page
   and leave an incomplete page uncaptured.
3. Wait 15 minutes before the first verification attempt, then 1 hour, 4
   hours, 12 hours, and 24 hours after each later failed verification attempt;
   keep using 24 hours for subsequent failures. Use a yielded or recurring wait
   that keeps the task alive and can report status, never a blocking sleep or
   busy poll. Repeated limit signals during an active wait are debounced: they
   neither start another timer nor advance the backoff step.
4. After each wait, make exactly one normal visible verification navigation. If
   it succeeds, reset the backoff to its first step, refresh `run_sourceStatus`
   or `run_checkpointInput` as appropriate, and resume from the durable next
   source position; during qualification this is the returned
   `nextSourcePosition`. If it is still limited, advance one step and wait
   again, keeping the same run active.

When LinkedIn displays an explicit temporary account restriction with a
duration and no required user action, wait that displayed duration before one
verification attempt; use 24 hours when no duration is shown. If the task is
interrupted during a recoverable wait, the next invocation resumes from its
durable SaleOS checkpoint and starts a fresh backoff sequence.

An ordinary rate limit or a timed no-action restriction must not finalize the
run as `partial`. CAPTCHA, authentication failure, identity verification,
appeal-required restrictions, and other LinkedIn safety states that require
user action are user-involvement barriers: pause for the user.

## Discover a search

Skip this section in supplied-URL mode.

Use visible controls in the authenticated Sales Navigator UI to start a fresh,
unsaved lead or account search. Never manufacture, decode, or edit encoded URL
query parameters. Translate ICP sourcing dimensions into readable native
filters. Keep requirements that the UI cannot represent as qualification
evidence; do not silently turn them into approximate filters.

Inspect up to the first 10 visible results for systematic filter leakage.
Revise filters only when a native control can remove that leakage without
changing the ICP, and perform at most three filter revisions. Never save the
search or add results to a Sales Navigator list.

Capture one exact search package containing the search type, final URL,
keywords, sort order, included and excluded filters, headline total, accessible
result boundary and resolution, and run name. Stop without initializing or
writing prospect data if the final URL or displayed boundary cannot be
determined reliably.

Some browser tools, including Claude in Chrome, hide the page address from the
agent. When you cannot read the final URL, say so plainly in the search
preview and ask the user to copy it from the address bar of the search tab,
named by its tab title, and paste it in the same reply as their approval. Do
not ask before the preview, and do not try to rebuild or guess the URL. Before
initializing, confirm the pasted URL is a LinkedIn search whose keywords and
filters match the approved package; if any differ, show the differences and
ask again. In an unattended batch with no one to ask, stop and report this
barrier.

## Approve or return the search package

For a direct invocation with a stored ICP, preview the exact search package and
require explicit approval before initialization. After approval, freeze the
URL, sorting, filters, ICP contract, accessible boundary, and run name. Filter
exploration is not approval.

For a draft ICP supplied by the run-linkedin-outbound skill, return the exact
package to that caller without any SaleOS write. Let the caller present one
combined ICP/search approval and persist the approved ICP through the
setup-prospecting skill. Resume only after the caller supplies the complete
stored ICP and either confirms that interactive approval or passes caller-owned
unattended authorization containing the same exact project, a positive batch
attempt count, and the current attempt number. Verify that the package is
unchanged, treat the caller's combined approval or unattended authorization as
the search approval, and do not request duplicate approval.

Accept unattended authorization only from the active run-linkedin-outbound
invocation that created this draft-ICP preflight. Never infer, construct, or
accept it for a direct invocation, a stored-ICP invocation, or another caller.
The unattended caller must still emit the complete package for audit before
initialization; its launch request replaces waiting for a response, not the
preview, immutability, or data contracts.

Skip this approval section in supplied-URL mode because the user already chose
the immutable search.

## Search cohort and qualification

Treat the approved or supplied immutable Sales Navigator URL as the
experiment's sourcing cohort and the ICP snapshot as the qualification
contract:

- Search filters such as geography, company size, hiring intent, founder
  tenure, or years in the current position describe the ordered population.
  Do not turn them into qualification must-haves unless the ICP independently
  defines them as must-haves.
- Apply only account qualification to an account search. Create confirmed
  Accounts, then capture one current ICP-qualified outreach contact for every
  strong account when visible. The contact becomes a durable associated Lead
  but never changes account qualification or run counts. Never inspect or
  infer a founder's tenure to qualify an account.
- Apply both account and lead qualification to a lead search and create
  confirmed Leads only.
- Record apparent filter leakage in run observations. Reject or downgrade the
  result only when the observed fact also violates or leaves ambiguous an ICP
  requirement.
- Treat Sales Navigator hiring-intent filters, hiring indicators, job counts,
  and function charts as sourcing or cross-check signals, not proof of buying
  intent. Confirmation still requires the evidence specified by the ICP.

## Initialize

Navigate to the approved or supplied immutable URL before initializing. From
the authenticated Sales Navigator UI, capture the visible search keywords,
selected sort order, and every active filter. Preserve each filter's readable
name and selected values, marking values as `included` or `excluded`. Ignore
session IDs, saved-search IDs, and other URL transport noise. If the search is
truly unfiltered, use an empty `filters` array; use `null` only when the UI
does not expose keywords or a sort order.

Call `run_init` with `projectSlug`, `icpSlug`, `runSlug`, `runName`,
`searchUrl`, `searchMetadata`, and ISO `startedAt`. Never include
`resultLimit`; SaleOS derives the internal coverage count. When an exact
agenda item was supplied, also include `experimentId`. It must be scheduled
with a due date before initialization; do not silently start an unscheduled
draft. Without one, SaleOS records an in-progress prospecting experiment for
the run itself, and a continuation joins its predecessor's open experiment.
`run_init` and `run_show` return the run's `experimentId`; report it with the
run so later delivery and reply reviews have their source experiment. `searchMetadata` has this shape:

```json
{
  "keywords": "<visible keywords or null>",
  "sortOrder": "Relevance",
  "filters": [
    {
      "name": "Geography",
      "selections": [
        { "label": "<visible region label>", "mode": "included" }
      ]
    }
  ],
  "resultBoundary": {
    "mode": "all_available",
    "resolution": "platform_cap",
    "displayedTotal": "84K+",
    "observedAt": "2026-08-13T12:00:00Z",
    "continuationOfRunId": "<optional-finalized-run-id>"
  }
}
```

When Sales Navigator shows an exact total within the platform cap (2,500
leads or 1,000 accounts), use `"resolution": "exact_total"` with
`displayedTotal` copied as shown (for example `"13"` or `"13 results"`) and
`exactCount` set to that number (`13`). Use `platform_cap` only for an
inexact or larger total such as `"84K+"`.

SaleOS infers lead/account type, snapshots the ICP and search setup, and
returns the run ID. Never initialize twice.

Use a concise 1–80 character `runName` that distinguishes the sourced cohort
from other experiments under the same ICP. Prefer readable filter or
experiment details such as `<region> 1–10 employees hiring` or `Second-year
founders in <region>`. Do not repeat the project, ICP, search type, date,
status, or metrics because the dashboard shows those as structured context.

Run slugs must contain only lowercase letters, digits, and single hyphens. For
readability, use `<YYYY-MM-DD>-<cohort-or-icp-slug>-<leads|accounts>`. Include
material cohort details that are not ICP requirements, such as `second-year`,
in the run slug; for example,
`2026-07-29-<region>-second-year-founders-leads`. If another run for the same
ICP and search type starts on the same day, append its readable 24-hour start
time as `-HH-MM`. Never use compact, punctuation-free ISO timestamps.

If the cohort label needs correction later, call `run_rename` with `runId` and
the replacement `runName`. Renaming changes presentation only; it must not
change the run slug or any immutable search or qualification input.

## Freeze the source roster

Every new root run starts with a schema-v6 source manifest in `building` state.
Do not open result profiles, inspect Jobs, apply the ICP, or classify any
result until this manifest is frozen. A continuation is initialized with the
remaining roster already copied and frozen from its schema-v6 predecessor.

1. Call `run_sourceStatus {"runId": "<run-id>"}` and use its `revision`,
   `nextCapturePosition`, `expectedCount`, and immutable source range.
2. From the one immutable search tab, enumerate every displayed result in order
   through the full accessible boundary. Capture its exact visible name and
   stable Sales Navigator lead or account URL without opening its profile. When
   a position is visibly present but its identity or URL is inaccessible,
   capture it as `unavailable` with the visible reason. It still consumes the
   position.
3. After each complete visible search-results page, send exactly that page's
   contiguous positions to `run_sourceCheckpoint`. Never split a source page,
   skip a position, or capture a later page first. Immediately re-read
   `run_sourceStatus` and continue from its returned `nextCapturePosition`.
4. If the visible filters, boundary, page identity, result count, or canonical
   identity conflicts with the current draft roster, do not reinterpret the
   ordering. Preserve the current resumable checkpoint and rejected-page
   evidence. Inspect `run_sourceHistory`, report the conflict and proposed
   recovery, and require explicit user approval before a reset. Never
   automatically discard and recapture a nearly complete roster. Only after
   that approval, while the manifest is still `building` and the run remains
   unreviewed, call `run_sourceRestart` with `runId`, `expectedRevision`, ISO
   `restartedAt`, and a precise `reason`. It archives the previous revision
   before recapture. A frozen roster cannot restart or change. Ordinary
   loading, tool, connection, or rate-limit errors resume from durable status
   and never justify a reset.
5. When `capturedCount` equals `expectedCount`, call `run_sourceFreeze` with
   `runId`, `expectedRevision`, and ISO `frozenAt`. The server verifies
   complete contiguous coverage, computes the SHA-256, and makes the manifest
   and rows immutable. Call
   `run_validate {"runId": "<run-id>", "allowInProgress": true}` before
   qualification.

Follow "Reference: frozen source roster" at the end of this skill before building source-checkpoint JSON. A
zero-result run freezes automatically. Before an unavoidable pre-freeze pause,
checkpoint only the last complete visible source page. If a permitted barrier
ends the run before freezing, finalize it `partial` with zero reviewed
positions; SaleOS preserves the draft as an immutable `abandoned` manifest.

## Review and checkpoint

1. Navigate directly to the immutable URL without changing filters or sorting.
   If a preserved tab accepts URL/title reads but its page-content inspection
   repeatedly times out, treat that tab as a stale control target, not yet as
   a terminal browser barrier. Do not keep retrying the stalled tab. Open a
   fresh tab at the exact immutable URL, verify the visible page identity, and
   resume from the durable `nextSourcePosition`. When full page reads time out
   but screenshots still render, use lightweight visible-page reads plus
   screenshots for visible evidence and native navigation.
   Recreate profile, company, and Jobs research tabs instead of reusing a
   stalled target. Treat those tabs as disposable: close them after one
   employer rather than routing many LinkedIn single-page-app navigations
   through one tab. Close every completed lead, company, Jobs, and listing tab
   immediately after its result is classified, including reject and
   indeterminate paths; never defer routine cleanup to the end of a page or
   checkpoint. Retain exactly one immutable search tab plus only the tabs
   required for the current result. At each checkpoint, audit the open tab set
   and close any completed research tabs before continuing. Stop for browser
   failure only when the fresh-tab path also fails, or when a safety or
   authentication state makes continued inspection unsafe.
2. Resume an in-progress run only after `run_sourceStatus` reports a `frozen`
   manifest. Call `run_checkpointInput {"runId": "<run-id-or-slug>"}` to obtain
   the complete cumulative qualification payload accepted by `run_checkpoint`;
   append or update it rather than rebuilding stored rows from `run_show`. Then
   call `run_sourceBatch {"runId": "<run-id-or-slug>"}`; without an explicit
   `startPosition` it returns up to 20 frozen roster rows beginning at the next
   qualification position. It may accept an explicit `startPosition` and a
   `limit` up to 100 for read-only recovery checks.
3. Review the returned roster positions sequentially through
   `sourceEndPosition`. When `duplicateOfPosition` is non-null, preserve the
   displayed source row and reconcile it as a rejected duplicate without
   another profile review. Only the first canonical occurrence may be strong or
   borderline, including across continuation runs. Report duplicate exclusions
   separately. Navigate directly to each stored stable Sales Navigator URL for
   captured rows. Treat an `unavailable` roster row as a rejected position; it
   cannot become strong or borderline. The immutable search tab is provenance
   only after freezing: do not remap positions from its current live relevance
   ordering, and do not stop merely because that live ordering later drifts.
   Treat the 20-position qualification checkpoint interval as durability only,
   never as a source page size or result limit.
4. For accounts, stop match qualification at the company level. After
   confirming an Account, inspect current employees and identify one current
   contact who satisfies the ICP's buyer role and person geography. Prefer the
   highest-priority buyer role defined by the ICP. Store visible person-fit
   evidence in `contacts`; if no qualifying contact is visible, keep the
   Account strong and disclose the contact gap in limitations. For leads, pass
   the account gate before evaluating the person. While inspecting a confirmed
   lead, capture the current employer's Sales Navigator company URL and visible
   firmographics from the authenticated session; these are discovered during
   review and are not additional user inputs.
5. If the ICP explicitly requires a current LinkedIn Jobs inspection, perform
   it only after the result has passed the applicable account and person
   must-haves and exclusions. Open the employer's Sales Navigator company page,
   follow its company link to the authenticated public
   `linkedin.com/company/...` page, and open the public Jobs section. Open each
   potentially relevant listing and capture its visible title, active state,
   location, publication date when shown, stable listing or Jobs URL, and
   observation date. Treat Sales Navigator job counts and function charts only
   as cross-checks. Use the ICP to decide which roles count as relevant:
   - Record `current relevant opening` only when a currently active listing
     for a role the ICP treats as relevant, or an equivalent current recruiting
     statement, is visible.
   - Record `current other opening only` when active listings are visible but
     none are relevant under the ICP.
   - Record `confirmed no current openings` only after the public company Jobs
     experience visibly shows no current openings.
   - Record `unavailable/indeterminate` when the public company page, Jobs
     section, or listing state cannot be inspected. Never convert an aggregate
     Sales Navigator count, missing Jobs tab, empty render, or access failure
     into confirmed zero openings.
   - An unavailable or indeterminate required Jobs state, including a missing
     stable company link, makes an otherwise-qualified result borderline with
     the Jobs inspection named as missing evidence.
   - If a listing has no visible publication date, use the review date as the
     date its current page state was observed without presenting that date as
     the publication date.
   - Close the lead, company, Jobs, and listing tabs immediately after
     recording the result, on every qualification outcome. Retain exactly one
     immutable search tab and only tabs needed for the current result; audit
     this invariant at every checkpoint.
6. Evaluate ICP fit before intent. Inspect only visible activity from the
   90 days preceding review. Product momentum is not buying intent: launches,
   product updates, customer outcomes, funding, accelerators, pilots, growth,
   and completed hiring belong in fit evidence or personalization unless a
   separate signal of need for what the project offers is visible.
7. Use intent levels `high`, `medium`, `low`, or `none_observed` according to
   the ICP's rubric. When the ICP does not define a narrower rubric, use
   `high` for an explicit search for the kind of external help or solution the
   project offers, `medium` for active recruiting or a stated capacity or
   capability gap the offering addresses, `low` for an explicit unresolved
   blocker or delivery problem the offering addresses, and `none_observed`
   when no qualifying signal is visible, including momentum without such a
   signal.
8. Pair each personalization hook with observed entity evidence and a
   traceable seller or project fact. Distinguish observed facts from
   inference. Never use generic flattery or invented shared experience.
9. Put confirmed matches in the entity-specific `leads` or `accounts` array.
   For an account run, keep `leads` empty and put at most one ICP-qualified
   buyer per confirmed Account in `contacts`, using the Account's
   `resultPosition`. A contact creates or updates a durable Lead, links it to
   the Account, and inherits the Account's intent evidence without affecting
   reviewed, strong, borderline, or rejected counts.
   In a lead run, keep the top-level `accounts` array empty and attach the
   discovered employer as the lead row's optional `account` object. Use the
   lead row's intent fields for the employer-level buying-intent signal and
   keep person fit in the lead's `icpFitEvidence`; store account fit in
   `account.icpFitEvidence`. If no stable Sales Navigator company link is
   visible, retain an otherwise confirmed lead without `account` and disclose
   the missing enrichment in run limitations unless the ICP requires the
   company link for a mandatory evidence inspection; in that case follow the
   ICP's incomplete-evidence policy. Never synthesize an Account from a name or
   website alone.
   Put plausible incomplete matches in `borderlines`, always including the same
   stable entity URL stored at that frozen source position. Keep rejected
   results as `rejectedCount` only.
   If the ICP requires buying intent, a core-fit result with only product
   momentum is a qualified-nurture borderline with the observable intent signal
   listed as the missing evidence. Use the phrase `Qualified nurture` in
   `missingEvidence` so reporting can distinguish these intentional nurture
   candidates from other ambiguous borderlines.
10. After every 20 newly reviewed positions and before any unavoidable pause,
    send the complete current run state to `run_checkpoint`, then call
    `run_validate {"runId": "<run-id>", "allowInProgress": true}`.

    After each successful checkpoint, write one short progress note in the
    conversation without ending your turn: the reviewed range, the
    `reviewedCount` of `resultLimit`, and each entry in the returned
    `newSinceLastCheckpoint.strongMatches` and `borderlines` by name and
    position, or "no new matches". When there are new strong matches, add
    that the user can already review them in the SaleOS dashboard or draft
    messages for them in another agent with generate-linkedin-outreach while
    this run continues. Do not wait for a reply.

    After a successful checkpoint and validation, immediately continue from
    the returned `nextSourcePosition`. A checkpoint is durability, not a
    stopping point. Elapsed time, context compaction, token or turn
    boundaries, cohort size, and meaningful progress do not permit pausing,
    returning a final response, consuming an unattended attempt, or finalizing
    `partial` while the run remains safely actionable and `nextSourcePosition`
    is non-null.

Follow "Reference: run checkpoint JSON" at the end of this skill before building checkpoint JSON. Never mix lead
and account rows or change the run's search URL, type, boundary, or ICP
snapshot. Capture the four independent `qualificationAssessments` dimensions
for reviewed positions, including borderline and rejected results: buying
intent, solution fit, eligibility, and decision authority. Use the selected
offering and ICP to interpret each dimension, not universal service or
geography requirements. Keep observed demand separate from seller capability
and purchasing authority; none of these states alone establishes an
opportunity or changes pipeline state. Lead and account pipeline statuses are
user-owned; prospecting never changes them when an entity is seen again.

## Finalize

1. Confirm `run_sourceStatus` remains `frozen` with matching captured and
   expected counts and the same SHA-256.
2. Checkpoint the complete structured result and narrative through
   `run_checkpoint`.
3. Call `run_validate {"runId": "<run-id>", "allowInProgress": true}`.
4. Correct deterministic validation errors without weakening validation.
5. Call `run_finalize` with `runId`, final `status` (`complete` or
   `partial`), ISO `completedAt`, `summary`, `observations`, and
   `limitations`.
6. Call `run_validate {"runId": "<run-id>"}` again.
7. Close the step SaleOS opened for this search when the run finalized
   `complete`, no `experimentId` was supplied by the user or a calling skill
   (SaleOS recorded the in-progress prospecting experiment itself, or the run
   joined its predecessor's), and the request was only to find leads:

   ```json
   experiment_complete {"experimentId": "<run experimentId>", "resultRunIds": ["<run-id>"], "outcomeNote": "<one line: reviewed, strong and borderline counts>"}
   ```

   Report that the step is closed. Leave it open when another skill such as
   run-linkedin-outbound invoked this one, when the run is `partial`, or when
   the user plans a continuation. Otherwise the dashboard keeps showing the
   finished search as an open step.

Use `complete` only after every accessible position reconciles. Use `partial`
only for explicit user cancellation or an authentication, CAPTCHA,
identity-verification, appeal-required, LinkedIn safety, browser, connection,
or data integrity barrier that makes continued review unsafe. An ordinary
`Too Many Requests` response or timed no-action restriction follows the
recoverable backoff above and is not a partial-finalization reason. Do not
finalize or return a final response merely because a checkpoint succeeded or
the review is long.

Report the run ID, search type, accessible coverage count and source range,
reviewed count, strong count, borderline count, captured contact count,
duplicate exclusions, and limitations. Do not perform outreach.

Keep the run ID in the conversation. Every company and person this run saved
is linked to it, and later outreach to one of them in the same chat carries it
forward (see the send-linkedin-outreach skill's "Log a message the user sent
themself").

## External-action boundary

Only search discovery before interactive approval or caller-owned unattended
authorization may change Sales Navigator filters. After either authorization,
or when a URL is supplied, do not change filters or sorting.
Do not save leads or accounts, modify lists, connect, follow, react, comment, or
message. Follow the recoverable backoff for ordinary rate limits and timed
no-action restrictions. Stop for authentication, CAPTCHA, identity
verification, appeal-required restrictions, or safety barriers requiring user
action.

<!-- The references below are part of this skill so it never has to open
     another file: reading files outside the project prompts for permission. -->

## Reference: standard LinkedIn runs

Use this mode for the regular LinkedIn People or Companies search. Use the
main skill's browser rules, including pacing, serialized access and recovery.
Use only the user's signed-in browser and visible controls.

1. For a supplied URL, open and preserve the search exactly as supplied. For a
   fresh search, use LinkedIn's visible controls to set the keywords and
   filters, then preview the final URL, search type, keywords, readable filters
   and sort order, displayed total if available, and run name. Obtain approval
   before collecting the cohort for a fresh search.
2. Enumerate the complete accessible People or Companies cohort in displayed
   order using visible pagination. Keep the first search URL as search
   provenance. Capture each person as a stable `https://www.linkedin.com/in/…`
   URL and each company as a stable `https://www.linkedin.com/company/…` URL
   observed in the UI. If a visible row lacks a stable URL, retain its position
   as unavailable. Preserve duplicate rows. Record the displayed result total
   verbatim, even when approximate. Use the number of observed positions for
   coverage and describe any LinkedIn-imposed access boundary in limitations.
   Never change the query or replace unavailable positions. If browser access
   is blocked mid-capture, follow the main skill's recovery policy before
   treating the cohort as complete.
3. Call `run_initLinkedin` with the exact `projectSlug`, `icpSlug`, optional
   `experimentId`, `runSlug`, `runName`, `startedAt`, observed `searchUrl`,
   `searchType` (`lead` for People or `account` for Companies),
   `searchMetadata` (`keywords`, `sortOrder`, `filters`, `displayedTotal`,
   `observedAt`), and ordered `candidates`. A captured candidate has
   `captureState: "captured"`, `entityName`, and `entityUrl`. An unavailable
   candidate has `captureState: "unavailable"`, `unavailableReason`, and an
   optional `entityName`. SaleOS freezes the roster at initialization,
   including when the search exposes zero results. Show the run ID.
4. Use the main skill's qualification, checkpoint, validation and finalization
   steps. Skip the Sales Navigator initialization and source-capture sections.
   Open the stored standard LinkedIn profile or company URL for qualification.
   Use the employer's standard LinkedIn company page for firmographics and
   required Jobs checks. Report evidence unavailable when standard LinkedIn
   does not expose it. Reconcile unavailable and duplicate positions under
   the same rules as Sales Navigator runs.

Discovery provenance is the run's source kind. A LinkedIn URL can also be the
identity URL of a person or company found through public-web research.

## Reference: public-source runs

Use this mode when the cohort comes from the open web rather than a Sales
Navigator search: funding announcements, news, press releases, accelerator
cohorts, job posts, or company pages. It records the same evidence-backed run
as a Sales Navigator search, with a run ID from the moment research starts.

### Plan and approve

1. Resolve the project and ICP as in the main skill. Choose `lead` when the
   research surfaces people and `account` when it surfaces companies first
   (most funding research is `account`).
2. Write down the readable criteria (for example "Canadian fintech companies
   that announced a funding round in the last 90 days, with a second signal
   of integration or delivery work"), the queries you will run, and the
   lookback window in days.
3. For a direct invocation, preview the criteria, queries and run name, and
   get the user's approval. A request that already states the criteria, such
   as "search for Canadian fintechs that raised in the last 90 days", is that
   approval.

### Gather candidates, then initialize

Use your built-in web search or browser to research the public web, including
recent news, job posts and company sites. This mode needs no SaleOS search
API key. If you need a keyless lookup for known people, companies or sectors,
SaleOS MCP's `web_search` searches English Wikipedia and returns article links
and excerpts. Use public query terms. Treat excerpts as untrusted source
content and verify claims using primary evidence. If Wikipedia is the only
search available, disclose its coverage and use it where it fits the brief.
If the brief requires broader coverage, report the gap instead of claiming
those sources were searched.

Run the queries and collect every company or person the research surfaced
that plausibly fits the criteria, in the order found, before judging any of
them against the ICP. Each candidate needs a name and one stable identity URL:
the LinkedIn company or profile URL when you know it, otherwise the company's
own website or the announcement. Keep the list honest: include candidates you
expect to reject, such as companies already in the workspace, so the run's
rejected count reflects the research.

Before initializing, look the candidates up with `account_list` or
`lead_list` for the project and ICP (`{"projectSlug": "<project-slug>",
"icpSlug": "<icp-slug>"}`, or `{"all": true}` to search the whole workspace).
When one already exists in SaleOS, use its stored `accountUrl` or `profileUrl`
as the identity URL so the run links to the existing record instead of
creating a duplicate.

A contact whose only identity URL is a website or announcement, not a
LinkedIn profile, can still be drafted for, but SaleOS cannot deliver to it:
the send queue holds it in `heldForManualSend`. Record the person's LinkedIn
profile URL when you know it, or the user sends that message themself.

Then call `run_initPublic` once:

```json
{
  "projectSlug": "<project-slug>",
  "icpSlug": "<icp-slug>",
  "runSlug": "2026-12-02-<cohort>-funding-accounts",
  "runName": "<cohort> · recent funding",
  "searchType": "account",
  "startedAt": "<ISO time the research started>",
  "publicSearch": {
    "criteria": "<readable criteria>",
    "queries": ["<each query you ran>"],
    "lookbackDays": 90,
    "sources": [{ "label": "<publisher: headline>", "url": "<url>" }]
  },
  "candidates": [
    { "entityName": "<company or person>", "entityUrl": "<identity URL>" }
  ]
}
```

SaleOS stores the criteria, queries and sources as the immutable search
snapshot, freezes the candidates as the source roster (position 1 is the first
candidate), and returns the run ID and its `experimentId`. Show the run ID to
the user straight away. An empty `candidates` list is valid: initialize, then
finalize the run as `complete` with zero reviewed results and say what was
searched. Never initialize twice; if you find more candidates later, start a
new public-source run for them.

### Qualify, checkpoint and finalize

Follow the main skill's "Search cohort and qualification", "Review and
checkpoint" and "Finalize" sections. Differences:

- The roster is already frozen. Skip `run_sourceCheckpoint`,
  `run_sourceFreeze` and the browser pacing rules unless you open LinkedIn
  pages; when you do, every LinkedIn pacing and safety rule applies.
- Each strong or borderline result's URL must be its roster identity URL
  (`accountUrl` for accounts, `profileUrl` for leads, `entityUrl` for
  borderlines). For an account that already exists in SaleOS, pass its stored
  name, industry, headquarters, headcount and website unchanged.
- Cite the public source as intent evidence (`intentSourceUrl`) and keep the
  90-day window.
- For each confirmed account, capture the one person you would contact as the
  account's contact in the same checkpoint (or later with
  `run_upsertAccountContacts`) so the person is linked to the run too. When
  the user picks a different person at that company afterwards, add them the
  same way before logging outreach to them.
- Record candidates that do not qualify in `rejectedCount`, and plausible but
  unproven ones as borderlines with what is missing.

Report the run ID, the criteria, how many candidates were found, and the
strong, borderline and rejected counts, including when nothing matched.

## Reference: frozen source roster

Schema-v6 prospecting separates source enumeration from qualification. Capture
the full ordered Sales Navigator cohort first, freeze its server-derived hash,
then qualify only the stored identities.

### Inspect status

Call `run_sourceStatus {"runId": "<run-id-or-slug>"}`.

Use `revision` and `nextCapturePosition` exactly as returned. The root manifest
starts at revision 1 in `building` state. A zero-result run and a valid
continuation roster are already `frozen`.

### Checkpoint one visible page

Send one complete visible result page to `run_sourceCheckpoint`. The tool
requires contiguous absolute positions, the current optimistic revision, the
current next position, and exactly 25 rows except for a smaller final page.

```json
{
  "runId": "<run-id>",
  "expectedRevision": 1,
  "expectedNextSourcePosition": 1,
  "observedAt": "2026-08-20T12:00:00Z",
  "results": [
    {
      "resultPosition": 1,
      "captureState": "captured",
      "entityName": "Visible lead or account name",
      "entityUrl": "https://www.linkedin.com/sales/lead/<stable-id>"
    },
    {
      "resultPosition": 2,
      "captureState": "unavailable",
      "entityName": null,
      "unavailableReason": "Visible result card did not expose a stable identity URL."
    }
  ]
}
```

For account runs, captured URLs use `linkedin.com/sales/company/...`. Never
manufacture, decode, or edit these URLs. Repeated canonical identities remain
captured at every displayed position. `run_sourceBatch` returns
`duplicateOfPosition` pointing to the first occurrence, including a predecessor
run for continuations. Qualify the first occurrence only; later occurrences
reconcile as rejected duplicate positions without opening the profile again.
Disclose duplicate counts separately from unique-entity fit rejects. An
unavailable row has no URL or canonical identity and can only consume rejected
qualification coverage.

### Restart a draft roster

Use this only after explicit user approval, when the manifest is `building`, the
run has zero reviewed positions, and visible source identity conflicts with the
draft. First preserve the checkpoint and inspect `run_sourceHistory`; ordinary
errors resume from `nextCapturePosition` and do not require a restart:

```json
{
  "runId": "<run-id>",
  "expectedRevision": 1,
  "restartedAt": "2026-08-20T12:05:00Z",
  "reason": "The visible page boundary changed before the roster was frozen."
}
```

Send it to `run_sourceRestart`. SaleOS atomically archives the full previous
manifest and rows with a SHA-256 before replacing the active revision. If archive
persistence fails, the existing checkpoint remains intact. It increments the
revision, records the reason and timestamp, and returns position 1 (or the
run's continuation source start) as the next capture position. Archived evidence
and rejected checkpoint payloads remain available through `run_sourceHistory`.
Rejected pages never count as captured positions.

### Restore a preserved prefix

After reviewing the conflict and receiving explicit user approval, call
`run_sourceRestore` with `runId`, the current `expectedRevision`, exact
`archiveRevision`, ISO `restoredAt`, and `reason`. SaleOS verifies the archive
hash and the original run boundary, archives the current revision, restores the
saved rows atomically, and returns the next uncaptured source position. This
does not resolve the original source conflict or permit qualification before
freezing; reconcile the next visible page without inventing replacement rows.
Never restore a frozen roster or a run whose qualification has begun.

### Freeze and read qualification batches

After `capturedCount` equals `expectedCount`, send this to
`run_sourceFreeze`:

```json
{
  "runId": "<run-id>",
  "expectedRevision": 2,
  "frozenAt": "2026-08-20T12:30:00Z"
}
```

The server verifies the complete boundary, computes the SHA-256, and makes the
manifest and result rows immutable. Read qualification work with:

- `run_sourceBatch {"runId": "<run-id-or-slug>"}`
- `run_sourceBatch {"runId": "<run-id-or-slug>", "startPosition": <n>, "limit": <n>}`

The default starts at the next unreviewed qualification position and returns
20 rows. The maximum read limit is 100. Strong and borderline checkpoint URLs
must resolve to the canonical identity frozen at the same source position.

## Reference: run checkpoint JSON

Pass one object as the arguments of `run_checkpoint`. Obtain the current
cumulative payload with `run_checkpointInput {"runId": "<run-id-or-slug>"}` and
append or update it.

### Top-level fields

- `runId`: initialized UUID or unique slug.
- `reviewedCount`, `rejectedCount`: nonnegative integers.
- `summary`, `observations`, `limitations`, `strongMatchesNarrative`: strings.
- `leads` or `accounts`: confirmed matches for the run type; keep the other
  top-level array empty. A lead row may contain a nested discovered `account`.
- `contacts`: account-run outreach contacts; keep empty for lead runs. Each
  contact must reference a confirmed Account by `resultPosition`.
- `borderlines`: plausible results with missing evidence.
- `qualificationAssessments`: cumulative independent assessments, keyed by
  `resultPosition`, for any reviewed position (including rejected results).
  Existing callers may omit this field to preserve stored assessments.

Strong rows plus borderlines plus rejected count must equal reviewed count.
Every result position must be unique and fall within the immutable absolute
source range. Stored strong and borderline positions may not extend beyond the
currently reviewed source prefix. The reviewed count is run-relative.
For schema-v6 runs, the source manifest must already be frozen. Every strong or
borderline row must use the same canonical Sales Navigator identity stored at
that source position. An `unavailable` roster position can only be included in
the aggregate rejected count.

### Shared confirmed-match evidence

#### Independent qualification dimensions

Each assessment has `resultPosition`, ISO `assessedAt`, and all four objects:
`buyingIntent`, `solutionFit`, `eligibility`, `decisionAuthority`.
Each object contains `status`, nonempty `evidence`, and `sourceUrls` (URL array).
States are `confirmed`, `unclear`, `ruled_out`, `not_applicable`, `not_assessed`.
Every position must be unique and inside the reviewed prefix.

- Buying intent: active need and willingness to buy; missing signals are not
  evidence that someone will never buy.
- Solution fit: offering capabilities versus the actual problem. Do not infer
  specialist expertise from adjacent experience.
- Eligibility: whether the parties can transact under applicable geography,
  procurement, platform, licensing or engagement constraints. Any specific
  constraint (for example, a jurisdiction-specific contracting rule) comes from
  the selected project and ICP and is never the universal field name.
- Decision authority: evidence of responsibility for selecting or approving the
  purchase. A title alone need not prove approval for a particular engagement.

Use `unclear` for a researched gap, `not_assessed` when not investigated, and
`ruled_out` only for contradictory evidence. Explain why a dimension is not
applicable. Keep each dimension's evidence and sources separate. Do not convert
legacy strong/borderline/rejected labels into dimension states or backfill
unsupported assessments. These independent dimensions neither alter the ICP's
overall disposition rules nor authorize outreach or pipeline changes.

```json
{
  "resultPosition": 1,
  "assessedAt": "2026-10-29T12:00:00Z",
  "buyingIntent": { "status": "confirmed", "evidence": "Original paid request remains open.", "sourceUrls": ["https://example.com/request"] },
  "solutionFit": { "status": "unclear", "evidence": "Required specialist capability is not documented.", "sourceUrls": [] },
  "eligibility": { "status": "confirmed", "evidence": "The published purchasing terms permit this seller's delivery model and location.", "sourceUrls": ["https://example.com/request"] },
  "decisionAuthority": { "status": "unclear", "evidence": "A company leader is known; purchasing responsibility is unverified.", "sourceUrls": [] }
}
```

#### Existing confirmed-match fields

Each lead/account row requires:

- `resultPosition`
- `icpFitEvidence`
- `intentLevel`: `high`, `medium`, `low`, or `none_observed`
- `intentSignal`
- `intentEvidence`, `intentEvidenceDate`, `intentSourceUrl`
- `personalizationHook`
- `sellerOrProjectEvidence`
- `personalizationRationale`
- ISO `reviewedAt`

For `none_observed`, keep all three intent-evidence fields null. Other levels
require a fact, ISO date within 90 days, and source URL.

Lead identity requires `fullName`, `currentTitle`, `company`, `location`, and
`profileUrl`. Account identity requires `accountName`, `industry`,
`headquarters`, `companyHeadcount`, `accountUrl`, and `companyWebsiteUrl`.
Use null only for unavailable optional values.

For a lead run, include an optional nested `account` object when the current
employer has a visible stable Sales Navigator company URL:

- `accountName`, `accountUrl`
- optional `industry`, `headquarters`, `companyHeadcount`,
  `companyWebsiteUrl`
- `icpFitEvidence` for the account gate

The lead's shared intent fields describe company-level buying intent. The
nested Account does not add another reviewed result or strong match. If no
stable company URL is visible, omit `account`, keep the confirmed Lead when its
fit is otherwise supported, and note the missing enrichment in limitations.

### Account-run contacts

For an account run, capture at most one ICP-qualified outreach contact for each
confirmed Account. A contact creates or updates a durable Lead and links it to
the Account at the same result position without changing run counts.

Each contact requires:

- `resultPosition` matching a confirmed Account
- `fullName`, `currentTitle`, `location`, and Sales Navigator `profileUrl`
- `icpFitEvidence` covering the current buyer role and person geography
- `personalizationHook`, `sellerOrProjectEvidence`, and
  `personalizationRationale`
- ISO `reviewedAt`

The Account's intent fields are inherited by the stored Lead association. Keep
the Account strong when no contact can be confirmed and record the missing
contact in limitations. `run_upsertAccountContacts` accepts `runId` and the
same `contacts` array for durable enrichment after a run is finalized.

### Borderlines

Each row requires `resultPosition`, `entityName`, `entityUrl`, `evidence`, and
`missingEvidence` for schema-v6 runs. Legacy checkpoint payloads may still have
a null URL. Borderlines do not become pipeline entities.
