---
name: setup-prospecting
description: >-
  Use when you want to set up or refresh your SaleOS seller profile, capture
  your LinkedIn background, add a product project, or create or revise an ICP
  (customer hypothesis) before running a prospecting search. Requires the
  SaleOS MCP server to be connected. Do not use for live Sales Navigator
  research or for reviewing a completed run.
---

# Setup Prospecting

These SaleOS skills are version 1.9.1. Before you start, call
`workspace_show {}`. If its `saleosSkills.currentVersion` is newer, tell the
user once that their SaleOS skills are out of date and that
`saleosSkills.updateCommand` updates them, then continue.

When you talk to the user, use the words the SaleOS dashboard uses: say
"target profile" for an ICP, "lead search" for a run, and "next step" for an
experiment (a "Find leads", "Send outreach", or "Check replies" step). Keep the
tool and field names, such as `run_init` or `experimentId`, only in tool calls.

Maintain the durable inputs that prospecting runs depend on. SaleOS is the
source of truth; do not create seller, project, or ICP data as local files.

## Read current state

Use only the SaleOS tools below. If the SaleOS MCP server is not connected or a
tool call fails because the service is unavailable, stop and report the
failure; never keep seller, project, or ICP data anywhere else as a fallback.

- `workspace_show {}`
- `seller_get {}`
- `project_get {"slug": "<project-slug>"}` (use `project_list` to discover
  existing projects)
- `icp_get {"projectSlug": "<project-slug>", "icpSlug": "<icp-slug>"}`

A new workspace is created from five onboarding answers (`workspace_start`):
name, company or product, optional website, what the product does and the
target customers. Its background, message rules and project definition start
empty, and its first target profile is already complete, so a lead search can
run without this skill. Use it when the user wants to refresh or extend that
setup.

Select one operation: normalize the seller, create/update one product project,
or create/update one ICP. Preserve existing meaning unless the user explicitly
requests a change. For project or ICP work, carry the exact slugs through every
read and write; never infer agent scope from the dashboard's active project or
ICP.

## Write structured records

Pass one JSON object as the arguments of the relevant tool:

- `seller_save`
- `project_save`
- `icp_save`

`updatedAt` is optional; the server stamps the current time when it is
omitted. Use the validation errors as the contract for required fields.
Include complete source content as seller documents; SaleOS hashes and stores
it. Keep seller positioning company-agnostic. Put company facts, markets,
product proof, and claim restrictions in the relevant project.

For an ICP:

- Give it a short readable `name` of up to 80 characters, such as
  `Toronto seed-stage founders`; the dashboard shows it everywhere. When
  revising an ICP, keep its name unless the user asks to change it.
- Define one falsifiable hypothesis.
- Separate account and lead qualification in `definition`.
- Include must-haves, positive and intent signals, exclusions, and
  strong/borderline policies.
- Separate product momentum from buying intent. Launches, product updates,
  customer outcomes, funding, accelerators, pilots, growth, and completed
  hiring may support fit or personalization but do not by themselves show
  intent to obtain what the project offers.
- Define intent levels explicitly when an ICP uses intent as a qualification
  gate. Reserve `high` for an explicit search for the kind of external help or
  solution the project offers, `medium` for active recruiting or a stated
  capacity or capability gap the offering addresses, `low` for an explicit
  unresolved blocker or delivery problem the offering addresses, and
  `none_observed` for momentum without such a signal.
- Require strong leads to pass both the account and person gates.
- Never copy unsupported assumptions from another ICP.

Set a definition to `complete` only when it is decision-ready. Read the record
back with the matching get tool after saving, then report what changed and any
missing information.
