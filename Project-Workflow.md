# Project workflow

Use **RobotTransformation — Delivery** to track a concrete result, its dependencies, verification, and any required maintainer acceptance. The issue holds the work record; the project provides its current delivery state.

## Item contents

Each actionable issue states the problem, bounded scope, expected output, dependencies, completion checks, and preservation constraints. Record the current source revision and link any relevant historical evidence. Add an assignee when work starts. A dependency is resolved by its stated result, not just by closing its issue.

By Ready, a work item has exactly one type label, one or two area labels, a priority, and an acceptance value. Pull requests meet the same label rules before review. Migration work also has one milestone. Use [Milestones and labels](Milestones-and-Labels) for the vocabulary.

## Status

| Status | Meaning and transition condition |
|---|---|
| **Backlog** | Recorded work that has not met the entry conditions for execution. |
| **Ready** | Scope, dependencies, owner, and completion checks are clear; required inputs are available. |
| **In progress** | An assigned contributor is actively producing the scoped output. |
| **Review** | A concrete output and its verification record are available for review. Acceptance may still be pending. |
| **Blocked** | A named dependency, failure, or decision prevents the next required action. Record the unblock condition and owner. |
| **Done** | The scoped output is delivered, required checks pass, and any required acceptance is recorded as Accepted. |

A failed check returns work to In progress when the assignee can fix it, or Blocked when an external dependency or decision is required. Rejected acceptance does not become Done. Reopen a Done item if new evidence invalidates its completion claim, retaining its earlier result and reason for reopening.

New items start as **Backlog / P2 / Pending**. Triage may adjust priority and may set Not required only after documenting why no separate acceptance checkpoint applies.

## Acceptance field

| Value | Use |
|---|---|
| **Not required** | No separate maintainer acceptance checkpoint applies to this task. Ordinary review and verification still apply. |
| **Pending** | A required acceptance decision has not been made. |
| **Accepted** | The authorized maintainer explicitly accepted the named output and scope; link that decision. |
| **Rejected** | The maintainer did not accept the submitted output. Preserve the rejection and its evidence. |

Use `gate:acceptance` when this separate checkpoint applies and retain the label after the decision for traceability. If the checkpoint is removed, record the rationale and update both the label and Acceptance field. Acceptance and Status are different fields: completing a build or merging a PR does not automatically change Acceptance. An agent's precheck cannot accept a task on the maintainer's behalf. Do not automatically mark Accepted or Done when a PR merges, CI passes, or an issue closes. Acceptance applies to its named revision or artifact; a new identity does not inherit an earlier acceptance, and an earlier rejection remains recorded.

## Source contribution path

After the signed bootstrap and snapshot-import gates establish the repository baseline, product changes use the repository's GitFlow and checked PR route. New commits retain truthful author DCO signoffs and verified signatures. Required source-repository checks apply to the exact proposed head. Release or cutover work additionally meets its issue's explicit gates.

Before closing an issue, link the delivered commit or artifact, summarize checks actually run and their environment, identify unverified scope, and record required acceptance. A planning issue can be Done when its approved planning output is delivered; this does not mark the implementation it describes as complete.

GitHub Wiki is a separate repository. A wiki commit does not satisfy the source repository's PR, DCO, signature, CI, release, or acceptance checks. Wiki changes may improve guidance but cannot revise product contracts or certify implementation.

## Project views

| View | Purpose |
|---|---|
| **Delivery board** | Work grouped by Status, with Priority, Acceptance, assignee, labels, and milestone visible. |
| **Migration table** | MIG-0 through MIG-5 work grouped by milestone to inspect dependencies. |
| **Acceptance queue** | Items whose Acceptance is Pending or Rejected. |
| **Backlog** | Backlog items for priority and scope triage. |

Views present the same items. Do not create duplicate issues to represent another view. Automatic acceptance and automatic project archival are disabled initially.

## Daily use

1. Select Ready work whose dependencies are satisfied.
2. Set In progress and keep edits inside the issue's scope.
3. Attach the reviewable output and measured verification; move to Review.
4. Resolve review findings and obtain acceptance when required.
5. Move to Done only when the issue's own completion conditions are met.

Preserve incomplete, failed, and rejected attempts. Do not manufacture a passing result by replacing a held operation or changing the accepted scope without recording the decision.
