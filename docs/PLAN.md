# Engine plan

Draft for coordinator review and owner decisions, 2026-12-26. Documentation only;
no dependency adoption, implementation, deployment, release or cutover is approved.
`datopsis-engine` is a working name. Apache-2.0; separate repository from datopsis-authz.

## 1. Binding direction and evidence

The owner's 2026-12-20/24 [target architecture decisions](https://github.com/datopsis/lakehouse-integration/blob/76d6a5494618438e72e81eabc061c0c8faba2ba2/docs/DECISIONS.md#decided)
select self-hosted first, a later managed service, our own Rust/DataFusion engine,
Trino removal after qualified cutover, a separate authorization service, a later
own Iceberg REST catalog with OpenLineage, and continued SeaweedFS storage.
Owner correction relayed by the coordinator on 2026-12-26: the authorization
service keeps the name `datopsis-authz`; this supersedes the naming direction
in the linked historical decisions.
Lakekeeper and the datopsis-authz catalog gateway remain until catalog replacement.

Read alongside the [Java-removal roadmap](https://github.com/datopsis/lakehouse-integration/blob/76d6a5494618438e72e81eabc061c0c8faba2ba2/docs/JAVA-REMOVAL-ROADMAP.md),
[integration roadmap](https://github.com/datopsis/lakehouse-integration/blob/76d6a5494618438e72e81eabc061c0c8faba2ba2/docs/ROADMAP.md),
[authorization plan](https://github.com/datopsis/lakehouse-integration/blob/76d6a5494618438e72e81eabc061c0c8faba2ba2/docs/AUTHZ-PLATFORM-PLAN.md),
[Phase D plan](https://github.com/datopsis/lakehouse-integration/blob/76d6a5494618438e72e81eabc061c0c8faba2ba2/docs/PHASE-D-PLAN.md)
and [PQ plan](https://github.com/datopsis/lakehouse-integration/blob/76d6a5494618438e72e81eabc061c0c8faba2ba2/docs/PQ-PLAN.md).
Those documents define requirements and historical evidence, not qualification of
this unimplemented service. Sources and version metadata were read on 2026-12-26.

## 2. Scope and what replaces Trino

Build a service around DataFusion, not a new SQL optimizer or policy language.
The first proposed workload is authenticated, read-only Iceberg analytics in one
warehouse, one tenant per deployment, bounded single-node execution. The service
boundary must permit later managed operation without embedding operator secrets
in client configuration. Operational automation and managed billing are later.

J0 must inventory every actual Trino consumer, query, connector, maintenance job
and client. A replacement means every required workload has exact-result and
security parity, an approved client migration and measured operational limits,
or an explicit owner decision retiring it. An empty inventory is BLOCKED.
It does not mean accepting every historical Trino SQL statement.

Proposed SQL evaluation surface: SELECT, projection, predicates, joins, grouping,
aggregates, CTEs, subqueries, windows, ordering/limits, null semantics, decimal,
timestamp/time-zone and nested types. Inventory identifiers, casts, functions,
errors and parameter binding. Compare multisets unless ordering is required;
compare ordered results where it is. Reject unsupported constructs explicitly.
Snapshot/time-travel, schema evolution and views need separately qualified rules.

Writes, MERGE/UPDATE/DELETE, compaction, snapshot expiry and orphan cleanup enter
later only if required by the inventory. Maintain a capability ledger with each
operation marked supported, blocked or owner-retired. Passing SELECT alone cannot
replace Trino's Iceberg mutations and maintenance. Migration preserves T11/T12
assertions where applicable, including physical deletion and field identity.

Recommend no federation in the first MVP. Required cross-source workloads block
Trino removal until implemented or explicitly retired; inventory PostgreSQL and
other connectors, pushdown semantics and cross-source consistency separately.
Distributed execution, a Trino HTTP/JDBC compatibility server, arbitrary UDFs,
external files/URLs and user-installed extensions are outside the first slice.
No storage replacement, catalog replacement, new policy engine or Java-free
organization claim belongs to this engine MVP.

## 3. Architecture to evaluate

![Proposed engine and trust boundaries](diagrams/engine-target.svg)

The SVG is a proposed target, not an as-built claim. Follow-up required before
architecture implementation: copy and reconcile it in
`lakehouse-integration/docs/diagrams/` through a separate docs PR. This task does
not modify that repository.

### Libraries: evaluate exact versions, adopt none here

Start a compatibility spike with `datafusion = 54.2.0`, `iceberg = 0.11.0`,
`iceberg-datafusion = 0.11.0` and `iceberg-catalog-rest = 0.11.0`.
The published [adapter dependency metadata](https://crates.io/api/v1/crates/iceberg-datafusion/0.11.0/dependencies)
requires DataFusion `^54` and iceberg `^0.11.0`; the REST crate also requires
iceberg `^0.11.0`. These exact candidates are evaluation inputs, not Cargo files,
lockfiles, security approval or proof of compatible Arrow types/features.

Separately evaluate [DataFusion 56.0.0](https://docs.rs/datafusion/56.0.0/datafusion/)
against the released adapter boundary. Do not claim it combines with the above
adapter: its major version is outside `^54`. Prefer a compatible released
adapter; do not silently fork, patch or introduce two DataFusion type universes.
Record resolver outcome, Arrow/Parquet duplication, MSRV/toolchain, selected
features, licence and vulnerability gates on both native CPUs before adoption.
The [iceberg-rust project](https://github.com/apache/iceberg-rust) supplies Iceberg
libraries; catalog support alone does not prove deletes, writes or maintenance.

### Transport and identity

Evaluate Flight SQL for Arrow streaming and typed results, Postgres wire for
existing BI/client reach, and a small HTTP API for submission/status/cancellation.
Recommend Flight SQL first with a bounded HTTP operational API; owner chooses
after testing actual clients. Postgres wire adds transaction, type/OID, prepared
statement and error compatibility work. Flight SQL does not supply Trino or
Spark Connect compatibility. Do not promise all three SQL protocols in the MVP.

Every enabled front end shares the same authenticated session and planning path.
Validate OIDC issuer, audience, key use and configured algorithms; resolve live
grants and groups through datopsis-authz. Bind query handles, prepared statements, result
streams and cancellation to tenant and principal. Expired/revoked identities
cannot resume results through another API. No direct executor listener is public.
datopsis-authz's token broker refreshes outbound OIDC bearer tokens where needed; it does
not issue STS sessions. Keep machine identity distinct from end-user authority.

### Authorization inside execution

Two options: embed Cedar with versioned policy/entity delivery, or call datopsis-authz's
remote decision API and enforce its typed obligations locally. Recommend the
remote API initially: datopsis-authz remains authoritative for live groups, grants,
classification and durable decisions. Reuse the OPA integration's semantics and
tests, not an assumption that its Trino JSON expressions are portable SQL.
Define a versioned native contract for stable resource IDs, principal/tenant,
operation, policy revision, filters, masks, expiry and decision correlation.
Embedding Cedar later needs equivalent entity freshness, revocation and audit;
it must not become a second independently administered policy source.

Resolve resources before authorization. Convert typed, validated obligations into
logical-plan nodes before optimization; preserve them through rewrites, pushdown
and physical planning. Filter rows before aggregation/join exposure. Apply masks
with explicitly tested predicate, ordering and aggregation semantics. Validate
physical scans against authorized UUIDs, snapshots and columns; reject unknown
or unsupported obligations. Do not concatenate policy-supplied SQL strings.

Test aliases, joins, CTEs, correlated subqueries, views/definer context, prepared
plans, metadata, EXPLAIN/statistics, time travel and optimizer rewrites. Bind cached
plans/results to tenant, principal, policy/entity revision and resource identity;
invalidate or reauthorize on reuse. Disable arbitrary S3 paths, URLs, alternate
catalogs, file functions, extension loading and client credential/config access.
Optimizer success is never sufficient evidence of enforcement.

G1 remains binding: governed reads stay Trino-only until the replacement passes
all enforcement/bypass tests. G2: configurable tags in datopsis-authz's store, admin floor,
owners may only tighten; untagged defaults blocked/pending. Explicit admin-open
is logged and warns at startup. Restrict-first transitions remain
pending → draining → effective; do not declare effective while old direct
credentials can bypass the restriction.

### Catalog and storage

Engine → datopsis-authz catalog gateway → private Lakekeeper Iceberg REST. The gateway
is the credential choke point; clients cannot reach Lakekeeper directly. Use
stable table UUID/location bindings and the gateway's response validation on all
routes, including create/register and refresh. No gateway management credential.
A later own REST catalog replaces this hop without bypassing authorization;
OpenLineage features are catalog follow-up scope.

Engine → SeaweedFS S3 uses only table-scoped, operation-scoped STS credentials.
No static-key fallback in environment, shared files, provider chain or configuration.
Remote signing is unsafe for SeaweedFS table isolation and remains disabled.
Bind caches to principal/client, tenant, table, scope and session expiry. A trusted
enforcing-engine identity may receive protected-table credentials only after
qualification and private deployment isolation; a caller header is insufficient.
Never return those credentials to SQL users or direct-reading clients.

Preserve the Phase D lifecycle: 900-second sessions, refresh at 600 seconds,
reauthorization on refresh, bounded retries/jitter, expiry refusal and no secret
logging. Grant/group removal refuses fresh issuance within 5 seconds; permanent
C4's 30-second bound also remains. With verified clock lag <=5 seconds, the
accepted residual storage bound is <=910 seconds. Already admitted streams,
cached bytes and copied data are outside that erasure promise. Denied/failed
refresh cannot extend a session or revive cached broad keys. Test retained tables,
long reads and concurrent refresh across expiry, not just catalog load success.

### Operations and tenant boundary

Record allow/deny and query lifecycle with principal, tenant, resource UUIDs,
policy revision, operation, correlation ID, timing and outcome. Commit durable
audit before admission/credential issuance; audit unavailability blocks new work.
Keep append-only runtime privileges separate from schema migration ownership.
Exclude tokens, STS keys and sensitive row/query literals from retained logs.

After IdP, datopsis-authz, catalog or storage outages, fail new authorization closed and
recover automatically when healthy, without restarting the engine. Bound retries,
backoff, connection/DNS/JWKS refresh and circuit-breaker probes; do not cache a
permanent authentication failure. Recheck revoked users and expired credentials
after recovery. Reads may retry within an authorized snapshot; mutations need
idempotency/reconciliation and an exact atomic outcome, not blind replay.
Readiness follows validated configuration and dependency usability; liveness
must not turn a dependency outage into a restart loop.

Start with tenant-isolated deployments and machine identities. Carry tenant IDs
through sessions, plans, caches, audit, catalog and credential issuance. Before
shared-process hosting, qualify cross-tenant denial and noisy-neighbor isolation.
Set admission/concurrency queues, per-query and tenant memory budgets, spill-byte
and disk quotas, execution deadlines, CPU budgets and result/scan limits.
Cancel execution and release memory, spill files and credentials on disconnect
or deadline. Use private bounded spill directories, prevent cross-tenant reuse,
and test cleanup after cancellation/crash. Single-node DataFusion does not supply
a distributed scheduler or hard host isolation; the runtime enforces process limits.

## 4. Security and crypto agility

Use named, versioned profiles for provider, TLS versions/groups/suites,
certificate key/signature/hash policy, JWS signing/verification and trust roots.
Default `hybrid-pq` prefers X25519MLKEM768; only explicitly inventoried classical
TLS 1.3 fallback is allowed. `classical-compat` is an explicit qualified option.
TLS 1.3 is the default on every hop. Any legacy external TLS 1.2 exception needs
its own listener and approved scope; internal hops cannot opt into it.

Evaluate selectable rustls providers: aws-lc-rs for qualified hybrid capability,
ring only for profiles it supports. Resolve provider once before transports
initialize; explicitly configure every Flight/gRPC/HTTP, catalog, OIDC, datopsis-authz,
S3/SDK and database client. Transitive feature defaults cannot choose policy.
Unsupported SDK/provider hooks block that profile. No global hardcoded provider
swap or algorithm constants scattered across clients.

Fail before readiness on unknown profile/keys, duplicate or empty allowlists,
unsupported provider/group, weak algorithms, contradictory versions, bad
certificate/key/chain/EKU/SAN or issuer configuration. JWT headers cannot expand
an allowlist; reject algorithm confusion, wrong issuer/audience and invalid JWKS.
Switch supported profiles by configuration plus restart with bounded trust-key
overlap, pool recreation and explicit rollback to a qualified profile.

In native CI, record actual negotiated group, suite, version and certificate/JWS
algorithms from real operations on every hop, including after recovery. Offered
groups or TLS 1.3 alone do not prove hybrid. Unexpected classical negotiation
between hybrid-capable peers fails. Preserve certificate/hostname/mTLS negatives,
wrong algorithms, unsupported profiles and fail-before-readiness tests.
Publish intended/supported/observed CBOM entries and profile digests without secrets.
Future optional `cnsa2` targets ML-KEM-1024, ML-DSA-87, AES-256 and SHA-384/512
only when the full protocol/provider chain qualifies; no CNSA or FIPS claim now.

Delivery later follows sibling hardened images: locked rootless UBI Micro,
non-root UID, read-only root, minimal writable spill, dropped capabilities,
verified provenance/SBOM and native amd64/arm64 jobs. OS findings with fixes
installable from configured UBI block; RustSec our-fixable and unclassifiable
findings block, upstream-only reporting must follow owner policy and drift gates.
Yanked shipped crates never ship. No exemption, patched upstream artifact or
weakened gate. This docs PR creates no image/workload workflow or release.

## 5. Phases, acceptance and owner checkpoints

Run only lightweight local lint/unit/YAML/LF and later cargo checks/clippy.
Builds, acquisitions, scanners, service tests and architecture validation belong
in GitHub Actions. Reuse existing C1–C8, T10, T13 and Phase D harness assertions;
keep native architectures and current required/non-required workflow boundaries.
Future CI changes require their own reviewed PRs. No tests below ran in this task.

J0 (inventory; estimate 1–3 engineer-weeks): freeze required SQL/client/connector,
write/maintenance and failure contracts, disposable fixtures, version candidates,
performance baselines and CI evidence references. Missing consumers block exit.
Owner go/no-go: approve the bounded evaluation surface and budget.

J1/J2 spikes (estimate 6–12 engineer-weeks total, after approval):

1. Library/catalog interoperability: exact candidate resolution and real Iceberg
   scan/delete-file/type coverage; reuse T10 cross-client exact rows/snapshots and
   Trino parity queries, C1/C2/C5 discovery/access, D1 scoped read/write denial.
   Pass only with compatible releases and both native results; missing operations
   stay blocked. Owner chooses baseline or stops the integration path.
2. Enforcement: remote datopsis-authz contract versus embedded Cedar prototype; reuse all
   C1–C8 and T13 exact rows/NULL masks, D2 route/impersonation/credential containment,
   D3 protected-table bypass assertions, plus parity queries under rewrites and
   every front end. T10 validates authorized data is unchanged. Any bypass blocks
   protected access. Owner approves the authority/obligation boundary.
3. Credential lifecycle and recovery: reuse D1–D3, C3/C4/C6/C7/C8, T10 and parity
   queries during expiry, revocation, recreation and IdP/catalog/storage outages.
   After recovery, exact rows return without process restart and revoked users
   remain denied. Capture times and architecture. Owner accepts measured bounds;
   Trino's known post-IdP-outage non-recovery is not an allowed outcome.
4. Protocol/resources/crypto: actual client streaming, cancellation, backpressure,
   bounded memory/spill and isolated tenants; reuse T10/parity for exact complete
   results, C1–C8 across supported APIs and D1–D3 on their credential paths.
   Prove negotiated algorithms and startup negatives on both CPUs. Report blocked
   prerequisites rather than skipping inherited cases. Owner selects protocol and
   accepts operational limits before MVP implementation.

J1 bounded read MVP (estimate 6–12 additional engineer-weeks): first slice is
session/authentication plus one catalog-backed read; second adds policy-safe
planning/audit; third adds streaming, cancellation, quotas, refresh and recovery.
Each slice retains earlier assertions and has coordinator review and owner
continuation approval. Use only unprotected disposable workloads until J2 passes.
Do not claim a whole-engine C-suite pass from a single component's fixture.

J2 completeness (estimate 3–9 additional engineer-months, inventory dependent):
close required mutation, maintenance, historical/schema, federation and protocol
gaps; qualify restrict-first activation, all bypass paths, live revocation and
no-restart recovery. Require native amd64/arm64 evidence and blocking security
admission. Owner go/no-go for protected workloads and each expanded capability.
An unavailable released capability can make this phase unbounded.

J3 cutover (estimate 4–8 weeks per initial workload cohort): owner-approved
single-writer drain, final snapshot/row validation, client switch and observation
window with compatible-state rollback. Never dual-replay production mutations.
Remove Trino only after every required operation/client is migrated or explicitly
retired and replacement assertions pass. Preserve historical evidence and migrate
keytool/JVM/plugin tooling only after equivalent coverage exists.

J4 is organization-wide Java closure, outside this repository: resolve Neo4j,
Keycloak and delivery/client Java dependencies independently. Engine success alone
does not satisfy J4. Owner approves retirements and final closure evidence.

Estimates are planning ranges for experienced engineers, not elapsed delivery
promises; dependency fixes, BI compatibility, distributed execution and review may
dominate. Staffing assumptions and budget must be settled after spikes.

## 6. Alternatives, risks and stopping rule

- Own DataFusion service is the binding target and offers direct enforcement
  control. It also makes us responsible for server semantics, isolation, audit,
  release security and on-call recovery. DataFusion is a library, not Trino.
- Sail offers the smallest interim integration change for unprotected workloads.
  [sail-ubi](https://github.com/datopsis/sail-ubi/blob/152d76481e9eaf2dbd5bc0b36f30b4ad29229a37/README.md) qualifies
  0.7.3 local Spark Connect and documents reset/recovery limits. The owner says
  wait for a release containing vending change #3210, test, then decide. Neither
  that upstream merge nor team admission proves per-user row/mask enforcement.
- Databend may offer a larger operated SQL surface, reducing server work while
  adding another engine's storage/catalog, policy, protocol and licence review.
  No pinned build or parity test is qualified here; it cannot replace the selected
  architecture without a new owner decision.
- GlareDB may reduce SQL/federation front-end work; DataFusion ancestry does not
  establish safe policy injection, Iceberg writes or operational fit. Evaluate
  maintained released scope, licence and native gates before estimating savings.
- Ballista may supply distributed DataFusion execution later. It adds scheduler,
  executor trust, credential propagation and tenant isolation work; it does not
  deliver our datopsis-authz obligations or Trino connector/protocol compatibility for free.
- Keeping Trino temporarily preserves qualified semantics and enforcement at the
  cost of JVM/security upkeep and its documented IdP recovery gap. It remains the
  safe interim choice when replacement evidence is incomplete, not the end state.

The main risks are optimizer-induced policy bypass, credential leakage/staleness,
Iceberg delete/write correctness, client incompatibility, resource exhaustion,
provider drift and an expanding bespoke server. Compare candidates only on a
reviewed version and actual CI evidence; this is a tradeoff assessment, not a
current feature or performance ranking.

Stop or narrow the build if released dependencies cannot enforce authorization,
required writes/maintenance lack correct semantics, native security gates fail,
or the owner will not fund the measured remaining gaps. Keep Trino temporarily
rather than weaken security or correctness. Smaller scope requires explicit
owner-approved retirement of affected workloads. Do not promise a removal date
before J0/J2 evidence. A failed spike is useful evidence, not permission to relax
an assertion or silently substitute another engine.

## 7. OPEN DECISIONS

All eight were answered by the owner on 2026-12-26 (E1–E8 in [DECISIONS.md](DECISIONS.md)); each matches the recommendation below.

Ask the owner one question at a time; recommendations are not approvals.

1. What final repository/product name should replace `datopsis-engine`?
   Recommendation: retain the working name through spikes, choose before packaging.
2. Which SQL wire protocol should the first MVP support?
   Recommendation: Flight SQL plus bounded HTTP operations, subject to real client tests.
3. Should the engine call datopsis-authz remotely or embed Cedar initially?
   Recommendation: remote versioned typed decisions, with enforcement in the engine.
4. Which federation sources are required for Trino retirement?
   Recommendation: none in the first MVP; retain Trino for inventory-proven blockers.
5. Which write and maintenance operations are required at cutover?
   Recommendation: preserve every used operation; qualify them after read spikes.
6. What initial tenant deployment boundary should be supported?
   Recommendation: one tenant per deployment before shared-process qualification.
7. What resource and recovery service limits should become acceptance gates?
   Recommendation: derive explicit budgets from J0 workloads; require no-restart
   recovery in every profile, with the existing revocation bounds preserved.
8. What spike budget should trigger an owner continuation review?
   Recommendation: cap initial spikes at 6–12 engineer-weeks and review evidence
   before authorizing MVP work or additional dependencies.

## 8. Unverified work

No engine exists or was built by this task. No SQL, C-suite, T10, D1–D3,
negotiation, outage, performance, image, vulnerability or runtime architecture
claim is newly verified. Exact dependency resolution and security admission
remain spikes. The coordinator approved the unmerged source revisions below
for this planning task; that is not approval of their runtime/security gates.
Cross-repository diagram sync is a listed follow-up, not a completed change.

## 9. Immutable source register

Unmerged sources are approved for this planning task by the coordinator. No
branch head is treated as a production pin; no PR acceptance is inferred.

- Setup template, storage-evaluation PR #1:
  [`ccb8511c163ca871cca64c3ee313227a20e9cb9a`](https://github.com/datopsis/storage-evaluation/tree/ccb8511c163ca871cca64c3ee313227a20e9cb9a).
- Authorization rules/hooks/check, datopsis-authz PR #21:
  [`9274f502642a5b31e9e845b9ac494f1efe2200d6`](https://github.com/datopsis/datopsis-authz/tree/9274f502642a5b31e9e845b9ac494f1efe2200d6).
- Authorization MVP/Lakekeeper 0.15.3 stack, datopsis-authz PR #22,
  `room/lakekeeper-0153`, captured at
  [`f504c780fdb414801b1e9b02fbc10fe19859ad89`](https://github.com/datopsis/datopsis-authz/tree/f504c780fdb414801b1e9b02fbc10fe19859ad89):
  [README](https://github.com/datopsis/datopsis-authz/blob/f504c780fdb414801b1e9b02fbc10fe19859ad89/README.md),
  [Trino OPA endpoint](https://github.com/datopsis/datopsis-authz/blob/f504c780fdb414801b1e9b02fbc10fe19859ad89/docs/TRINO.md),
  [token broker](https://github.com/datopsis/datopsis-authz/blob/f504c780fdb414801b1e9b02fbc10fe19859ad89/docs/TOKEN-BROKER.md).
- Gateway and crypto design, datopsis-authz PR #23, captured at
  [`78c1f48c9f7d59b7cd1c7f767689aca68ce07347`](https://github.com/datopsis/datopsis-authz/tree/78c1f48c9f7d59b7cd1c7f767689aca68ce07347):
  [catalog gateway](https://github.com/datopsis/datopsis-authz/blob/78c1f48c9f7d59b7cd1c7f767689aca68ce07347/docs/CATALOG-GATEWAY.md),
  [crypto-agility inventory/design](https://github.com/datopsis/datopsis-authz/blob/78c1f48c9f7d59b7cd1c7f767689aca68ce07347/docs/CRYPTO-AGILITY.md).
  The inventory describes existing hardcoding and transitive-client gaps;
  named-profile support is a design requirement, not an implemented capability.
- Platform documents linked in sections 1–2: lakehouse-integration main captured
  at `76d6a5494618438e72e81eabc061c0c8faba2ba2`.
- Sail interim-engine documentation: sail-ubi main captured at
  `152d76481e9eaf2dbd5bc0b36f30b4ad29229a37`.

Historical source documents may retain superseded naming; all proposed engine
boundaries and labels here use **datopsis-authz**, per the latest owner correction.
