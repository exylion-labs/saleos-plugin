---
name: record-next-experiment
description: >-
  Close one evidence-backed SaleOS experiment stage and save its next
  structured agenda step. Use when you want to schedule the exact-cohort reply
  review after a LinkedIn delivery session confirmed one or more sends, or to
  turn a saved prospecting report's recommendation into the next review,
  outreach, or prospecting experiment. Requires the SaleOS MCP server
  (`saleos`) to be connected. Does not send outreach, inspect LinkedIn, create
  reports, or invent an experiment before evidence exists.
---

# Record Next Experiment

These SaleOS skills are version 1.9.1. Before you start, call
`workspace_show {}`. If its `saleosSkills.currentVersion` is newer, tell the
user once that their SaleOS skills are out of date and that
`saleosSkills.updateCommand` updates them, then continue.

When you talk to the user, use the words the SaleOS dashboard uses: say
"target profile" for an ICP, "lead search" for a run, and "next step" for an
experiment (a "Find leads", "Send outreach", or "Check replies" step). Keep the
tool and field names, such as `run_init` or `experimentId`, only in tool calls.

Persist experiment transitions only through the SaleOS tools on the connected
`saleos` MCP server. Carry one exact project and ICP scope; never infer either
from dashboard context (the active project and ICP are dashboard preferences
only). If the SaleOS tools are unavailable or return an authentication error,
stop and report it; never write experiment state anywhere else.

## Choose one mode

- **Post-delivery:** accept the exact source experiment, ended delivery-session
  ID, confirmed or reconciled message IDs with their stored `sentAt` values,
  remaining eligible count, unresolved fences, and result run IDs from the
  calling workflow.
- **Post-review:** accept one saved report and, when present, the tracked review
  experiment that produced it. The report recommendation is the evidence for
  its successors.

Do not combine the modes. Perform no browser action.

## Record a post-delivery reply review

Require at least one delivery confirmed by SaleOS. When the caller supplied no
source experiment, use the `experimentId` that `run_show` returns for the run
the sent drafts came from; every run has one. Never invent or reuse an
unrelated experiment. Do not accept a Send click,
draft, browser observation, or uncertain fence as delivery evidence. After the
send-linkedin-outreach skill ends its session, call
`experiment_recordReplyReview` with this exact shape:

```json
{
  "projectSlug": "<project-slug>",
  "icpSlug": "<icp-slug>",
  "sourceExperimentId": "<experiment-id>",
  "deliverySessionId": "<ended-session-id>",
  "messageIds": ["<every message confirmed by this session>"]
}
```

The tool validates the ended session, exact project/ICP scope, every
`confirmed_sent` lease owned by that session, and the complete message set. It
idempotently creates `reply-review-<delivery-session-id>`, links its immutable
message cohort and predecessor, and schedules it for the date on which the
latest send reaches three UTC business days of maturity. Never hand-calculate,
broaden, trim, merge, or replace that cohort.

Create no reply review when the session confirmed nothing. A legitimately
empty queue follows the caller's existing completion rule; a declined or
unsuccessful nonempty delivery remains open.

After recording the review, re-read the queue with
`outreach_queue {projectSlug, icpSlug}` and the fences with
`outreach_deliveryStatus {}`. Complete the source experiment with
`experiment_complete`, passing its result run IDs and a concise delivery
outcome, only when the caller reached its intended stopping point, the exact
queue has no remaining eligible rows (rows in `heldForManualSend` need the
user to send them manually and do not block completion), and this invocation
has no unresolved fence. When the source experiment is already completed (for
example a standalone lead search closed its own step), there is nothing to
complete: report it as done rather than calling `experiment_complete` again. If any delivery work remains, leave the source experiment open and
report the scheduled review for the confirmed subset. A partial review uses
lineage, not a blocking dependency, so it can mature while the source remains
open.

An uncertain delivery fence is never resolved here. Preserve it and report it;
its resolution requires the user's explicit decision in the send workflow.

## Record report-derived successors

Read the saved report with `report_show {reportId}`, the project agenda
including closed items with `experiment_list {projectSlug, includeClosed: true}`,
and the tracked review experiment with `experiment_show {experiment}` when
supplied. Turn the report's concrete `nextExperiment` recommendation into one
or more agenda records through `experiment_save`:

- use stable project-scoped slugs so a replacement report updates rather than
  duplicates its recommendation;
- include `sourceExperimentId` when the report came from a tracked review;
- include the report ID in `sourceReportIds`;
- split records only when their types, evidence, activation conditions, or
  dependencies differ;
- use an existing ICP slug or a planned ICP slug, never both;
- save an unscheduled recommendation as `draft` with `dueOn: null`;
- use `planned` only when the user or source evidence supplies an honest date
  (a planned or in-progress experiment always requires a due date).

Do not invent a message treatment, ICP, deadline, or speculative successor
before the report exists. Preserve the same source lineage on replacement
reports; lineage is immutable.

Create or update every successor before completing the tracked review item.
Then call `experiment_complete` with the saved report as `resultReportIds` and
a concise outcome note. Never complete a newly recommended successor.
Completion is always explicit and requires a result run, result report, or
outcome note.

## Complete

Report the source experiment, persisted successor IDs and states, exact linked
message count when applicable, maturity timestamp and agenda date, completion
or open status of the source, and any remaining queue rows or delivery fences.
