# RobotTransformation

RobotTransformation is the product monorepo being established for RX: a vendor-neutral platform connecting heterogeneous robots, equipment, and services through common task, authority, state, result, and recovery contracts.

**Current scope: M0–M4 technical gates passed; M5 SDK/distribution verification remains open.** [PR #4](https://github.com/jack0682/RobotTransformation/pull/4) established the full product CI union, and [PR #5](https://github.com/jack0682/RobotTransformation/pull/5) established canonical documentation and contract locations. Release, cutover, physical layout and bounded module changes remain separate gates. `main` is still the source-free bootstrap; the validated integration source is on `develop`. No physical operating readiness or CP2 acceptance is implied.

The latest verified contribution is `116707c80ad9783d9a69f8f2963ef58fcdc7b889` in [PR #6](https://github.com/jack0682/RobotTransformation/pull/6). Its required CI and DCO passed. A separate advisory run exercised two simulation tests successfully, but did not reproduce or resolve the earlier NativeUnknown failure. M5 artifact production and consumers remain separate requirements. See [Repository migration](Repository-Migration) for exact run references and limits.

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

Current product documentation and semantic contracts are owned by [RobotTransformation](https://github.com/jack0682/RobotTransformation/tree/develop). The [current documentation index](https://github.com/jack0682/RobotTransformation/blob/develop/docs/README.md) is a navigation link. The following fixed M4 checkpoint identifies the verified source:

- [Product definition](https://github.com/jack0682/RobotTransformation/blob/6950d1e35f2b729c5d55877d74127fea529cf95c/docs/01_product_definition.md)
- [Framework master plan](https://github.com/jack0682/RobotTransformation/blob/6950d1e35f2b729c5d55877d74127fea529cf95c/docs/42_framework_master_plan.md)
- [Core charter](https://github.com/jack0682/RobotTransformation/blob/6950d1e35f2b729c5d55877d74127fea529cf95c/docs/43_core_charter.md)
- [Canonical contracts](https://github.com/jack0682/RobotTransformation/blob/6950d1e35f2b729c5d55877d74127fea529cf95c/contracts/README.md)

[rx_docs](https://github.com/jack0682/rx_docs) owns evidence and historical documents under its [evidence charter](https://github.com/jack0682/rx_docs/blob/c436caaad4ef87b00d572c96e1efdc5ec90108cd/references/EVIDENCE_CHARTER.md). Original document paths, commits, tags, signatures and evidence remain preserved.

This wiki is a navigation and working-policy guide. It is not the normative contract source, a substitute for accepted evidence, or an alternate implementation-status ledger. Issues and the delivery project link to the controlling source and evidence for each item.

## Preserved CP2 boundary

The earlier F2′ CP2 precheck and the later rejected acceptance run are different records. The later diagnosis records **CP2 NOT ACCEPTED, CP3 NOT STARTED**, with the original uncertain operation and resource hold preserved. Its original three documentation commits were published unchanged through [rx_docs #118](https://github.com/jack0682/rx_docs/pull/118). Publication did not accept or settle the Run. The migration proceeds in parallel without changing that preserved environment. See [Evidence and acceptance](Evidence-and-Acceptance) for the two immutable records and their scope.

## Tracking policy

These pages define the initial **tracking policy v1**. They apply to issue and project organization. Changes to product semantics still require the product contract and review process; a wiki edit cannot approve such a change.
