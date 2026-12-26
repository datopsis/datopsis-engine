# Decisions

Dated owner decisions are binding. Change a decision through a new dated row
that explicitly supersedes it; retain history. Sensitive details stay private.
Implementation and cutover require evidence and owner approval, not this record.

## Decided

| Date | ID | Decision | Source |
| --- | --- | --- | --- |
| 2026-12-20/24 | ARCH 1 | Product supports self-hosted and managed operation; self-hosted FIRST, designed to run later as managed. | [Target architecture row](https://github.com/datopsis/lakehouse-integration/blob/76d6a5494618438e72e81eabc061c0c8faba2ba2/docs/DECISIONS.md#decided) |
| 2026-12-20/24 | ARCH 2 | End state is our own Rust service on Apache DataFusion with authorization built in. Remove Trino after qualified cutover. | [Target architecture row](https://github.com/datopsis/lakehouse-integration/blob/76d6a5494618438e72e81eabc061c0c8faba2ba2/docs/DECISIONS.md#decided) |
| 2026-12-26 | ARCH 3 | Authorization service is named **datopsis-authz**, with Cedar, catalog gateway and token broker. Engine and authorization service remain separate repositories. This naming correction supersedes the earlier rename direction in the historical platform row. | Owner correction relayed by coordinator in this task, 2026-12-26; [historical target architecture row](https://github.com/datopsis/lakehouse-integration/blob/76d6a5494618438e72e81eabc061c0c8faba2ba2/docs/DECISIONS.md#decided) |
| 2026-12-20/24 | ARCH 4 | Own Iceberg REST catalog LATER, replacing Lakekeeper and adding OpenLineage features; until then Lakekeeper behind the datopsis-authz gateway. | [Target architecture row](https://github.com/datopsis/lakehouse-integration/blob/76d6a5494618438e72e81eabc061c0c8faba2ba2/docs/DECISIONS.md#decided) |
| 2026-12-20/24 | ARCH 5 | Keep SeaweedFS. Data access uses table-scoped STS vended credentials; remote signing is unsafe for SeaweedFS isolation. | [Target architecture and Phase D rows](https://github.com/datopsis/lakehouse-integration/blob/76d6a5494618438e72e81eabc061c0c8faba2ba2/docs/DECISIONS.md#decided) |
| 2026-12-20 | G1/G2 | Governed reads remain Trino-only until another engine enforces them. Configurable classification with an admin floor; owners may only tighten. Untagged defaults blocked/pending; admin-open is explicit, logged and warns at startup. | [Governance decisions 1–2 row](https://github.com/datopsis/lakehouse-integration/blob/76d6a5494618438e72e81eabc061c0c8faba2ba2/docs/DECISIONS.md#decided) |
| 2026-12-20 | Recovery | Replacement engines must recover automatically after IdP outages, without restart; exact reads and revoked-user denial are J2 exit criteria. | [Trino IdP outage recovery row](https://github.com/datopsis/lakehouse-integration/blob/76d6a5494618438e72e81eabc061c0c8faba2ba2/docs/DECISIONS.md#decided), [J2](https://github.com/datopsis/lakehouse-integration/blob/76d6a5494618438e72e81eabc061c0c8faba2ba2/docs/JAVA-REMOVAL-ROADMAP.md#j2--close-the-security-write-and-federation-gaps) |
| 2026-12-14 | PQ | Mandatory crypto agility, named profiles, startup validation and actual negotiated-algorithm tests; default hybrid X25519MLKEM768 preference and TLS 1.3 only; optional CNSA 2.0 later. | [PQ target, crypto agility and TLS version rows](https://github.com/datopsis/lakehouse-integration/blob/76d6a5494618438e72e81eabc061c0c8faba2ba2/docs/DECISIONS.md#decided) |
| 2026-12-26 | Delivery | Native amd64/arm64 qualification and hardened rootless UBI delivery later; blocking OS fixes installable from UBI and RustSec our-fixable gates; yanked shipped crates never ship. No implementation in this docs task. | Owner task; [RustSec gate split row, 2026-12-14](https://github.com/datopsis/lakehouse-integration/blob/76d6a5494618438e72e81eabc061c0c8faba2ba2/docs/DECISIONS.md#decided) |
| 2026-12-26 | Repository setup | Use the approved unmerged setup template and attribution hooks/check at immutable SHAs, preserving the blanket attribution ban. Two PRs target protected main; coordinator reviews and owner merges. | [Template ccb8511c163ca871cca64c3ee313227a20e9cb9a](https://github.com/datopsis/storage-evaluation/tree/ccb8511c163ca871cca64c3ee313227a20e9cb9a), [hooks 9274f502642a5b31e9e845b9ac494f1efe2200d6](https://github.com/datopsis/datopsis-authz/tree/9274f502642a5b31e9e845b9ac494f1efe2200d6); coordinator authorization in this task |

## Pending

Final name, protocol, authorization integration, federation, required writes,
tenant boundary, resource/recovery limits and spike budget need owner decisions.
The separate plan PR numbers these questions and gives recommendations.
