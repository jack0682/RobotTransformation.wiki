# RobotTransformation

RobotTransformation is the product monorepo being established for RX: a vendor-neutral platform connecting heterogeneous robots, equipment, and services through common task, authority, state, result, and recovery contracts.

**Current scope: migration execution, with M0–M2 technical checks passed and M3 full product CI in progress.** The signed bootstrap and bounded source import are delivered in [PR #2](https://github.com/jack0682/RobotTransformation/pull/2) and [PR #3](https://github.com/jack0682/RobotTransformation/pull/3). Canonical documentation transfer, release validation, cutover, layout and planned module-boundary work have further gates. Publishing this wiki does not complete those gates or establish physical operating readiness.

[Open the delivery project](https://github.com/users/jack0682/projects/10) · [Milestones](https://github.com/jack0682/RobotTransformation/milestones) · [Labels](https://github.com/jack0682/RobotTransformation/labels)

## Start here

| Guide | Purpose |
|---|---|
| [Project workflow](Project-Workflow) | How work enters and moves through **RobotTransformation — Delivery** |
| [Milestones and labels](Milestones-and-Labels) | Migration sequence, priorities, and issue classification |
| [Repository migration](Repository-Migration) | Snapshot import, preserved history, staged cutover, and rollback boundaries |
| [Evidence and acceptance](Evidence-and-Acceptance) | What a result supports and who may accept it |
| [Architecture map](Architecture-Map) | Core responsibilities, internal dependencies, and SDK surfaces |

## Sources of authority

The [RobotTransformation repository](https://github.com/jack0682/RobotTransformation) will own current product source, current documentation, contracts, and release definitions after their migration gates pass. Those future files are not linked here before they exist.

The [rx_docs repository](https://github.com/jack0682/rx_docs) remains the evidence and historical-document repository. During migration, its pinned documents remain the source for the current product direction:

- [Product definition](https://github.com/jack0682/rx_docs/blob/4384ed49e384c53e645f71757ce597292b928eb6/docs/01_product_definition.md)
- [Framework master plan](https://github.com/jack0682/rx_docs/blob/4384ed49e384c53e645f71757ce597292b928eb6/docs/42_framework_master_plan.md)
- [Core charter](https://github.com/jack0682/rx_docs/blob/4384ed49e384c53e645f71757ce597292b928eb6/docs/43_core_charter.md)

This wiki is a navigation and working-policy guide. It is not the normative contract source, a substitute for accepted evidence, or an alternate implementation-status ledger. Issues and the delivery project link to the controlling source and evidence for each item.

## Preserved CP2 boundary

The earlier F2′ CP2 precheck and the later rejected acceptance run are different records. The later diagnosis records **CP2 NOT ACCEPTED, CP3 NOT STARTED**, with the original uncertain operation and resource hold preserved. Its source is an unmerged documentation WIP commit; it is not the merged develop baseline. The migration proceeds in parallel without changing that preserved environment. See [Evidence and acceptance](Evidence-and-Acceptance) for the two immutable records and their scope.

## Tracking policy

These pages define the initial **tracking policy v1**. They apply to issue and project organization. Changes to product semantics still require the product contract and review process; a wiki edit cannot approve such a change.
