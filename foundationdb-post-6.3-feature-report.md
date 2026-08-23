# Major FoundationDB Features After 6.3

Research snapshot: 2026-08-21

Repository snapshot: [`29a1592d8b9e867d8b20ec58d322cab0e9052283`](https://github.com/apple/foundationdb/commit/29a1592d8b9e867d8b20ec58d322cab0e9052283)

## Executive summary

The releases after FoundationDB 6.3 divide into three broad groups:

1. **Production architecture and operations improvements.** The 7.0/7.1 work split read-version assignment from commit processing, added client read-version caching, introduced transaction-backed management keys, and added Testing Storage Servers (TSS), perpetual storage wiggle, and gray-failure recovery. These changes are part of the normal transaction, data-distribution, and recovery paths today. The current project feature-status document explicitly calls TSS, perpetual wiggle, gray failure, Redwood, and RocksDB production features.
2. **New storage engines and verification tools.** Redwood first shipped experimentally in 7.0 and is described as production from 7.1, while the RocksDB engine became production in 7.3. Sharded RocksDB, storage audits, real-time mutation checksums, and replica comparison expanded the storage verification and movement toolbox, but only ordinary RocksDB is explicitly classified as production; Sharded RocksDB and the 7.4 integrity experiments remain experimental.
3. **Ambitious experiments, several of which did not graduate.** GetMappedRange, automatic idempotency, tag/hot-shard throttling, V2 partitioned-log backup, bulk import/export, version vectors, encrypted backup files, and Flow/gRPC remain experimental or under development in the current status file. Multitenancy/Metacluster, encryption at rest, Blob Granules/Change Feeds, and the Azure backup backend were subsequently deleted from `main`. Their presence in a release or release note must not be read as a present-day production endorsement.

Release-line support and feature maturity are different. The current [`README`](https://github.com/apple/foundationdb/blob/29a1592d8b9e867d8b20ec58d322cab0e9052283/README.md) lists 7.3 as supported, 7.1 as receiving bug fixes, 7.0 and 7.2 as experimental, and does not yet list 7.4. GitHub marks [`7.4.6`](https://github.com/apple/foundationdb/releases/tag/7.4.6) as a pre-release. The production assessments below therefore rely primarily on the current [`design/feature-status.md`](https://github.com/apple/foundationdb/blob/29a1592d8b9e867d8b20ec58d322cab0e9052283/design/feature-status.md), the [experimental-features table](https://github.com/apple/foundationdb/blob/29a1592d8b9e867d8b20ec58d322cab0e9052283/documentation/sphinx/source/experimental-features.rst), and explicit supported/experimental headings in the release notes—not merely on which release contains the code.

## Scope and method

This report treats a feature as major when it adds a public transaction capability, a storage engine or data path, a material reliability mechanism, or a new operator workflow. It covers release lines [7.0](https://apple.github.io/foundationdb/release-notes/release-notes-700.html), [7.1](https://apple.github.io/foundationdb/release-notes/release-notes-710.html), [7.2](https://apple.github.io/foundationdb/release-notes/release-notes-720.html), [7.3](https://apple.github.io/foundationdb/release-notes/release-notes-730.html), and [7.4](https://apple.github.io/foundationdb/release-notes/release-notes-740.html). Routine fixes, dependency updates, observability fields, and small command additions are omitted except where they establish readiness or complete a major feature.

Readiness terms used here:

- **Production:** explicitly classified as production/supported, or a non-optional core architecture change in a maintained release.
- **Production-capable, not separately classified:** shipped as a supported capability without an experimental marker, but the project has not made a current, feature-specific production statement.
- **Experimental / under development:** the official source says so; do not infer production safety.
- **Removed:** deleted from current `main`. Historical release branches can still contain it.
- **Mixed:** the section combines a mature base capability and an experimental or removed extension.

PR statistics in the final index are GitHub's textual `additions` and `deletions` for the PR as merged; **net** is additions minus deletions. Binary-file byte changes are not represented, and GitHub's rename and generated-file accounting can differ from a local `diff --numstat`. “Contributors” means unique commit authors visible in the repository/PR history, normalized where practical; it does not include reviewers, commenters, or people named only in issue discussion.

No per-person line counts are reported. A PR's final diff can combine overlapping commits, conflict resolution, fixups, and generated output, so Git history cannot reliably allocate its final added/deleted lines among individual authors. The totals are therefore deliberately PR-scoped even when a PR has only one visible author.

## Release and status matrix

| Release line | GitHub publication date (UTC) | Current branch-level signal at this snapshot |
|---|---:|---|
| [7.0](https://apple.github.io/foundationdb/release-notes/release-notes-700.html) | [2021-12-07](https://github.com/apple/foundationdb/releases/tag/7.0.0) | Experimental in the current stable-version table |
| [7.1](https://apple.github.io/foundationdb/release-notes/release-notes-710.html) | [2022-04-08](https://github.com/apple/foundationdb/releases/tag/7.1.0) | Bug-fix line; current table points to 7.1.57 |
| [7.2](https://apple.github.io/foundationdb/release-notes/release-notes-720.html) | [2022-11-30](https://github.com/apple/foundationdb/releases/tag/7.2.0) | Experimental in the current stable-version table |
| [7.3](https://apple.github.io/foundationdb/release-notes/release-notes-730.html) | [2023-05-23](https://github.com/apple/foundationdb/releases/tag/7.3.0) | Supported; current table points to 7.3.77 |
| [7.4](https://apple.github.io/foundationdb/release-notes/release-notes-740.html) | [2025-04-08](https://github.com/apple/foundationdb/releases/tag/7.4.0) | Not yet in the current stable-version table; 7.4.6 is marked pre-release |

| First release line | Major capability | Current assessment | Production use? | Key caveat |
|---|---|---|---|---|
| 7.0 | Redwood storage engine | Production since 7.1; needs maintainer | Yes, with operational qualification | In production outside Apple; current status says no owner |
| 7.0 | GRV/Commit Proxy split and centralized committed version | Production core architecture | Yes | Internal architecture, not an opt-in product feature |
| 7.0 | Transaction-backed management keys and global configuration | Production / internal | Yes | Special-key APIs are versioned; global config is an internal facility |
| 7.0 | Testing Storage Servers and perpetual storage wiggle | Production, supported | Yes | TSS is shadow validation, not a substitute for full workload testing |
| 7.0–7.1 | Request tracing and OpenTelemetry export | Mixed | Request tracing: yes; OTel: no | OTel remains experimental and lacks an owner |
| 7.0 | Incremental backup and Azure Blob backup | Mixed | Incremental mode: production-capable; Azure backend: no | Azure path was initially unproven at scale and later removed |
| 7.0/7.4 | Tag and hot-shard throttling | Experimental | No | Tag throttling needs an owner; hot-shard throttling shipped under 7.4 experimental |
| 7.0–7.1 | Blob Granules and Change Feeds | Removed experiment | No | Deleted from current `main` |
| 7.1 | Client GRV cache | Production-capable | Yes, workload-dependent | Cached versions trade freshness window for lower latency |
| 7.1 | GetMappedRange | Experimental | No | Semantics, limits, continuations, and RYW interactions remain caveated |
| 7.1 | Gray-failure detection and recovery | Production, supported | Yes | False-positive recovery risk requires monitoring and tuning |
| 7.1–7.2 | Tenants and Metacluster | Removed experiment | No | Both implementations were deleted from current `main` |
| 7.2 | Automatic idempotency | Experimental | No | Does not cover every ambiguous-commit error and is discouraged with multiversion clients |
| 7.2 | Read-aware data distribution | Implemented; maturity not explicit | Cautiously | No current feature-status row or explicit production declaration found |
| 7.3 | RocksDB storage engine | Production, supported | Yes | Distinct from experimental Sharded RocksDB |
| 7.2–7.3 | Sharded RocksDB / physical shards | Experimental, supported development | No general production endorsement | Column-family lifecycle and file-based movement remain evolving |
| 7.3 | Configurable encryption at rest | Removed experiment | No | Only the historical 7.3 implementation remains on old branches/tags |
| 7.1.44/7.3.16 | Distributed consistency checking and storage audit | Production-capable operator tools | Yes, with safeguards | Detection/verification, not automatic repair |
| 7.4 | V2 partitioned-log backup and restore | Experimental overall | No | Parallel restore is explicitly not fault tolerant |
| 7.4 | Bulk dump/load and range lock | Experimental | No | Requires idle/empty-cluster workflows and S3 staging |
| 7.4 | Version-vector/unicast transaction logs | Experimental | No | Broad recovery and feature-interaction surface; no single complete implementation PR |
| 7.4 | Write-path checksums and replica comparison | Experimental | No | Diagnostic integrity mechanisms, not independent durability guarantees |
| 7.4 | Flow/gRPC integration | Under development | No | Only selected endpoints and transfers use it |
| 7.4 | TLS-only connection enforcement | Supported | Yes | Requires a fully TLS-configured client/server estate before enabling |
| 7.4.6 | File-level encrypted backups | Experimental | No official production endorsement | Key distribution is external; algorithm documentation is inconsistent |

## 7.0-era features

### Redwood storage engine

**What users and operators get.** Redwood is an FDB-native B+ tree storage engine intended to increase throughput and reduce write amplification relative to SQLite. It gives operators another SSD engine choice and can be rolled out gradually with storage wiggle.

**High-level design and components.** Redwood uses copy-on-write, versioned B-tree pages and a pager/WAL layer. It affects the `fdbserver/kvstore` engine implementation, storage-server persistence, page-cache/checksum machinery, backup/file primitives, knobs, and simulation workloads. The [Redwood guide](https://apple.github.io/foundationdb/redwood.html) is the official overview.

**Readiness.** The [7.0 notes](https://apple.github.io/foundationdb/release-notes/release-notes-700.html) called it experimental. The current [experimental-feature history](https://github.com/apple/foundationdb/blob/29a1592d8b9e867d8b20ec58d322cab0e9052283/documentation/sphinx/source/experimental-features.rst) says 7.1–7.3 are production-ready, and the current feature-status file says it has been in production since 7.1, though not at Apple. It also says Redwood has no current owner and needs a maintainer. Conclusion: **complete enough for production, but adopt only with engine-specific testing, operational expertise, and awareness of the ownership caveat.**

**Implementation review.** Redwood entered through a long-lived development history rather than one clean feature PR. Useful review entry points are [#4616](https://github.com/apple/foundationdb/pull/4616) (pager/tree work) and [#5936](https://github.com/apple/foundationdb/pull/5936) (chunked growth and I/O starvation). These do not represent Redwood's total size; some integration history has no single PR number.

### GRV Proxy / Commit Proxy split and centralized committed version

**What users and operators get.** The transaction system can scale read-version traffic separately from commit traffic. Operators can recruit and observe dedicated GRV Proxy and Commit Proxy roles, reducing contention between high-volume read-version requests and commit batching.

**High-level design and components.** [#3307](https://github.com/apple/foundationdb/pull/3307) centralized live committed-version tracking in the master/sequencer path. [#3549](https://github.com/apple/foundationdb/pull/3549) introduced the GRV Proxy role and moved `GetReadVersion` handling away from the old proxy; [#3772](https://github.com/apple/foundationdb/pull/3772) completed the role rename to Commit Proxy. The work touches master/sequencer state, proxy recruitment and interfaces, client `GetReadVersion` routing, `ServerDBInfo`, recovery, status, knobs, and simulation.

**Readiness.** This is **production core architecture**, not an experimental option. It has been the normal transaction-system shape since 7.0. The practical caveat is upgrade compatibility: mixed-version clusters depend on protocol/version gates and the provisional-role machinery, so operators should follow supported upgrade paths.

**Evidence.** The three PRs are explicitly called out in the [7.0 release notes](https://apple.github.io/foundationdb/release-notes/release-notes-700.html).

### Transaction-backed management keys and global configuration

**What users and operators get.** Administrative state can be read and, for supported modules, changed transactionally through the special-key space. Global configuration gives FDB processes and clients an eventually propagated, database-backed configuration channel.

**High-level design and components.** [#3455](https://github.com/apple/foundationdb/pull/3455) added writable management modules below the special-key prefix, with implementations in Native API/RYW, client bindings, and `fdbcli`. [#4330](https://github.com/apple/foundationdb/pull/4330) added global-configuration storage, change notification, in-memory caches, and client/server propagation. See the [special-key documentation](https://apple.github.io/foundationdb/special-keys.html) and [global-configuration documentation](https://apple.github.io/foundationdb/global-configuration.html).

**Readiness.** The management special-key API is a **production public API subject to its API-version contracts**. Global configuration is **production infrastructure but primarily internal**; it is not a general application configuration database. This is separate from the later experimental “Configuration Database” entry that the current status file says was deleted.

### Testing Storage Servers and perpetual storage wiggle

**What users and operators get.** A TSS shadows a real storage server, often using a different engine, and compares responses to expose correctness/performance differences without putting the shadow copy on the durability path. Perpetual wiggle continually replaces old storage processes, reclaiming space and enabling gradual engine migration.

**High-level design and components.** [#4556](https://github.com/apple/foundationdb/pull/4556) added paired TSS recruitment, system-key mappings, client-side duplicate reads/comparison, status, and Data Distributor integration. [#4838](https://github.com/apple/foundationdb/pull/4838) added the perpetual-wiggle mode; Data Distribution excludes and drains selected storage servers, waits for safe removal, and recruits replacements. The official [TSS guide](https://apple.github.io/foundationdb/tss.html) and [wiggle guide](https://apple.github.io/foundationdb/perpetual-storage-wiggle.html) describe operation and safeguards.

**Readiness.** Both are **production and supported** in the current feature-status file. TSS carries no durability responsibility and normally samples a fraction of storage servers, so it can miss workload-wide or aggregate performance effects; it supplements, rather than replaces, simulation and staged testing. Wiggle should pause when the cluster is unhealthy, but engine migrations still require capacity planning and status monitoring.

### Distributed request tracing and OpenTelemetry

**What users and operators get.** A transaction can carry a trace context through client, proxy, and storage paths, allowing latency and causality analysis across FDB roles. The later OpenTelemetry path aims to export those traces using a standard ecosystem.

**High-level design and components.** [#3329](https://github.com/apple/foundationdb/pull/3329) propagated transaction spans and trace identifiers through Native API, RPC interfaces, storage requests, and trace logging. [#6478](https://github.com/apple/foundationdb/pull/6478) deprecated OpenTracing in favor of OpenTelemetry. [#6855](https://github.com/apple/foundationdb/pull/6855) changed the implementation and [#6941](https://github.com/apple/foundationdb/pull/6941) reverted that change, evidence that the exporter path was still evolving. See [request tracing](https://apple.github.io/foundationdb/request-tracing.html).

**Readiness.** **Mixed.** Request tracing itself is a usable production diagnostic facility, with sampling/overhead caveats. The current status file calls OpenTelemetry **experimental, probably unfinished, and unowned**. Do not treat the 7.1 deprecation of OpenTracing as evidence that the OTel replacement graduated.

### Incremental backup/restore and Azure Blob backup

**What users and operators get.** Incremental backup can retain only mutation logs and later restore into a non-empty database, supporting workflows other than a conventional full snapshot. A 7.0 backend added Azure Blob Storage as a remote backup target.

**High-level design and components.** [#3676](https://github.com/apple/foundationdb/pull/3676) changed backup-agent ranges, mutation-log retention, restore coordination, and CLI behavior. [#3961](https://github.com/apple/foundationdb/pull/3961) added an Azure implementation of the backup-container/blob abstraction, URL/config parsing, credentials, and tests. [#12583](https://github.com/apple/foundationdb/pull/12583) later removed the Azure backend together with other abandoned features.

**Readiness.** **Mixed.** The incremental mode is part of the established backup-agent family, but any non-empty restore requires careful range and consistency planning. The 7.0 notes explicitly said the Azure backend had not been performance-tested on large clusters; its later deletion means it is **not a current production option**. Existing 7.x release branches can still contain it.

### Transaction-tag and hot-shard throttling

**What users and operators get.** Applications can tag transactions so operators or the system can identify and constrain workloads responsible for write hot spots. The 7.4 extension detects hot shards and throttles commits aimed at them.

**High-level design and components.** [#3512](https://github.com/apple/foundationdb/pull/3512), [#3571](https://github.com/apple/foundationdb/pull/3571), and [#3669](https://github.com/apple/foundationdb/pull/3669) added tag accounting, ratekeeper/proxy throttling state, client feedback, reporting, knobs, and simulation. [#10970](https://github.com/apple/foundationdb/pull/10970) connected storage hot-range telemetry, Data Distribution/ratekeeper decisions, and commit throttling for hot shards.

**Readiness.** **Experimental.** The current status file says Tag Throttling needs a new owner or deprecation, and the [7.4 notes](https://apple.github.io/foundationdb/release-notes/release-notes-740.html) list hot-shard throttling under experimental features. Misclassification can throttle innocent traffic sharing a tag or shard, so production use needs workload-specific validation and an escape plan.

### Blob Granules and Change Feeds

**What users and operators get.** Change Feeds expose ordered mutation history for key ranges. Blob Granules use that history to materialize snapshots and deltas in object storage, enabling reads reconstructed from blob files and forming a basis for analytical/offloaded storage workflows.

**High-level design and components.** [#5842](https://github.com/apple/foundationdb/pull/5842) established storage-server change feeds. [#5855](https://github.com/apple/foundationdb/pull/5855) added Blob Manager/Blob Worker roles, range assignment, snapshot/delta files, object-storage metadata, client reads, knobs, and simulation; [#5910](https://github.com/apple/foundationdb/pull/5910) was a major follow-on. The path touched storage servers, commit/log propagation, new server roles, blob containers, client API, data distribution, recovery, and workloads.

**Readiness.** The feature remained **experimental** and was disabled by default. The current feature-status file says both Blob Granules and ChangeFeed were deleted; [#12435](https://github.com/apple/foundationdb/pull/12435) performed the large removal. It is **not suitable for new production deployment from current `main`**. Historical design intent is best reconstructed from those PRs and release-tagged source, because current user documentation was removed with the code.

## 7.1-era features

### Client GRV cache

**What users and operators get.** Transactions can opt into a locally cached read version, avoiding a network round trip to a GRV Proxy and reducing latency for workloads that tolerate the bounded staleness of the cached version.

**High-level design and components.** [#5725](https://github.com/apple/foundationdb/pull/5725) added the `USE_GRV_CACHE` transaction option, client cache lifecycle, version-age checks, and tests. [#6664](https://github.com/apple/foundationdb/pull/6664) integrated it with later transaction-system/version-vector behavior. Changes are concentrated in `DatabaseContext`, Native API/RYW options, GRV replies, bindings, knobs, and simulation.

**Readiness.** This is a **production-capable opt-in optimization** listed as a 7.1 feature. It does not weaken transaction conflict checking, but an older read version can increase `transaction_too_old` risk or return an older snapshot than a fresh GRV would. Applications should enable it only where that latency/freshness trade is acceptable.

### GetMappedRange

**What users and operators get.** A client sends a primary range read plus a mapper; storage servers derive secondary point/range lookups and return flattened results in one request. This can reduce client/server round trips and bandwidth for record/index lookup patterns.

**High-level design and components.** [#5609](https://github.com/apple/foundationdb/pull/5609) introduced the original “get range and flat map” API. [#6181](https://github.com/apple/foundationdb/pull/6181) evolved it into GetMappedRange across Native API, read-your-writes, C/Java bindings, storage-server request handling, limits, metrics, and tests. The official [GetMappedRange wiki](https://github.com/apple/foundationdb/wiki/Everything-about-GetMappedRange) explains mapper substitution, server-to-server fallback reads, and API behavior.

**Readiness.** **Experimental in 7.1–7.3.** The official wiki says the incompatible 7.0 prototype is unsupported and 7.1 is the earliest supported API shape, but also documents restrictions: serializable transactions only, incomplete RYW combinations, and limits/continuations that are not fully defined or tested. It should not be a default production dependency without targeted testing and a fallback query plan.

### Gray-failure detection and recovery

**What users and operators get.** The cluster can detect processes that remain reachable but are badly degraded or disconnected from important peers, then trigger recovery rather than waiting indefinitely for a hard failure.

**High-level design and components.** A cluster-controller health monitor collects peer status and complaints, classifies degraded/disconnected processes, excludes risky participants from recovery, and surfaces actions in status/trace events. The original 7.1 enablement is visible in commit [`1c6dfae48e`](https://github.com/apple/foundationdb/commit/1c6dfae48efdc64af33c41e35541db748ff54345) but has no recoverable PR number in the local history. Reviewable follow-ons include [#9100](https://github.com/apple/foundationdb/pull/9100) for satellite disconnection recovery and [#11717](https://github.com/apple/foundationdb/pull/11717)/[#11753](https://github.com/apple/foundationdb/pull/11753) for remote-process tracking and storage-server complaints.

**Readiness.** The current feature-status file says **production since 7.1 and supported**. False positives can cause unnecessary recovery, and release history contains both rollback/tuning and later false-positive reduction, so operators should monitor gray-failure status, keep conservative thresholds, and use the pause/guard knobs during incidents or upgrades.

### Tenants and Metacluster

**What users and operators get.** Tenants supplied named transaction domains whose keys were transparently prefixed, reducing accidental cross-tenant access. Metacluster added a management cluster that assigned and managed tenant groups across multiple data clusters.

**High-level design and components.** [#6428](https://github.com/apple/foundationdb/pull/6428) implemented the tenant API, tenant metadata/prefix allocation, transaction routing, bindings, `fdbcli`, authorization hooks, and tests. [#7729](https://github.com/apple/foundationdb/pull/7729) added Metacluster management/data-cluster registration, placement, tenant groups, CLI commands, and simulation. The historical [7.3 tenant documentation](https://github.com/apple/foundationdb/blob/7.3.0/documentation/sphinx/source/tenants.rst) describes required/optional tenant modes and raw-access caveats.

**Readiness.** Both remained **experimental**. The current feature-status file says both were deleted, and [#12583](https://github.com/apple/foundationdb/pull/12583) removed them from `main`. They are **not a current production path**. A historical release may still expose the APIs, but that does not supply long-term maintenance, upgrade, or compatibility guarantees.

### Distributed consistency checking and storage audit

**What users and operators get.** The distributed consistency checker spreads key-space verification across tester processes, can run continuously, and has an urgent mode for faster incident response. The later storage-audit system adds persistent, operator-triggered replica and metadata audits visible through `fdbcli` and status.

**High-level design and components.** [#11088](https://github.com/apple/foundationdb/pull/11088) added distributed consistency-check coordination to the 7.1 line, and [#11102](https://github.com/apple/foundationdb/pull/11102) added urgent parallel checking. [#10631](https://github.com/apple/foundationdb/pull/10631) consolidated audit state machines, persistent audit metadata, range/task scheduling, storage-server requests, Data Distributor coordination, CLI commands, status/trace output, and simulation. The [storage-audit guide](https://apple.github.io/foundationdb/auditstorage.html) documents audit types, commands, states, and operational constraints.

**Readiness.** These shipped as ordinary capabilities in maintained 7.1/7.3 patch lines and have received follow-up fixes, so they are **production-capable diagnostic operator tools**. No current feature-status row makes a stronger lifecycle claim. They detect mismatches; they are not independent backups, automatic repair mechanisms, or proof that all corruption classes are absent. Distributed checking also consumes tester and cluster resources, so use the documented urgency, range, and load controls.

## 7.2-era features

### Automatic idempotency

**What users and operators get.** With a transaction option enabled, FDB attaches an idempotency identifier so retrying after `commit_unknown_result` can discover the earlier commit instead of applying the write twice.

**High-level design and components.** [#8398](https://github.com/apple/foundationdb/pull/8398) added ID generation and propagation, commit-proxy tracking, idempotency-ID system-key storage/cleanup, retry lookup, knobs, errors, and simulation. The [automatic-idempotency guide](https://apple.github.io/foundationdb/automatic-idempotency.html) describes the client option and failure semantics.

**Readiness.** **Experimental; not recommended for production by the official documentation.** It addresses `commit_unknown_result`, not all ambiguous outcomes: the guide specifically calls out `transaction_timed_out` and `cluster_version_changed`, and warns against use with the multiversion client. The feature also creates cleanup/state-pressure considerations for idempotency IDs.

**Release-line uncertainty.** The current experimental-feature matrix labels idempotent transactions experimental in 7.1–7.3, but the foundational #8398 merge is contained in the 7.2.0 tag and not in the repository's 7.1 tags/branch. This report places the implementation in 7.2 based on repository ancestry; the official matrix's 7.1 cell appears stale or erroneous.

### Read-aware data distribution

**What users and operators get.** Data Distribution can move shards away from read-busy storage servers toward cooler servers instead of balancing only bytes on disk and write load, improving read-throughput balance under skew.

**High-level design and components.** [#6686](https://github.com/apple/foundationdb/pull/6686) added storage-server read sampling/metrics, Data Distributor load models, mountain-chopper/valley-filler decisions, knobs, and simulation. [#7443](https://github.com/apple/foundationdb/pull/7443) refined the algorithm. The [Data Distributor internals design](https://github.com/apple/foundationdb/blob/29a1592d8b9e867d8b20ec58d322cab0e9052283/design/data-distributor-internals.md) describes its objective: reduce read imbalance without damaging disk-utilization balance.

**Readiness.** The [7.2 notes](https://apple.github.io/foundationdb/release-notes/release-notes-720.html) identify it as the release's principal feature, but 7.2 itself is marked experimental in the current README and the current feature-status file has no explicit row for read-aware DD. Later 7.3 notes also disabled storage-server read sampling by default in one patch release. Conclusion: **implemented, but production suitability is not explicitly verified by the primary sources reviewed**; confirm defaults and behavior in the exact release and test against the target workload.

## 7.3-era features

### RocksDB storage engine

**What users and operators get.** Storage servers can use RocksDB as their local persistent key-value engine, offering a widely deployed LSM implementation, tunable caching/compaction, and a different performance profile from SQLite or Redwood.

**High-level design and components.** [#3224](https://github.com/apple/foundationdb/pull/3224) is the primary initial integration: it implements the `IKeyValueStore` adapter, async read/write plumbing, build/dependency integration, knobs, metrics, and tests. Subsequent 7.1–7.4 maintenance added compression, cache, checksum, direct-I/O, rate-limiter, status, and version upgrades.

**Readiness.** The current feature-status file explicitly says **RocksDB is in production in FDB 7.3 and supported**. This statement applies to the ordinary RocksDB engine, not Sharded RocksDB. Operators still need release-specific RocksDB tuning and should review the patch-level notes for engine bugs and dependency versions.

**Uncertainty.** The feature accumulated through many follow-on PRs; #3224 is the best foundational review point, not a complete audit of the productionization campaign.

### Sharded RocksDB and physical shards

**What users and operators get.** FDB maps logical shards to RocksDB column families (“physical shards”), with the longer-term goal of moving, backing up, or restoring shard files rather than replaying all key-values through the engine.

**High-level design and components.** [#6264](https://github.com/apple/foundationdb/pull/6264) added the Sharded RocksDB engine and column-family management. [#7181](https://github.com/apple/foundationdb/pull/7181) added physical-shard metadata/lifecycle support, and [#7408](https://github.com/apple/foundationdb/pull/7408) connected physical shards to data movement and cleanup. The work spans `kvstore`, storage-server shard assignment, Data Distribution/data movement, metadata, knobs, metrics, and simulation.

**Readiness.** **Experimental.** The current feature-status file says it is supported development, but does not call it production. The many later fixes and knob changes in the 7.3/7.4 notes show active hardening. Do not transfer the production label of ordinary RocksDB to Sharded RocksDB.

### Configurable encryption at rest

**What users and operators get.** The historical feature encrypted mutations before TLog persistence and encrypted storage-engine pages, with cluster- or tenant-scoped keys obtained through an external key-management connector.

**High-level design and components.** [#9271](https://github.com/apple/foundationdb/pull/9271) added the configurable encryption framework and EncryptKeyProxy/KMS connector. [#9394](https://github.com/apple/foundationdb/pull/9394) applied encryption to TLog mutations, while [#9359](https://github.com/apple/foundationdb/pull/9359) integrated encryption with Redwood. The historical [7.3 design](https://github.com/apple/foundationdb/blob/7.3.0/design/encryption-data-at-rest.md) describes AES-256-CTR, key domains, proxy-side mutation encryption, and page encryption/decryption.

**Readiness.** The feature remained **experimental and was deleted from current `main`** by [#12667](https://github.com/apple/foundationdb/pull/12667). It had a broad trust and availability boundary—KMS connector, key cache, EncryptKeyProxy, commit path, TLogs, and Redwood—and was not a complete general-engine solution. It is not suitable for a new deployment based on current mainline code.

## 7.4-era features

### V2 partitioned-log backup and restore

**What users and operators get.** Backup Workers pull assigned mutation-log partitions from TLogs and write them directly to object storage, avoiding the older design's separate backup mutation storage on storage servers. The intended payoff is roughly half the TLog-side write bandwidth for highly available backup. 7.4 added restoration from those partitioned log files.

**High-level design and components.** The older [#2642](https://github.com/apple/foundationdb/pull/2642) is a pre-6.3 foundational change for the new backup format/worker architecture; it is included because the post-6.3 feature cannot be understood without it. [#11901](https://github.com/apple/foundationdb/pull/11901) added the consolidated restore path for partitioned logs. The [V2 design](https://github.com/apple/foundationdb/blob/29a1592d8b9e867d8b20ec58d322cab0e9052283/design/backup_v2_partitioned_logs.md) covers Backup Worker recruitment, TLog tag assignment, partitioned mutation files, manifests, and restore.

**Readiness.** The 7.4 release notes list restore support under “Features (Supported),” but the current feature-status file still classifies **V2 backup as experimental** and says it will evolve into range-partitioned V3. It separately says Parallel Restore is experimental, not fault tolerant, and should be deprecated/removed. Conclusion: **the file-format/restore capability is delivered, but the end-to-end V2/parallel-restore system lacks a current production endorsement.**

### Bulk dump, bulk load, and range lock

**What users and operators get.** Operators can dump terabytes of sorted key-value snapshots from an idle cluster to S3 and bulk-load them into an empty cluster. Range lock blocks user writes to a range so data-management operations can obtain exclusivity.

**High-level design and components.** [#11369](https://github.com/apple/foundationdb/pull/11369) added bulk-load metadata/tasks, Data Distributor orchestration, storage-server ingestion, CLI, status, and tests. [#11780](https://github.com/apple/foundationdb/pull/11780) added bulk dump; [#11899](https://github.com/apple/foundationdb/pull/11899) added the S3 transfer tooling; [#11693](https://github.com/apple/foundationdb/pull/11693) added range-lock state and write blocking. See the [bulk-load guide](https://apple.github.io/foundationdb/bulkload-user.html), [bulk-dump guide](https://apple.github.io/foundationdb/bulkdump.html), and [range-lock guide](https://apple.github.io/foundationdb/rangelock.html).

**Readiness.** All were published under **7.4 experimental features**. The current feature-status file still calls bulk loading/dumping experimental and says future work should support arbitrary ranges and live clusters. The empty/idle-cluster preconditions, S3 staging, range-lock blast radius, and recovery behavior make this unsuitable as a general production online-migration workflow today.

### Version vectors and unicast transaction logs

**What users and operators get.** Instead of every Commit Proxy broadcasting every commit batch to all TLogs, commits can be sent only to TLogs buddied with storage servers that own affected data. Per-tag/version-vector state lets clients and recovery reason about storage-server freshness while reducing transaction-system fan-out.

**High-level design and components.** The feature changes sequencer/GRV replies, client-side latest-commit-version caches, Commit Proxy destination selection, TLog/tag metadata, storage-server read-version checks, log-system recovery, and many feature interactions. [#6566](https://github.com/apple/foundationdb/pull/6566) is an early prototype for propagating version vectors; [#11648](https://github.com/apple/foundationdb/pull/11648) is a representative recovery-hardening change. The 7.4 release notes describe the unicast behavior but do not attach PRs to that bullet.

**Readiness.** **Experimental.** The current feature-status file describes it as an attempt to scale the transaction system and leaves the long-term status TBD. Release history contains explicit incompatibility guards with automatic idempotency, backup mutations, range lock, checksums, and some replication configurations. There is no single trustworthy “implementation PR”: the capability developed across a branch and many small merges, so the two linked PRs are entry points, not a complete change set.

### Mutation checksums and replica comparison

**What users and operators get.** Mutation and accumulative checksums detect corruption or divergence along the write path in real time. Replica comparison can issue/read from multiple replicas and compare returned data, exposing storage divergence during reads.

**High-level design and components.** [#11255](https://github.com/apple/foundationdb/pull/11255) adds checksum metadata and accumulation across client/proxy, TLog, storage-server, recovery, metrics, and simulation paths. [#11235](https://github.com/apple/foundationdb/pull/11235) adds replica-comparison request selection, client/RYW behavior, storage responses, mismatch reporting, knobs, and tests.

**Readiness.** Both are explicitly under **7.4 experimental features**. They are diagnostic layers, not replacements for replication, backup, or audits. Their extra CPU/network/metadata cost and interactions with other experiments must be evaluated before any production enablement.

### Flow/gRPC integration

**What users and operators get.** Selected FDB control and file-transfer operations can use gRPC while integrating with Flow's cooperative runtime and TLS configuration, opening a path to conventional protobuf/gRPC tooling.

**High-level design and components.** [#11782](https://github.com/apple/foundationdb/pull/11782) added core Flow/gRPC async execution, build integration, and server/client wrappers. [#11892](https://github.com/apple/foundationdb/pull/11892) added a file-transfer service. [#12023](https://github.com/apple/foundationdb/pull/12023) added Flow-compatible TLS credentials and lifecycle/tests. The work touches `fdbrpc`, Flow task scheduling, `fdbserver` worker lifecycle, protobuf definitions, build images, TLS, and tests.

**Readiness.** The 7.4 notes call it **experimental**, and the current feature-status file says **under development** for selected client/server communications such as some `fdbcli` usage and file transfer. It is not a general replacement for FDB's native RPC layer or a production-stable public API.

### TLS-only connection enforcement

**What users and operators get.** A network option can reject non-TLS connections, preventing an accidentally plaintext client or peer from silently joining an otherwise TLS-configured deployment.

**High-level design and components.** [#9984](https://github.com/apple/foundationdb/pull/9984) added the network option, FlowTransport connection checks, C API/binding exposure, option metadata, tests, and documentation. It complements—not replaces—the existing certificate, peer-verification, and mTLS configuration.

**Readiness.** The 7.4 notes list it under **Features (Supported)**, and mTLS itself is production in the current feature-status file. It is appropriate for production after confirming that all clients, coordinators, backup/DR agents, and administrative tools use TLS; enabling it prematurely can create an availability incident.

### File-level encrypted backups

**What users and operators get.** `fdbbackup` and `fdbrestore` can encrypt/decrypt backup mutation logs and snapshot/range files with a caller-supplied key file. Later 7.4 patches added encryption metadata, `modify` support, and status/description visibility.

**High-level design and components.** [#4233](https://github.com/apple/foundationdb/pull/4233) is the foundational encrypted-backup implementation across backup containers, local/blob files, CLI plumbing, and tests. [#12287](https://github.com/apple/foundationdb/pull/12287) exposed the key-file path in the released backup flow, [#12354](https://github.com/apple/foundationdb/pull/12354) added persistent metadata, and [#12554](https://github.com/apple/foundationdb/pull/12554) added `fdbbackup modify` support (backported to 7.4 as [#12591](https://github.com/apple/foundationdb/pull/12591)). The [design document](https://github.com/apple/foundationdb/blob/29a1592d8b9e867d8b20ec58d322cab0e9052283/design/file-level-encryption-backup.md) describes per-file encryption and external key-file handling.

**Readiness.** The current feature-status file calls Encrypted Backup Files **experimental**, though long-term support is intended. Key distribution, rotation, availability, permissions, and secure deletion remain outside FDB; losing the key loses the backup, while exposing it defeats the protection. This is distinct from the removed database encryption-at-rest feature.

**Explicit algorithm uncertainty.** The design and `fdbbackup` help describe AES-256-GCM, while portions of the backup/`fdbdecode` documentation in this snapshot still say AES-128-GCM. Repository history shows an AES-128-to-256 upgrade, but the conflicting current text means operators should verify the exact release binary and file-format metadata rather than relying on one prose page. This inconsistency is an additional reason not to elevate the feature beyond its official experimental status.

## Significant exclusions

- **Storage Cache** and **Configuration Database** are listed in the current feature-status file as unfinished experimental contributions that were deleted. The official release notes reviewed do not establish either as a major delivered release capability, so they are not given full feature sections.
- **Windows binaries** remain experimental but are packaging/platform work rather than a new database capability.
- **Synthetic cluster data**, checksum-cache replacement, status fields, and the many RocksDB/gray-failure tuning PRs are useful but are smaller extensions to features already covered.
- The **FoundationDB Kubernetes Operator** is a separate repository and the current feature-status file dates it to 6.3, so it is outside the “after 6.3” scope.

## Major implementation PR index

The lifecycle/removal PRs are included where they materially change today's answer about production suitability. Large negative totals often remove several related experiments; they must not be interpreted as the historical feature's original size.

| Feature | PR | Repository contributors | Additions | Deletions | Net | Why review it |
|---|---:|---|---:|---:|---:|---|
| Redwood | [#4616](https://github.com/apple/foundationdb/pull/4616) | Steve Atherton | 371 | 252 | +119 | Representative pager/tree implementation work |
| Redwood | [#5936](https://github.com/apple/foundationdb/pull/5936) | Steve Atherton | 318 | 186 | +132 | Chunked file growth and low-priority I/O behavior |
| GRV/Commit Proxy split | [#3307](https://github.com/apple/foundationdb/pull/3307) | Yang (Young) Liu | 99 | 13 | +86 | Central live committed version |
| GRV/Commit Proxy split | [#3549](https://github.com/apple/foundationdb/pull/3549) | Yang (Young) Liu | 1,883 | 1,079 | +804 | Dedicated GRV Proxy role |
| GRV/Commit Proxy split | [#3772](https://github.com/apple/foundationdb/pull/3772) | Yang (Young) Liu | 642 | 600 | +42 | Commit Proxy rename/completion |
| Management keys | [#3455](https://github.com/apple/foundationdb/pull/3455) | Chaoguang Lin | 1,229 | 256 | +973 | Writable management special keys |
| Global configuration | [#4330](https://github.com/apple/foundationdb/pull/4330) | Lukas Joswiak | 823 | 89 | +734 | Database-backed global config propagation |
| TSS | [#4556](https://github.com/apple/foundationdb/pull/4556) | Josh Slocum | 2,523 | 323 | +2,200 | Paired shadow storage servers and comparison |
| Perpetual wiggle | [#4838](https://github.com/apple/foundationdb/pull/4838) | Xiaoxi Wang | 34 | 9 | +25 | Initial perpetual mode |
| Request tracing | [#3329](https://github.com/apple/foundationdb/pull/3329) | Markus Pilman; `negoyal` | 661 | 214 | +447 | Transaction trace-context propagation |
| OpenTelemetry | [#6478](https://github.com/apple/foundationdb/pull/6478) | Lukas Joswiak; Ray Jenkins | 718 | 16 | +702 | OTel transition/deprecation of OpenTracing |
| OpenTelemetry | [#6855](https://github.com/apple/foundationdb/pull/6855) | Ray Jenkins | 516 | 521 | -5 | Exporter/implementation transition |
| OpenTelemetry | [#6941](https://github.com/apple/foundationdb/pull/6941) | Ray Jenkins | 521 | 516 | +5 | Revert showing unsettled implementation |
| Incremental backup | [#3676](https://github.com/apple/foundationdb/pull/3676) | Jon Fu | 388 | 76 | +312 | Mutation-log-only backup and non-empty restore |
| Azure backup | [#3961](https://github.com/apple/foundationdb/pull/3961) | Trevor Clinkenbeard | 3,481 | 2,260 | +1,221 | Azure Blob backup-container backend |
| Azure/tenants removal | [#12583](https://github.com/apple/foundationdb/pull/12583) | Gideon Glass (`gxglass`) | 1,091 | 36,228 | -35,137 | Broad deletion including Azure and tenant stack |
| Tag throttling | [#3512](https://github.com/apple/foundationdb/pull/3512) | Xiaoxi Wang | 118 | 18 | +100 | Initial tag accounting/throttling |
| Tag throttling | [#3571](https://github.com/apple/foundationdb/pull/3571) | A.J. Beamon; Xiaoxi Wang | 467 | 133 | +334 | Ratekeeper/proxy/client integration |
| Tag throttling | [#3669](https://github.com/apple/foundationdb/pull/3669) | Xiaoxi Wang | 244 | 51 | +193 | Report-only mode and observability |
| Hot-shard throttling | [#10970](https://github.com/apple/foundationdb/pull/10970) | Dan Lambright | 274 | 7 | +267 | 7.4 shard-level detector/throttler |
| Change Feeds | [#5842](https://github.com/apple/foundationdb/pull/5842) | Evan Tschannen | 2,117 | 63 | +2,054 | Storage-server mutation history |
| Blob Granules | [#5855](https://github.com/apple/foundationdb/pull/5855) | Josh Slocum; Suraj Gupta | 7,282 | 80 | +7,202 | Core manager/worker/blob-read stack |
| Blob Granules | [#5910](https://github.com/apple/foundationdb/pull/5910) | Josh Slocum | 1,522 | 779 | +743 | Major integration follow-on |
| Blob/Change Feed removal | [#12435](https://github.com/apple/foundationdb/pull/12435) | Gideon Glass (`gxglass`) | 579 | 40,263 | -39,684 | Deletes the experiment from `main` |
| GRV cache | [#5725](https://github.com/apple/foundationdb/pull/5725) | Jon Fu | 487 | 12 | +475 | Client cache and transaction option |
| GRV cache | [#6664](https://github.com/apple/foundationdb/pull/6664) | Jon Fu | 324 | 21 | +303 | Later integration/hardening |
| GetMappedRange | [#5609](https://github.com/apple/foundationdb/pull/5609) | Tao Lin | 1,911 | 130 | +1,781 | Original flat-map API and server execution |
| GetMappedRange | [#6181](https://github.com/apple/foundationdb/pull/6181) | Tao Lin | 2,559 | 888 | +1,671 | API redesign and full integration |
| Gray failure | [#9100](https://github.com/apple/foundationdb/pull/9100) | Zhe Wu | 15 | 5 | +10 | Satellite disconnection recovery |
| Gray failure | [#11717](https://github.com/apple/foundationdb/pull/11717) | Syed Paymaan Raza | 493 | 37 | +456 | Remote-process tracking |
| Gray failure | [#11753](https://github.com/apple/foundationdb/pull/11753) | Syed Paymaan Raza | 211 | 55 | +156 | Storage-server complaint path |
| Tenants | [#6428](https://github.com/apple/foundationdb/pull/6428) | A.J. Beamon | 1,336 | 305 | +1,031 | Tenant API and metadata/prefix isolation |
| Metacluster | [#7729](https://github.com/apple/foundationdb/pull/7729) | A.J. Beamon | 5,154 | 397 | +4,757 | Multi-cluster tenant management |
| Tenants/Metacluster removal | [#12583](https://github.com/apple/foundationdb/pull/12583) | Gideon Glass (`gxglass`) | 1,091 | 36,228 | -35,137 | Broad deletion; same PR as Azure removal |
| Automatic idempotency | [#8398](https://github.com/apple/foundationdb/pull/8398) | Andrew Noyes | 844 | 10 | +834 | IDs, commit-path lookup, cleanup, tests |
| Read-aware DD | [#6686](https://github.com/apple/foundationdb/pull/6686) | Xiaoxi Wang | 878 | 186 | +692 | Read metrics and balancing algorithm |
| Read-aware DD | [#7443](https://github.com/apple/foundationdb/pull/7443) | Xiaoxi Wang | 40 | 33 | +7 | Algorithm refinement |
| RocksDB | [#3224](https://github.com/apple/foundationdb/pull/3224) | Alex Miller; Daniel Smith; Markus Pilman | 517 | 14 | +503 | Initial engine adapter/build integration |
| Sharded RocksDB | [#6264](https://github.com/apple/foundationdb/pull/6264) | He Liu | 2,086 | 127 | +1,959 | Column-family sharded engine |
| Physical shards | [#7181](https://github.com/apple/foundationdb/pull/7181) | Yao Xiao | 1,861 | 0 | +1,861 | Physical-shard metadata/lifecycle |
| Physical shards | [#7408](https://github.com/apple/foundationdb/pull/7408) | Yao Xiao | 373 | 81 | +292 | Data-movement integration |
| Encryption at rest | [#9271](https://github.com/apple/foundationdb/pull/9271) | Ata E Husain Bohra | 1,546 | 361 | +1,185 | Configurable framework/KMS/EncryptKeyProxy |
| Encryption at rest | [#9394](https://github.com/apple/foundationdb/pull/9394) | Ata E Husain Bohra | 156 | 63 | +93 | TLog mutation encryption |
| Encryption at rest | [#9359](https://github.com/apple/foundationdb/pull/9359) | Yi Wu | 135 | 41 | +94 | Redwood encryption integration |
| Encryption-at-rest removal | [#12667](https://github.com/apple/foundationdb/pull/12667) | Gideon Glass (`gxglass`) | 481 | 15,769 | -15,288 | Deletes the experiment from `main` |
| Distributed consistency checker | [#11088](https://github.com/apple/foundationdb/pull/11088) | Zhe Wang | 180 | 11 | +169 | Distributed checker on the 7.1 release line |
| Consistency-checker urgent mode | [#11102](https://github.com/apple/foundationdb/pull/11102) | Zhe Wang | 413 | 118 | +295 | Parallel urgent verification |
| Storage audit | [#10631](https://github.com/apple/foundationdb/pull/10631) | Zhe Wang | 1,375 | 942 | +433 | Replica/metadata audit system |
| Backup V2 foundation | [#2642](https://github.com/apple/foundationdb/pull/2642) | Jingyu Zhou; Meng Xu | 1,692 | 830 | +862 | Pre-6.3 format/worker foundation |
| Partitioned-log restore | [#11901](https://github.com/apple/foundationdb/pull/11901) | Hao Fu | 2,410 | 86 | +2,324 | Consolidated 7.4 restore implementation |
| Version vectors | [#6566](https://github.com/apple/foundationdb/pull/6566) | Sreenath Bodagala | 29 | 18 | +11 | Early full-vector propagation prototype |
| Version vectors | [#11648](https://github.com/apple/foundationdb/pull/11648) | Sreenath Bodagala | 112 | 98 | +14 | Representative recovery hardening |
| Bulk load | [#11369](https://github.com/apple/foundationdb/pull/11369) | Zhe Wang | 3,069 | 116 | +2,953 | Core load orchestration/ingestion |
| Bulk dump | [#11780](https://github.com/apple/foundationdb/pull/11780) | Zhe Wang | 2,336 | 24 | +2,312 | Core dump orchestration |
| Range lock | [#11693](https://github.com/apple/foundationdb/pull/11693) | Zhe Wang | 1,507 | 26 | +1,481 | Exclusive range write blocking |
| S3 bulk transfer | [#11899](https://github.com/apple/foundationdb/pull/11899) | Michael Stack | 216 | 65 | +151 | Upload/download support for bulk workflows |
| Mutation checksums | [#11255](https://github.com/apple/foundationdb/pull/11255) | Zhe Wang | 999 | 132 | +867 | Mutation and accumulative checksums |
| Replica comparison | [#11235](https://github.com/apple/foundationdb/pull/11235) | Sreenath Bodagala | 245 | 64 | +181 | Read-time replica comparison |
| Flow/gRPC | [#11782](https://github.com/apple/foundationdb/pull/11782) | Vishesh Yadav | 762 | 11 | +751 | Core runtime integration |
| Flow/gRPC | [#11892](https://github.com/apple/foundationdb/pull/11892) | Vishesh Yadav | 586 | 47 | +539 | File-transfer service |
| Flow/gRPC | [#12023](https://github.com/apple/foundationdb/pull/12023) | Vishesh Yadav | 569 | 22 | +547 | TLS credentials and lifecycle/tests |
| TLS-only enforcement | [#9984](https://github.com/apple/foundationdb/pull/9984) | Sam Gwydir | 214 | 10 | +204 | Reject non-TLS connections |
| Encrypted backups | [#4233](https://github.com/apple/foundationdb/pull/4233) | Trevor Clinkenbeard | 1,095 | 144 | +951 | Foundational file/container encryption |
| Encrypted backups | [#12287](https://github.com/apple/foundationdb/pull/12287) | Akanksha Mahajan | 3 | 1 | +2 | Exposes key-file path in released flow; small hook into older core |
| Encrypted backups | [#12354](https://github.com/apple/foundationdb/pull/12354) | Akanksha Mahajan | 130 | 81 | +49 | Encryption metadata |
| Encrypted backups | [#12554](https://github.com/apple/foundationdb/pull/12554) | Akanksha Mahajan | 72 | 29 | +43 | `fdbbackup modify` support; backported as #12591 |
| Encrypted backups | [#12591](https://github.com/apple/foundationdb/pull/12591) | Akanksha Mahajan | 72 | 29 | +43 | 7.4 backport of #12554; duplicate change, not additive size |

## Attribution and uncertainty notes

1. **PR totals are not contributor totals.** The repository supports identifying commit authors and measuring the final PR diff, but not reliably assigning portions of that final diff to people. In particular, multi-author PRs may contain overlapping edits, rebases, conflict resolution, or generated files. The table therefore makes no per-author line attribution.
2. **A PR author is not necessarily the only contributor.** Multi-author rows use commit author metadata. Reviewers and issue/design contributors are not included because Git history does not support complete, consistent attribution for them.
3. **Large removal PRs are cross-feature.** #12435, #12583, and #12667 delete broad or accumulated code areas. Their negative totals are PR totals, not a measurement of one feature's original implementation or one person's authored lines.
4. **Redwood, RocksDB productionization, gray failure, and version vectors are campaigns, not atomic PRs.** The index provides the most useful major entry points found in official notes/history. It is not an assertion that those PRs contain every relevant line.
5. **Release notes are occasionally incomplete.** The 7.2 and 7.3 top-level notes are sparse, so this report also uses tagged documentation, current status declarations, and history. Absence from a release-note feature list is not treated as proof that code was absent.
6. **Current-main deletion is not retroactive.** “Removed” means absent from the 2026-08-21 `main` snapshot. It does not erase the code from a historical 7.1/7.3/7.4 binary or promise that a release branch has the same status.
7. **7.4 maturity is especially time-sensitive.** The repository contains 7.4 release notes and tags, but the current README has not added 7.4 to its stable-version table and GitHub labels 7.4.6 pre-release. The report preserves the feature-level supported/experimental labels while avoiding a blanket production claim for the release line.

## Primary source index

- Official release notes: [7.0](https://apple.github.io/foundationdb/release-notes/release-notes-700.html), [7.1](https://apple.github.io/foundationdb/release-notes/release-notes-710.html), [7.2](https://apple.github.io/foundationdb/release-notes/release-notes-720.html), [7.3](https://apple.github.io/foundationdb/release-notes/release-notes-730.html), [7.4](https://apple.github.io/foundationdb/release-notes/release-notes-740.html)
- Current lifecycle evidence: [feature status](https://github.com/apple/foundationdb/blob/29a1592d8b9e867d8b20ec58d322cab0e9052283/design/feature-status.md), [experimental feature matrix](https://github.com/apple/foundationdb/blob/29a1592d8b9e867d8b20ec58d322cab0e9052283/documentation/sphinx/source/experimental-features.rst), [stable-version table](https://github.com/apple/foundationdb/blob/29a1592d8b9e867d8b20ec58d322cab0e9052283/README.md), [7.4.6 GitHub release](https://github.com/apple/foundationdb/releases/tag/7.4.6)
- Architecture/operation guides: [Redwood](https://apple.github.io/foundationdb/redwood.html), [TSS](https://apple.github.io/foundationdb/tss.html), [perpetual wiggle](https://apple.github.io/foundationdb/perpetual-storage-wiggle.html), [special keys](https://apple.github.io/foundationdb/special-keys.html), [global configuration](https://apple.github.io/foundationdb/global-configuration.html), [request tracing](https://apple.github.io/foundationdb/request-tracing.html), [automatic idempotency](https://apple.github.io/foundationdb/automatic-idempotency.html), [GetMappedRange](https://github.com/apple/foundationdb/wiki/Everything-about-GetMappedRange), [storage audit](https://apple.github.io/foundationdb/auditstorage.html), [bulk load](https://apple.github.io/foundationdb/bulkload-user.html), [bulk dump](https://apple.github.io/foundationdb/bulkdump.html), [range lock](https://apple.github.io/foundationdb/rangelock.html)
- Design/history documents: [Data Distributor internals](https://github.com/apple/foundationdb/blob/29a1592d8b9e867d8b20ec58d322cab0e9052283/design/data-distributor-internals.md), [V2 partitioned-log backup](https://github.com/apple/foundationdb/blob/29a1592d8b9e867d8b20ec58d322cab0e9052283/design/backup_v2_partitioned_logs.md), [file-level backup encryption](https://github.com/apple/foundationdb/blob/29a1592d8b9e867d8b20ec58d322cab0e9052283/design/file-level-encryption-backup.md), [historical 7.3 tenants](https://github.com/apple/foundationdb/blob/7.3.0/documentation/sphinx/source/tenants.rst), [historical 7.3 encryption-at-rest design](https://github.com/apple/foundationdb/blob/7.3.0/design/encryption-data-at-rest.md)
- Implementation evidence: the directly linked GitHub PRs and commit above, cross-checked against the local repository history at the pinned snapshot.
