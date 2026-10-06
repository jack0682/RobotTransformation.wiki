# Repository migration

The selected target is [jack0682/RobotTransformation](https://github.com/jack0682/RobotTransformation) for current product development, with [rx_docs](https://github.com/jack0682/rx_docs) retained and reorganized for evidence and historical material. This page describes the approved direction and gate definitions. The current verified execution checkpoint is recorded below; cutover has not completed.

## Verified execution checkpoint — 2026-10-07

M0 preservation, M1 signed bootstrap/governance and M2 byte-identical import have passed their bounded technical checks. [Issue #1](https://github.com/jack0682/RobotTransformation/issues/1) records the preservation scope and limits. It remains open with Acceptance Pending; agent verification is not maintainer acceptance.

The import [PR #3](https://github.com/jack0682/RobotTransformation/pull/3) merged as `4415ec17485ebc128b9339dfe8c6c8b4ff826a0c`. Its 1,718 imported source leaves preserve the frozen source blobs and modes. The M2 checks establish source fidelity, SDK parity and static identities, not compiled/runtime qualification. Full M3 product validation is now being connected on isolated Linux runners.

The execution request covers the saved plan through its bounded M8 improvements. T1 and T2 remain distinct milestones. Original CP2 acceptance is unchanged, and neither legacy repository has been archived by these first stages.

## History and source policy

The new repository starts a **new signed history**: a signed bootstrap followed by signed snapshot import of approved source revisions. Old commit objects are not rewritten or presented as newly signed commits.

The existing [rx-platform](https://github.com/jack0682/rx-platform) and [rx-solutions](https://github.com/jack0682/rx-solutions) repositories preserve their original history, tags, signatures, PRs, and URLs. Verified preservation bundles provide an additional recovery copy. Unmerged branches, uncommitted changes, and local evidence are inventoried separately; they are not silently promoted into the imported product baseline.

The new repository has no inherited historical DCO exceptions. Historical incident ledgers remain provenance records for the repositories to which they apply. The new signed history follows its own contribution checks.

## Sequence

| Step | Planned result | Stop condition |
|---|---|---|
| **M0** | Preservation inventory and recovery checks before changes. | Missing source/WIP/evidence, unresolved identity, or an unverified backup. |
| **M1** | Signed repository bootstrap and initial governance. | Missing signature/signoff, incorrect ownership, or unreviewed public settings. |
| **M2** | Approved source snapshot import with component provenance. | Unexpected file, mode, content, license, or dependency difference. |
| **M3** | Required CI and root orchestration operate on imported component subtrees. | A former integrity gate is absent, weaker, or reports success after a required child failed. |
| **M4** | Current docs and contracts have one declared owner; links and compatibility material are reconciled. | Broken historical meaning, silently changed frozen bytes, or unresolved canonical ownership. |
| **M5** | SDK artifacts and isolated consumer verification are available for the declared release scope. | Consumer requires unpublished source, artifact provenance is incomplete, or compatibility is unverified. |
| **M6 / T1** | Accepted product-development cutover, followed by old P/S repository archive. | WIP is unpreserved, required release/acceptance is missing, or existing links fail preservation checks. |
| **M7 / T2** | Separately reviewed internal layout transition. | Unaccounted identity changes or unsupported reuse of old reviews/qualification. |

M8 boundary improvements are later work. They are not a hidden prerequisite for importing the existing implementation.

## Preserve the first imported layout

The initial import preserves each component's internal relative layout, Cargo workspaces and lockfiles, SDK inventory, and runtime state formats. A single Git root does not require a single Cargo workspace, a single runtime process, or a single release binary.

Root CI must explicitly select component working directories, cache paths, source contexts, and SDK comparison inputs. Source export records **repository + commit + component path + tree identity + file inventory**. The exporter selects its component tree explicitly so packaging does not depend on the caller's working-directory assumptions.

Internal layout changes and SDK source-copy removal follow separate gates. Source-based identities can include file paths, Cargo metadata, SDK inventory, and compiler/validator source text. A move with unchanged operational intent can still change an artifact identity and require fresh review or qualification. See [Architecture map](Architecture-Map).

## Documents, links, and the compatibility projection

Current canonical product documentation will move into the new source repository through M4. Historical documents and evidence stay in rx_docs. Until M4 passes, follow the pinned documents linked from [Home](Home).

Ordinary current-document links are corrected to their new owners. Historical references retain their original repository, commit, path, and meaning. Frozen hash-bound documents are not casually edited to repair relative navigation.

M4 includes a narrow immutable compatibility projection: **two JSON files totaling 2,852 bytes**, retained only to keep the identified hash-bound relative references resolvable. Its exact paths and hashes must be recorded and checked in the migration manifest. This is a fixed historical projection, not a second writable evidence store. It must not grow into a general copy of rx_docs references.

## CP2 and rollback

The preserved CP2 environment remains separate from migration builds and installations. Repository work does not authorize restarting it, replacing binaries, releasing held resources, retrying uncertain work, or changing request identity to obtain a passing result.

Before T1, the old product repositories remain the existing source baseline. If a migration gate fails, stop at that gate and repair or revert the new migration change. After T1, undoing a source change remains a reviewed source operation; it does not automatically roll back runtime data or qualification. Old binaries, packages, and identity records remain available for interpreting their historical evidence.

P/S archive is the final T1 action after the accepted cutover. Archiving preserves the repositories and their URLs; deletion, history rewrite, and renaming are outside this plan.
