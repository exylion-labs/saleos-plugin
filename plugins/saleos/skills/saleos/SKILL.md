---
name: saleos
description: >-
  Start with SaleOS when you ask for help, want to see what you can do or what
  to do next in your workspace, or explicitly invoke $saleos with a request.
  Shows relevant options or routes a clear request directly to the existing
  workflow. Requires the SaleOS MCP server to be connected.
---

# SaleOS

These SaleOS skills are version 1.9.1. Before you start, call
`workspace_show {}`. If its `saleosSkills.currentVersion` is newer, tell the
user once that their SaleOS skills are out of date and that
`saleosSkills.updateCommand` updates them, then continue. Reuse the result for
this invocation. If SaleOS is unavailable or authentication fails, report the
connection problem and stop.

Use the words the SaleOS dashboard uses: say
"target profile" for an ICP, "lead search" for a run, and "next step" for an
experiment. Show names to the user and carry exact slugs and IDs into tools.

If a request needs the user's browser, use their own Chrome through the
agent's Chrome extension, never a browser built into the agent app. If the
extension is missing or its call fails, as it always does in Codex CLI, use the
`chrome-devtools` tools connected to that same Chrome.

## Choose what to do

- **Clear request:** skip the menu. Use the routing table to load the matching
  skill and continue with the user's original request and constraints. If a
  required project or target profile is ambiguous, ask only for that choice
  and use the matching names from `workspace_show`. A sole matching scope can
  resolve an omitted name unless the workflow requires the user to name it.
  Dashboard defaults do not establish agent scope. A named project or profile
  that cannot be found must never silently fall back to another.
- **Open-ended request:** use the workspace to offer a short set of relevant
  actions, name the project or target profile where it matters, and ask what
  the user wants to do. With no project, offer to set up the first product and
  target profile. For a project without a target profile, offer to add one.
  For an existing target profile, offer a lead search and prioritize any
  pending work you can verify. When several projects or target profiles are
  plausible, offer a focused choice using their names before reading scoped
  work. Respect any project or target profile the user already specified.

For an open-ended request with a resolved scope, use only the read tools
needed to ground the menu:

- `project_get {slug}` lists lead searches and report headlines. Offer to
  review a completed search or report when there is one in the relevant scope.
- `outreach_draftCandidates {projectSlug, icpSlug}` identifies New leads that
  can be considered for drafting. Offer to draft when candidates exist.
- `outreach_queue {projectSlug, icpSlug}` shows eligible saved drafts. Offer
  to preview the queue when it has messages, without displaying the full
  drafts in the menu.
- `experiment_list {projectSlug}` shows open next steps. Name a relevant one
  when it helps the user choose, and preserve its recorded scope and timing.

The menu performs no writes and opens no browser. Wait for the user's choice
before loading the workflow. If a scoped read fails, do not guess what work is
pending. Offer only actions supported by the workspace information available.

## Route to the existing workflow

Load the selected sibling skill in full and follow it in this chat. Keep its
scope, evidence requirements, and approval steps.

Load a sibling skill with your agent's skill tool rather than opening its file: in Claude Code, the Skill tool with `saleos:<skill-name>`; in Codex, `$saleos:<skill-name>` (or `$<skill-name>` when the skills were installed without the plugin). Reading a file outside the user's project makes Claude Code ask for permission, so read the linked `SKILL.md` only when no skill tool is available.

| User intent | Skill |
| --- | --- |
| Set up the seller, add a product, or add or revise a target profile | [setup-prospecting](../setup-prospecting/SKILL.md) |
| Find or qualify prospects for an existing target profile | [find-qualified-prospects](../find-qualified-prospects/SKILL.md) |
| Write or revise unsent LinkedIn outreach | [generate-linkedin-outreach](../generate-linkedin-outreach/SKILL.md) |
| Preview or send saved outreach, log a manual send, or revise a sent message | [send-linkedin-outreach](../send-linkedin-outreach/SKILL.md) |
| Check replies, review lead searches or performance, or manage report guidance | [review-prospecting-run](../review-prospecting-run/SKILL.md) |
| Schedule an evidence-backed next step from a confirmed delivery or saved report | [record-next-experiment](../record-next-experiment/SKILL.md) |
| Run a complete LinkedIn outbound experiment for an existing product | [run-linkedin-outbound](../run-linkedin-outbound/SKILL.md) |

A menu selection starts the chosen workflow. Interactive searches retain
their required search preview and approval. Delivery still needs explicit
confirmation of the exact queue after it is shown. For preview-only requests,
stop after showing the queue. An edit to sent outreach follows the sending
skill's exact-edit authorization. Unattended outbound requires an explicit
request naming one project and a positive attempt count and ends with unsent
drafts. Carry forward any read-only request and use the review skill's
`without saving` mode when requested.
