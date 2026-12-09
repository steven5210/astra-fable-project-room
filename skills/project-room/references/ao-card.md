# AO operator card

Work a normal AO room (`workflow: "fable_engineering"`) phase by phase from this card.
Each phase names the tools and the rules that always apply. Open the linked
section of [the full AO guide](ao.md) only when a phase's **Stop** line matches,
or for a situation this card does not cover. When in doubt, read the full section;
this card never overrides it.

Rules for every phase:
- Astra owns product intent, spec revisions, finding dispositions and independent
  acceptance. Fable owns engineering interpretation, delegation and the
  engineering verdict. In a normal room, Astra does not implement; the operator runs
  probes, gates and checks that Fable requests.
- Use a stable, new `request_id` per logical send. An identical repeated call
  reads the saved record. Never resend under a new ID after `uncertain`,
  `failed`, `interrupted`, `cancelled`, `recovered` or a lost acknowledgement.
- While an owned turn is submitted or running, wait only with `ao_room_sync`,
  setting `wait_seconds` to the maximum its schema lists (45 unless the operator
  raised `sync_wait_max_seconds`), and repeat. When you call it from a code
  cell, give that cell a `yield_time_ms` longer than the wait (for example
  `(wait_seconds + 90) * 1000`, since the server's own work after the wait has reached 30 s); if the cell still comes back pending, wait on
  it with the same long yield, never short ones. Never poll room files, receipts,
  transcripts or the CLI with shell or Python watchers, `sleep` loops or short
  repeated calls: every check is a full Astra model turn. Between waits, give
  at most a one-line update, and only when something changed. A `timeout`, `budget` or
  `interrupted` wait reason is not a stall. The wait is best-effort: it stops
  with `budget` instead of starting a reconciliation whose last measured
  iteration would overrun the requested wait, while the first iteration, lock
  acquisition or a slower later iteration can still exceed it. `settled` is
  true only when every owned request is terminal. Sync each turn to terminal
  before another send.
- For a progress update at a breakpoint or when the user asks, call
  `ao_room_progress` (read-only: the engineer's task list, Agent launches,
  served models, errors, last message) and format the checklist from it plus
  the last report; never read the native transcript yourself. Read
  `plan.steps[].execution` and `handoff_checks.warnings` for the launch
  evidence: a step's `latest: returned` with `task_updated_after_latest_result`
  false is a handback awaiting Fable's judgment, not a completed unit;
  `unreturned` means the turn ended without a handback; the warnings are
  hygiene signals, never a verdict, and a launch links to a unit only through
  its explicit `task=` reference. For where elapsed time
  went, call the read-only `ao_room_timing`; its gap kinds name saved evidence,
  never causes. Report the
  rate-limit window label, its used percent or `not reported`, and its reset
  time — the `ao_room_sync` result carries it, so no extra status call is
  needed; treat the reading as advisory, never as headroom.
- `current_summary` (in `ao_room_status` and `ao_room_progress`; additive,
  read-only) discloses the delivery ladder at this read: `engineering_line`
  names the latest request and the newest digest-checked capture (history,
  never an all-clear for a later turn), `ladder` gives one status per rung,
  and `relation` says how verified or accepted evidence relates to the
  captured baseline (`current`, `superseded_by_later_candidate`,
  `spec_revised_since`, `baseline_for_*_turn`, `unknown`, `none`).
  `inconsistencies` codes are sorted disclosures — `*_not_current` (stale),
  `engineering_turn_delivery_uncertain` (unknown) and the contradiction codes —
  never verdicts: `ao_room_verify` and `ao_room_accept` still decide. The
  `ao_room_open` and `ao_room_sync` results carry it too, so no extra status
  call is needed.
- `ao_room_progress.deliverables` (additive, read-only) folds the same task list
  into requirement labels, lineage and closure. Read `closure` for measured
  counts and deltas (never a percentage), `blockers`/`blockers_total` for named
  acceptance blockers, `conflicts`/`conflicts_total` for a dangling, cyclic or
  double-dispositioned `superseded_by`, and `unmapped`/`requirements[].units`
  for work with no parent requirement. `available: false` means the transcript
  was unavailable or no task-tool activity was observed yet (`limits.notes`
  says which), not that the work is empty. This is a progress
  reading, never a review substitute. The one-time `lifecycle_closure_v1`
  amendment that asks Fable to record this lineage reaches a retained engineer
  session only on its next engineer send (`spec_review`/`implementation`/
  `correction`), never through `ao_room_status` or `ao_room_progress` itself.
- Report usage as the attributable native subtotal from status, with delegates
  separate. Unknown is never zero, and it is not quota or billing.
- Keep room IDs, native IDs, paths and receipts private.

## 0. Session start or resume

`ao_release_check` once, before the first new model dispatch. Continue on any
outcome; only `up_to_date` counts as current. It also reports `claude_code`
staleness, `qualification_sources` drift (`bytes_differ` is informational) and
`qualification_draft`: `drafted` → tell the user the proposal (from → to, floor)
and the `action` adopt command, nothing switches by itself; `adopted` → report
the new revision; rooms still transition separately, between jobs.
Then `ao_room_list` (plus legacy
`room_list` if it is listed), `ao_room_status`, and `ao_room_sync` for active work.
Resume the recorded backend and state before anything new.
After a context compaction, or when resuming a room in a new thread, reload only
this card, then call the room's `ao_room_status` (view `compact`; `full` only when a Stop line needs history). Do not re-read `SKILL.md`:
Codex re-injects its own skill index, and this card carries every AO rule. Do
not open `ao.md` unless a **Stop** line or an entry under "Situations outside the
card" matches the status you see. Status
gives the phase, requests, holds, verification and acceptance, but it only names
the saved spec file and previews the latest reports: before acting on either,
read the saved spec and the full saved response of the latest report. Keep one Astra thread per
room: start a new thread when you move to a different room, never partway through
one. Before switching, check that the user's product decisions for the room you
are leaving are recorded in its saved spec; if one is not, tell the user first.
**Stop:** outcome other than `up_to_date` → [stable-release check](ao.md#stable-release-check).
Missing setup, URL or config → [setup and resume](ao.md#setup-and-resume).
Provider limit, truncated output or a paused room → [efficient continuation](../../../docs/guides/efficient-continuation.md).

## 1. Open, prepare, bind

`ao_room_open` with the project path, a stable feature name, the AO project ID,
the user's existing `authorization`, and `delegate_provider` from the recorded
setup (`none` only when explicitly intended). Install the scoped postCreate hook,
create the engineer, and restore the prior project configuration. Create the
reviewer outside that hook window. `ao_room_prepare` is idempotent for the exact
worktree. Bind the engineer (the room's selector, `max`) and a separate Codex
reviewer (the requested Astra model, `max`) with `ao_room_bind`.
**Stop:** any preparation or routing refusal (`routing-error-*.json`) →
[native delegation routing](ao.md#native-delegation-routing). Never launch a paid
turn after a failed preparation.

## 2. Spec and exact-spec review

Ground the spec in current behavior, and prepare evidence so Fable doesn't
repeat discovery. `ao_room_spec_put` takes the exact content, a positive
`revision`, explicit Astra `approval`, and nonempty argv `gates`; it is immutable. Gates are
trusted project commands: never put model calls or publication in them.
For a source-qualified family, run `ao_room_engineer_source_register` before
the first engineer response. Then `ao_room_send` role `engineer`, purpose
`spec_review`, and sync to terminal. `BLOCKER:` findings prevent agreement.
Dispose of each finding with evidence; a behavior change needs a newer revision.
Only completed reviews that did not accept consume the 3-review debate budget;
accepted reviews do not, and failed or uncertain dispatches count only toward
the hard ceiling of 5 spec-review dispatches, with no automatic renewal. Room
status reports both counters under `spec_review_budget`; its
`ordinary_review_capacity` flag reports budget capacity only — semantic holds,
pending format recovery and other send gates can still refuse a review.
**Stop:** debate budget or ceiling exhausted → bring the product tradeoff to the
user; an extension needs [one-charter review extension](../../../docs/guides/one-charter-review-extension.md)
(a room with zero acceptances and a completed `scope_change` report instead uses
[pre-acceptance review extension](../../../docs/guides/pre-acceptance-review-extension.md);
both share the room's one grant).
Prose around the final JSON → [formatting recovery](ao.md#completed-response-formatting-recovery).
Completed prose-only verdict with no usable JSON →
[strict-format re-ask](../../../docs/guides/spec-verdict-format-recovery.md):
audit → grant → send → compare → commit/close, once per source review.
Budget-neutral with no human grant; a native format-only response and
Astra's comparison of both complete texts; it never renews ordinary review limits.
A completed extension review that retained a negative or noncanonical-negative verdict
on a corrected charter can instead continue through
[one authorized exact-spec re-review](../../../docs/guides/spec-rereview.md) —
the room's one-ever named re-review after human approval, never a renewal or refund.
A completed result Astra cannot affirm closes through
`ao_room_spec_verdict_recovery_close`; a failed turn settles through the ordinary
outcome audit and resume.

## 3. Handoff and implementation

Prepare each authorized implementation assignment with the [implementation handoff guide](implementation-handoff.md). Apply it locally when composing the instruction, including the first new assignment after a resume.

`ao_room_handoff` with the bound engineer worktree. Send purpose `implementation`
once for that handoff. The message is only the actual instruction; never repeat
the spec, policy, gates or summaries. Sync to terminal. The final report needs
`outcome`, `implementation_complete`, `changes`, `tests_reported`,
`review_findings`, `remaining_gaps`, `backlog`, `routing_log` and the exact
spec, baseline and SHA fields. Read full receipts, not previews. In status,
inspect `review_followups`, `enhancement_proposals`, `operator_requests` and
`engineering_capture` (the latest engineering request's read-only capture status);
`findings` projects the engineer's provenance tokens read-only — read
`required_open` and `preexisting_required_open` as required work (a preexisting
defect that blocks the approved behavior is required, not cleanup), and the
projection grants nothing. An entry explicitly tagged `scope=required
disposition=open` blocks verification and acceptance with a refusal naming the
entry. Pending operator requests block acceptance: do only
the authorized execution, return the evidence, then get Fable's next judgment.
For a malformed handback, the operator (or a qualified worker) can run the
read-only, offline `ao_report_validate` tool for field-level syntax/shape
diagnostics before starting the correction loop below, and Fable reads the
result; the engineer's own guard is unchanged and admits no shell, CLI or MCP
execution. It never replaces capture, verification or independent acceptance.
**Stop:** `scope_change` → a revised, agreed spec first: register the exact next
charter revision and reach Fable's renewed exact-spec agreement on it before any
new handoff or implementation. With the room's debate budget already exhausted
and zero independent acceptances, the user may instead authorize the
[pre-acceptance review extension](../../../docs/guides/pre-acceptance-review-extension.md)
for that exact proposal, which grants exactly one additional exact-spec review
of the registered revision; that additional review's own agreement **is** the
renewed agreement, never a substitute for it or for implementation authority.
Enhancement proposals →
[enhancement issue handoff](../../../docs/guides/workflow.md#enhancement-issue-handoff).
Delegate ledger or routing refusal → [usage, context and delegates](ao.md#usage-context-and-delegates).

## 4. Correction

For a substantive correction, use the [same handoff guide](implementation-handoff.md) to identify the affected behavior and the proof needed from the engineer.

For a confirmed completed turn only, send purpose `correction`. The message is
exactly the new instruction, or `Continue.` when there is nothing else. The
previous receipt is preserved. Commit before the final engineering response is
captured; later changes to HEAD, index or files need another correction.
**Stop:** unknown delivery, or a mis-attributed partial report → [normal workflow step 7](ao.md#normal-fable-workflow).

## 5. Verify

`ao_room_verify` on the unchanged captured candidate. The default per-gate
timeout is 120 s (maximum 7200); pass a larger `timeout_seconds` when the known
suite needs it. Drift or a failed gate means no checkpoint. Committing afterwards
needs fresh verification.
**Stop:** a verifier crash left a running record → [verify and accept](ao.md#verify-and-accept).
Do not erase it or relaunch.

## 6. Independent acceptance

`ao_room_send` role `reviewer`, purpose `acceptance_review`, with a focused
request; sync to terminal. Read Fable's routing report against the actual ledger
facts. On `rejected`, investigate, correct, reverify and send a new review.
`review_decision` on each reviewer status row shows the saved verdict and whether
it was accepted.
`ao_room_accept` with that review's `request_id`. There are 3
acceptance-review requests per room.
**Stop:** allowance exhausted → [acceptance-review continuation](../../../docs/guides/acceptance-review-continuation.md),
which needs the user's actual authorization. An unused reviewer fails to resume →
[reviewer recovery](ao.md#recovery-of-a-reviewer-that-has-never-been-used).

## 7. Integrate and report

Acceptance does not merge or publish. Continue authorized integration with normal
Git tools, and check that the integrated bytes are the reviewed bytes. The final
update keeps these separate: agreed spec, implemented code, passed gates, Astra
acceptance, and remaining blockers.

## Situations outside the card

- Engineer model change → [engineering model selection and transition](ao.md#engineering-model-selection-and-transition).
- `model_mismatch` hold → record the continuation with `ao_room_outcome_resume`, pin the exact model
  by transition, then send the reserved successor.
- Provider amendment → [provider transition](../../../docs/operations/provider-transition.md).
- `astra_led` exception or pilot rooms → [explicit Astra exception](ao.md#explicit-astra-exception-and-historical-pilot-rooms).
- Uncertain, failed or recovered turns → the second paragraph of
  [explicit Astra exception](ao.md#explicit-astra-exception-and-historical-pilot-rooms).
  Diagnose them without resending.
- Quota stop, semantic hold, or an instruction staged while paused →
  [efficient continuation](../../../docs/guides/efficient-continuation.md).
- Consumed charter extension whose additional review completed negative or noncanonical-negative,
  with a corrected registered revision and human approval →
  [one authorized exact-spec re-review](../../../docs/guides/spec-rereview.md).
- Standing policy `follow_newest_qualified_family_member` → set or revoke it with
  `ao_room_engineer_model_policy` (the user's recorded decision, same family only);
  each later `ao_room_send` reports `standing_policy` (`transitioned`, `deferred`
  with a reason, or `no_change`) — a deferral never blocks the send.
- Controller defect blocks a room's supported path → [controller-maintenance lane](../../../docs/guides/controller-maintenance-lane.md)
