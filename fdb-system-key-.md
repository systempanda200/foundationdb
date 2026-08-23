# FoundationDB System Key Space: Formats, Functions, and Ownership

Research snapshot: FoundationDB `main` at commit `29a1592d8b9e867d8b20ec58d322cab0e9052283` (2026-08-22).

## Executive summary

This report interprets “system K” as FoundationDB's internal **system key space**: keys beginning with byte `0xFF`, principally the stored half-open range `[\xff, \xff\xff)`. This range is not one uniform database. It is a collection of internal schemas that collectively encode:

- shard placement and in-progress data movement;
- storage-server membership, log tags, topology, and process classes;
- cluster configuration, exclusions, failure declarations, and data-distribution controls;
- recovery, coordinator, version, database-lock, and cluster-identity state;
- Change Data Capture (CDC) registrations and retention watermarks;
- backup, disaster-recovery, restore, bulk-load, bulk-dump, and range-lock workflows;
- runtime global configuration and transaction-tag throttling;
- operational metadata such as client transaction profiles, consistency-scan state, time-to-version samples, storage wiggle state, audits, and idempotency results.

All system rows are durably persisted on storage servers. Two processing planes are interleaved within that key range:

1. **Transaction-state metadata.** System mutations outside `[\xff\x02, \xff\x03)` are conservatively ordered as metadata by the resolvers. The specific families recognized by `ApplyMetadataMutation` are additionally materialized into an in-memory transaction-state store on every commit proxy and logged with transaction-state tags so recovery can reconstruct the same state. These keys drive the transaction system itself: shard maps, configuration, server registrations, locks, CDC routing, and similar metadata. Other `\xff/...` families are resolver-ordered but remain ordinary stored system rows.
2. **Ordinary storage-server-backed system data.** Keys in `[\xff\x02, \xff\x03)` bypass the transaction-state store. They are stored and read through storage servers like ordinary key-value data, although access is restricted. Backup logs, client profiles, timekeeper samples, tag throttles, and other potentially larger operational records live here.

The distinction is architectural, not cosmetic. A key at `\xff/foo` can change commit-proxy routing or recovery state, while a nearby key at `\xff\x02/foo` may simply be durable operational data. The authoritative implementation of that split is [SystemData.cpp](fdbclient/SystemData.cpp), [ApplyMetadataMutation.cpp](fdbserver/logsystem/ApplyMetadataMutation.cpp), and [transaction-state-store.md](design/transaction-state-store.md).

System-key encodings are **internal wire/storage formats, not a supported user API**. Many values begin with a protocol version and are decoded with `BinaryReader(IncludeVersion())` or `ObjectReader(IncludeVersion())`. Some key families use raw binary UIDs, big-endian versions for sort order, versionstamps, the FoundationDB Tuple layer, or key-range-map (KRM) boundary rows. Correct inspection therefore requires the matching decoder from the same source revision. Manually writing these keys can corrupt placement metadata, break recovery, retain unbounded TLog history, or take the database offline.

## Scope and terminology

### Namespace boundaries

| Range or key | Meaning |
|---|---|
| `[, \xff)` | Normal user key space (`normalKeys`) |
| `[\xff, \xff\xff)` | Stored internal system key space (`systemKeys`) |
| `[\xff\x02, \xff\x03)` | Non-transaction-state system data (`nonMetadataSystemKeys`) |
| `[\xff\xff, \xff\xff\xff)` | Client-facing special key space (`specialKeys`); usually synthesized or translated, not ordinary stored system data |
| `\xff\xff/...` private mutations that are not saved | Also used for private server-directed mutations after commit-proxy transformation; these are not client-visible stored rows |
| `\xff/metadataVersion` | Deliberate exception: readable without enabling ordinary system-key reads |

The declaration comment for `nonMetadataSystemKeys` in [SystemData.h](fdbclient/include/fdbclient/SystemData.h) says `[FF][00]` to `[FF][01]`, but the definition in [SystemData.cpp](fdbclient/SystemData.cpp) and the transaction-state-store design both use `[\xff\x02, \xff\x03)`. The definition and behavior are authoritative; the header comment is stale.

### Access and safety

Transactions normally need:

- `READ_SYSTEM_KEYS` to read system keys, or `ACCESS_SYSTEM_KEYS` to read and write them;
- `READ_LOCK_AWARE` or `LOCK_AWARE` when the database may be locked;
- the appropriate management API or special-key façade rather than direct writes.

The public developer guide reserves **every key beginning with `0xFF`** for internal use. See [developer-guide.rst](documentation/sphinx/source/developer-guide.rst), [special-keys.rst](documentation/sphinx/source/special-keys.rst), and [special-key-space.md](design/special-key-space.md).

### Encoding notation used below

| Notation | Meaning |
|---|---|
| `<raw K>` | Bytes are appended directly, with no delimiter or length field supplied by this schema |
| `<BW(T)>` | `BinaryWriter` serialization of `T`; `Unversioned`, `IncludeVersion`, or `AssumeVersion` is stated where material |
| `<OW(T)>` | `ObjectWriter::toValue(T, IncludeVersion())`, decoded by `ObjectReader` |
| `<Tuple(...)>` | FoundationDB Tuple-layer encoding |
| `<BE64(n)>` | 64-bit big-endian integer, chosen so byte ordering matches numeric ordering |
| `<VS>` | FoundationDB versionstamp, normally ten bytes in keys and twelve bytes as the logical Versionstamp value |
| KRM | Key-range-map encoding: each stored row is a boundary; its value governs the range until the next boundary |

“UID” is FoundationDB's 128-bit `UID`. Unless a section explicitly says Tuple, a UID suffix produced by `BinaryWriter(Unversioned())` is raw binary serialization, not its 32-character hexadecimal display string.

## Functional index

| Functionality | Principal stored prefixes | Persistence plane | Primary consumers |
|---|---|---|---|
| Shard placement | `\xff/keyServers/`, `\xff/serverKeys/` | Transaction-state metadata | Commit proxies, data distributor, storage servers |
| Data moves, checkpoints, audits | `\xff/dataMoves/`, `\xff/checkpoint/`, `\xff/audits/`, `\xff/auditRanges/`, `\xff/auditServers/` | Stored system rows; resolver-ordered; checkpoint commands are privatized | Data distributor, storage servers, audit roles |
| Server membership and routing | `\xff/serverList/`, `\xff/serverTag/`, `\xff/serverTagHistory/`, `\xff/tagLocalityList/` | Transaction-state metadata | Recovery, commit proxies, TLogs, storage servers |
| TSS and storage metadata | `\xff/tss/`, `\xff/tssQ/`, `\xff/tssMismatch/`, `\xff/serverMetadata/` | Mixed | Clients, storage servers, cluster controller |
| Data-distribution controls | `\xff/dataDistributionMode`, `\xff/moveKeysLock/`, `\xff\x02/ddconfig/`, maintenance and wiggle keys | Mixed stored control state | Data distributor and management APIs |
| Cluster configuration | `\xff/conf/` | Transaction-state metadata | Recovery and cluster controller |
| Worker/process registry | `\xff/worker/`, `\xff/processClass/` | Stored system rows; watched by cluster controller | Cluster controller and management APIs |
| Cluster identity and recovery | coordinator/log/version/epoch/cluster ID keys | Mixed | Coordinators, recovery, cluster controller |
| Storage-server broadcast controls | `\xff/globals/` translated to `\xff\xff/globals/` | Private mutations | All or selected storage servers |
| Database lock and metadata cache token | `\xff/dbLocked`, `\xff/metadataVersion`, `\xff/mustContainSystemMutations` | Transaction-state metadata | Commit proxies, resolvers, clients |
| Native CDC | `\xff/cdc/`, `\xff\x02/cdc/` | Mixed | Commit proxies, TLogs, CDC proxies, clients |
| Global configuration | `\xff/globalConfig/` | Stored snapshot/history; resolver-ordered | GRV proxies, cluster controller, all clients/processes |
| Backup and DR | `\xff/logRanges/`, `\xff\x02/blog/`, agent subspaces, partition maps | Mixed | Backup agents, backup workers, commit proxies |
| Restore and mutation application | `\xff/applyMutations*`, `\xff\x02/alog/` | Mixed | Restore agents, commit proxies, storage servers |
| Bulk load/dump and range locks | `\xff/bulkLoad*`, `\xff/bulkDump*`, `\xff/rangeLock*` | Mixed: stored job KRMs; range locks also in transaction state | Data distributor, storage servers, management API |
| Tag throttling | `\xff\x02/throttledTags/` | Storage-server-backed | Ratekeeper, clients, management API |
| Client profiling and latency bands | `\xff\x02/fdbClientInfo/`, `\xff\x02/latencyBandConfig` | Storage-server-backed | Clients, status, cluster controller |
| Consistency scanning and timekeeper | `\xff/consistencyScanState`, `\xff\x02/timeKeeper/`, related flags | Mixed | Consistency scan, cluster controller, backup tools |
| Automatic idempotency | `\xff\x02/idmp/`, `\xff\x02/idmpExpiredVersion` | Storage-server-backed | Native client and idempotency cleaner |

## 1. Shard placement and storage-server ownership

FoundationDB encodes the authoritative shard map twice: once from key ranges to server teams and once from each server to its owned ranges. The two maps are maintained together during movement.

### `keyServers`: user range to source/destination team

**Format**

```text
key   = \xff/keyServers/<raw shard-begin-key>
value = IncludeVersion(
          vector<UID> sources,
          vector<UID> destinations
        )
```

Current deployments may instead encode `vector<Tag>` pairs, or the newer shard-location form:

```text
IncludeVersion(vector<UID> sources,
               vector<UID> destinations,
               UID sourcePhysicalShardId,
               [UID destinationPhysicalShardId])
```

This is a KRM. A row at `\xff/keyServers/k` describes the placement beginning at user key `k` until the next boundary row. Empty destination vectors mean there is no move in progress; non-empty destinations are the receiving team. Protocol-version gates distinguish UID, Tag, and physical-shard-ID encodings. The nested range `\xff/keyServers/\xff/keyServers/...` exists because the mapped key itself can begin with the `keyServers` prefix.

**Purpose and lifecycle**

Commit proxies use this map to route mutations; the data distributor reads and updates it while starting and finishing moves; recovery reconstructs it in the transaction-state store. The map is not an observational cache—it is authoritative routing state. See [SystemData.h](fdbclient/include/fdbclient/SystemData.h), [SystemData.cpp](fdbclient/SystemData.cpp), [ApplyMetadataMutation.cpp](fdbserver/logsystem/ApplyMetadataMutation.cpp), and [MoveKeys.cpp](fdbserver/core/MoveKeys.cpp).

### `serverKeys`: server to owned ranges

**Format**

```text
key   = \xff/serverKeys/<BW(UID serverId)>/<raw shard-begin-key>
value = ""                    # unassigned / KRM boundary sentinel
      | "1"                   # legacy assigned range
      | "3"                   # legacy assigned but known-empty range
      | IncludeVersion(UID dataMoveId)  # current format
```

The current `dataMoveId` is overloaded metadata. Its first 64 bits identify the physical shard. In the second 64 bits, the low byte records `DataMoveType` and the next byte records `DataMovementReason`; special constants represent an anonymous legacy shard, an empty assignment, or an unassignment.

**Purpose and lifecycle**

Each per-server KRM tells a storage server which key ranges it owns and whether a range is being assigned or removed. Commit proxies transform relevant metadata changes into server-tagged private mutations so the affected storage servers update their durable local ownership state. The paired `keyServers` and `serverKeys` transitions allow a move to expose source and destination responsibility without losing routing correctness.

## 2. Data movement records, checkpoints, audits, and storage metadata

These families hold the control and progress records surrounding placement changes rather than the placement boundaries themselves.

### Data-move records

**Format**

```text
\xff/dataMoves/<BW(UID dataMoveId)> = <OW(DataMoveMetaData)>
```

**Purpose**

`DataMoveMetaData` describes an active movement, including its range, participating teams, and move identity. Data distribution correlates it with the shard IDs encoded in `keyServers` and `serverKeys`. It is also the source of bulk-load intent for data moves whose `DataMoveType` is logical or physical bulk load.

### Checkpoint requests

**Format**

```text
\xff/checkpoint/<BW(UID checkpointId)> = <OW(CheckpointMetaData)>
```

**Purpose**

The metadata names source storage servers and checkpoint parameters. `ApplyMetadataMutation` looks up each source server's log tag and emits a private copy of the checkpoint mutation only to those servers. Thus the system row is both durable control metadata and the input to targeted server commands.

### Audit state and progress

**Format**

```text
\xff/audits/<u8 auditType>/<BE64(auditId.first)> = <OW(AuditStorageState)>

\xff/auditRanges/<u8 auditType>/<BE64(auditId.first)>/<range-boundary...>
    = <OW(AuditStorageState)>

\xff/auditServers/<u8 auditType>/<BE64(auditId.first)>/
                 <BE64(serverId.first)>/<progress-suffix...>
    = <OW(AuditStorageState)>
```

The ID encoders currently use only `UID::first()` for the sortable audit and server portions. Slash bytes delimit the components. Range- and server-oriented subspaces allow an audit to partition its progress.

**Purpose**

The top-level row records the audit's overall state. The range and server maps record assigned work, progress, errors, and completion at finer granularity. These records let storage audits resume and expose results across role failure. Audit logic is in [AuditUtils.cpp](fdbclient/AuditUtils.cpp) and its callers; serializers are in [SystemData.cpp](fdbclient/SystemData.cpp).

### Per-storage-server metadata

**Format**

```text
\xff/serverMetadata/<Tuple(UID storageInterfaceId)> = <OW(StorageMetadataType)>
\xff\x02/serverMetadataChanges                    = <change token>
```

**Purpose**

The map stores persistent metadata associated with a storage interface. The cluster controller watches the separate change key and refreshes its view when any map entry changes. The change key is a notification token, not the metadata itself.

## 3. Server registry, log tags, and locality topology

### Storage-server registry

**Format**

```text
\xff/serverList/<BW(UID serverId)> = <OW(StorageServerInterface)>
```

The object includes the server's endpoints, locality, readiness, TSS pairing, and other interface fields. The writer explicitly sets the object-serializer protocol flag.

**Purpose and lifecycle**

A storage server is inserted before shards are assigned to it and removed only after responsibility has been drained or the role must be killed. Recovery, management/status paths, data distribution, and the transaction system use the registry to discover durable storage roles.

### Storage log tags and history

**Format**

```text
\xff/serverTag/<BW(UID serverId)> = IncludeVersion(Tag)
\xff/serverTagConflict/<BW(Tag)>  = sentinel/conflict value

\xff/serverTagHistory/<BW(UID serverId)><VS> = IncludeVersion(Tag)
```

History keys are created with `SetVersionstampedKey`. The last ten key bytes are the commit version and batch index, so entries sort chronologically per server. `serverTagHistoryRangeBefore()` can select the applicable tag history before a version.

**Purpose**

Tags determine which TLog mutation stream a storage server consumes. The conflict keys serialize tag allocation. History preserves older tag assignments across data-center migration so recovery and historical mutation routing can resolve the correct stream.

### Tag-locality and data-center state

**Format**

```text
\xff/tagLocalityList/<BW(Optional<Value> dcId)> = IncludeVersion(int8 locality)
\xff\x02/datacenterReplicas/<BW(Optional<Value> dcId)> = IncludeVersion(int replicas)
\xff\x02/tLogDatacenters/<BW(Optional<Value> dcId)> = ""
\xff/primaryDatacenter = <raw dcId or empty>
```

The optional data-center ID uses `AssumeVersion(currentProtocolVersion())` in the key codec. The replica counts and tag-locality values are versioned binary values; the TLog data-center row is an existence marker.

**Purpose**

These keys map data centers to tag localities, record replica counts, enumerate data centers that currently host TLogs, and publish the cluster controller's primary data center. They connect region configuration to concrete log and storage routing.

## 4. Testing Storage Servers (TSS)

**Format**

```text
\xff/tss/<TupleCodec(UID primaryStorageId)> = <TupleCodec(UID tssId)>
\xff/tssQ/<BW(UID tssId)>                   = ""

\xff/tssMismatch/<Tuple(tssStorageId, timestamp, mismatchUid)>
    = <TraceEvent-formatted string>
```

The mapping uses `KeyBackedMap<UID, UID>`, whose UID codec tuple-wraps the binary UID. The quarantine key uses a different raw `BinaryWriter` UID format. This is a useful example of why a common-looking `<UID>` suffix cannot be decoded by appearance alone.

**Purpose and lifecycle**

The mapping pairs a shadow TSS with the real storage server whose replies it validates. Commit proxies privatize mapping mutations to the relevant storage server. A quarantine marker keeps a mismatching TSS alive but isolated long enough to preserve diagnostic information. Detailed mismatch rows are appended by the client-side mismatch handler and can be reported through status tooling.

Sources: [TSSMappingUtil.cpp](fdbserver/core/TSSMappingUtil.cpp), [DatabaseContext.cpp](fdbclient/DatabaseContext.cpp), [MoveKeys.cpp](fdbserver/core/MoveKeys.cpp), and [storageserver.cpp](fdbserver/storageserver/storageserver.cpp).

## 5. Data-distribution controls, custom range policy, and storage wiggle

### Move-keys lock and operating mode

**Format**

```text
\xff/moveKeysLock/Owner = <BW(UID owner)>
\xff/moveKeysLock/Write = <lock-generation/write token>
\xff/dataDistributionMode = Unversioned(int)
\xff\x02/rebalanceDDIgnored = <legacy empty/"on" marker or one-byte bit mask>
```

The stored data-distribution mode is a binary `int`; the management special-key layer translates textual `0`, `1`, and `2` into it. The meanings are disabled, enabled, and security mode (ordinary data moves disabled while audit work remains possible). An absent mode is reported as `-1` by the façade and treated as enabled. The rebalance value is backward compatible with empty/`"on"` meaning “ignore all”; otherwise its first byte is interpreted as the `NONE`, `REBALANCE_DISK`, `REBALANCE_READ`, or `ALL` bit mask.

**Purpose**

Any actor changing configuration or data-distribution metadata must own the move-keys lock and update its write key. The lock prevents independent actors from concurrently mutating shard state; an ownership change causes data distribution to restart. The mode and rebalance keys are operator controls.

### Per-range data-distribution configuration

**Format**

```text
root = \xff\x02/ddconfig/

root + <Tuple("userRangeConfig")> + <Tuple(raw user boundary key)>
    = <OW(DDRangeConfig)>

root + <Tuple("_changeTrigger")> = <versionstamp>
```

`userRangeConfig` is a `KeyBackedRangeMap`. Each `DDRangeConfig` contains optional `replicationFactor` and `teamID`. An omitted field inherits the preceding range's effective value; the next boundary ends the interval. Ranges with different team IDs must be placed on different storage teams, while equal IDs merely allow co-location.

**Purpose**

This is the durable schema for user-selected per-range placement overrides. The versionstamped trigger wakes consumers after configuration changes. See [DataDistributionConfig.h](fdbclient/include/fdbclient/DataDistributionConfig.h).

### Maintenance and healthy-zone state

**Format**

```text
\xff\x02/healthyZone = IncludeVersion(Key zoneId, Version expiryOrVersion)
\xff\x02/healthyZoneStartVersion = <Version>
```

The special zone name `IgnoreSSFailures` represents the operator mode that suppresses data distribution for storage-server failures. The start-version key makes the maintenance interval durable across actor restart.

**Purpose**

These keys coordinate maintenance windows and failure suppression so the data distributor does not immediately undo intentional maintenance or overreact to a known outage.

### Perpetual storage wiggle

**Format**

```text
\xff/conf/perpetual_storage_wiggle          = <text integer speed/on-off>
\xff/conf/perpetual_storage_wiggle_locality = <text locality selector>

# Legacy, retained for upgrade/downgrade compatibility
\xff/storageWiggleID/{primary|remote}/<Tuple(UID)> = <OW(StorageWiggleValue)>
\xff/storageWiggleStats/{primary|remote}            = <OW(StorageWiggleMetrics)>

# Current (7.3+)
\xff/storageWiggle/{primary|remote}/<Tuple(fieldName)> = <typed KeyBacked value>
```

The current `StorageWiggleData` schema includes a `storageWiggleDelay` field and uses KeyBacked properties/maps. The exact type of each field is defined in [StorageWiggleMetrics.h](fdbclient/include/fdbclient/StorageWiggleMetrics.h).

**Purpose**

Perpetual wiggle continuously moves data off one storage process at a time to exercise replacement and migrate storage engines. The keys persist the chosen process, progress/statistics, delay, and configuration across data-distributor restarts.

## 6. Cluster configuration, exclusions, and declared failures

### Configuration key-value map

**Format**

```text
\xff/conf/<ASCII option name> = <usually ASCII value; structured fields use their documented parser>
```

`DatabaseConfiguration::setInternal()` recognizes these current categories:

| Category | Option names |
|---|---|
| Role counts | `commit_proxies`, `grv_proxies`, legacy `proxies`, `resolvers`, `logs`, `log_routers`, `remote_logs`, `tss_count`, `range_partitioned_backup_workers` |
| Automatic role sizing | `auto_commit_proxies`, `auto_grv_proxies`, `auto_resolvers`, `auto_logs` |
| Replication | `storage_replicas`, `log_replicas`, `log_anti_quorum`, `storage_replication_policy`, `log_replication_policy`, `remote_log_replicas`, `remote_log_policy`, `repopulate_anti_quorum` |
| Engines and log behavior | `storage_engine`, `tss_storage_engine`, `log_engine`, `log_version`, `log_spill`, `storage_migration_type` |
| Regions | `usable_regions`, `regions` |
| Backup roles | `backup_worker_enabled`, `range_partitioned_backup_worker_enabled` |
| Storage wiggle | `perpetual_storage_wiggle`, `perpetual_storage_wiggle_locality`, `perpetual_storage_wiggle_engine` |
| Initialization | `initialized` |

Most simple numeric values are decimal text. Replication policies and regions have dedicated parsers. Configuration mutations set `confChange` in `ApplyMetadataMutation`, causing transaction-system recovery so the new role layout and durability policy take effect.

### Exclusions and failures

**Format**

```text
\xff/conf/excluded/<IP or IP:port>              = ""
\xff/conf/excluded                              = <change token>
\xff/conf/excluded_locality/<locality selector> = ""
\xff/conf/excluded_locality                     = <change token>

\xff/conf/failed/<IP or IP:port>                = ""
\xff/conf/failed                                = <change token>
\xff/conf/failed_locality/<locality selector>   = ""
\xff/conf/failed_locality                       = <change token>
```

**Purpose**

Exclusions instruct the cluster to evacuate matching processes so they can be removed safely. Failed declarations tell the cluster not to wait for matching processes to return. The adjacent version/change keys are watch targets so consumers can notice set changes without scanning continuously. The management special-key layer performs safety validation and translates human-readable operations into these rows.

## 7. Worker registry, process classes, and cluster initialization

### Worker and process-class records

**Format**

```text
\xff/worker/<BW(StringRef processId)> = IncludeVersion(ProcessData)

\xff/processClass/<BW(StringRef processId)> = IncludeVersion(ProcessClass)
\xff/processClassChanges                  = <change token>
\xff/processClassChangesVersion           = "1"
```

**Purpose**

The worker map records process identity, addresses, locality, and role-recruitment information. The process-class map records operator-assigned class and source. The change key wakes the cluster controller; the `"1"` value is a schema/version marker used by class-management code.

### Initialization and durable cluster identity

**Format**

```text
\xff/init_id      = <UID display string>
\xff/clusterIdKey = IncludeVersion(UID)
```

**Purpose and caveat**

`init_id` is a transactionally chosen token used while initializing cluster configuration, preventing concurrent initializers from both believing they created the database. `clusterIdKey` is the durable cluster identifier stored on storage servers in 7.2 and later. The source comment explicitly distinguishes it from historical `\xff/clusterId`, which lived in the transaction-state store in 7.1.

## 8. Coordinators, log-system recovery, and version controls

**Format**

```text
\xff/coordinators         = <raw ClusterConnectionString text>
\xff/previousCoordinators = <raw prior ClusterConnectionString text>

\xff/logs = IncludeVersion(
    vector<pair<UID, NetworkAddress>> currentLogs,
    vector<pair<UID, NetworkAddress>> oldLogs)

\xff/minRequiredCommitVersion = Unversioned(Version)
\xff/versionEpoch             = Unversioned(int64 microsecondsSinceUnixEpoch)
\xff/primaryDatacenter        = <raw dcId or empty>
```

**Purpose and lifecycle**

- `coordinators` mirrors the active coordinator connection string inside transactional state. `previousCoordinators` permits safe transition and cleanup after a coordinator change.
- `logs` publishes the durable log-system endpoints needed to recover current and older log generations.
- `minRequiredCommitVersion` forces recovery to begin above a floor. Restore/DR code uses it to prevent newly generated versions from colliding with versions already represented in restored data.
- `versionEpoch` maps the version timeline to wall-clock epoch microseconds and can be changed through the management API, forcing transaction-system restart.
- `primaryDatacenter` publishes the cluster controller's current DC choice.

The declaration comment calls the fourth key `\xff/versionEpochKey`; the implemented key is `\xff/versionEpoch`. See [ClusterRecovery.cpp](fdbserver/clustercontroller/ClusterRecovery.cpp), [LogSystem.cpp](fdbserver/logsystem/LogSystem.cpp), and [SystemData.cpp](fdbclient/SystemData.cpp).

## 9. Storage-server broadcast and private control mutations

These are commands encoded as system mutations rather than durable lookup tables.

**Format and transformation**

```text
public mutation key             private mutation delivered to storage servers
\xff/globals/lastEpochEnd       \xff\xff/globals/lastEpochEnd
\xff/globals/killStorage        \xff\xff/globals/killStorage
\xff/globals/rebootWhenDurable  \xff\xff/globals/rebootWhenDurable
\xff/globals/primaryLocality    \xff\xff/globals/primaryLocality
\xff/globals/fastLoggingEnabled \xff\xff/globals/fastLoggingEnabled
```

`ApplyMetadataMutation` prefixes the public key with another `\xff`, attaches all storage-server tags (or all tags except a safe locality for `killStorage`), and writes the resulting private mutation to TLogs.

**Purpose**

| Key | Value and effect |
|---|---|
| `lastEpochEnd` | `Unversioned(Version rollbackVersion)`; every storage server rolls back speculative state from the ended master epoch if necessary. A log-protocol marker is emitted first. |
| `killStorage` | `Unversioned(int8 safeLocality)`; delivered outside the safe locality, causing recipient storage roles to terminate during forced recovery. |
| `rebootWhenDurable` | Empty; each recipient records the mutation version and reboots after that version becomes durable. |
| `primaryLocality` | `Unversioned(int8 locality)`; storage servers persist the new primary locality. |
| `fastLoggingEnabled` | A broadcast slot used by a workload; no non-test private-key consumer was found in this snapshot, so it should be treated as dormant/test instrumentation. |

The `\xff\xff` forms here should not be confused with special-key-space queries. They are internal mutation messages interpreted by server code such as [storageserver.cpp](fdbserver/storageserver/storageserver.cpp).

## 10. Database lock, metadata version, and commit guards

### Database lock

**Format**

```text
\xff/dbLocked = <10-byte commit versionstamp><BW(UID lockOwner)>
```

The value is written with `SetVersionstampedValue`: a ten-byte placeholder is replaced by the commit version, followed by the 16-byte owner UID. The four-byte offset trailer supplied to the atomic mutation is not stored.

**Purpose**

Commit proxies and resolvers cache the lock state. A normal transaction conflicts/fails while the key is present unless it is lock-aware. The owner UID makes unlock conditional and protects backup/restore workflows from another operator's unlock. Lock creation adds a write conflict over the normal key space so it cannot race with application commits.

### Metadata version

**Format**

```text
\xff/metadataVersion = <10-byte Versionstamp: Version + batch number>
write operand         = 14 zero bytes, used with SetVersionstampedValue
```

**Purpose**

Applications can atomically change this token with rarely changing application metadata and invalidate distributed caches when a later GRV response reports a new token. The 14-byte atomic operand is a ten-byte placeholder followed by the four-byte versionstamp offset; only the resulting ten-byte stamp is stored. Unlike other system keys, it is readable without `READ_SYSTEM_KEYS`; the transaction API validates its exact write form. It is held in transaction-system state and propagated with read-version replies rather than requiring a storage-server read. See [metadata-version.md](design/metadata-version.md).

### `mustContainSystemMutations`

**Format**

```text
\xff/mustContainSystemMutations = <non-empty enable marker>
```

**Purpose**

When present and non-empty, the commit proxy turns an otherwise committed transaction into a conflict unless it contains at least one mutation at or above `nonMetadataSystemKeys.end` (`\xff\x03`). This is an internal guard used when the system needs commits to carry transaction-state mutations. No public management surface was found; it should not be set manually.

## 11. Native Change Data Capture (CDC)

Native CDC spans both persistence planes because routing metadata must be immediately available to commit proxies, while acknowledgement watermarks can live on storage servers.

### Stream identity and range registration

**Format**

```text
\xff/cdc/name/<raw streamName>       = IncludeVersion(CDCStreamId uint64)
\xff/cdc/maxStreamId                 = IncludeVersion(CDCStreamId uint64)
\xff/cdc/keys/<BW(CDCStreamId)>      = IncludeVersion(KeyRange)
```

**Purpose**

The name map provides a durable operator-facing identity, the maximum ID allocates monotonically increasing stream IDs, and the keys map fixes one half-open user range per stream. Stream IDs, not names, are the durable identity.

### Tag history and proxy ownership

**Format**

```text
\xff/cdc/tagHistory/<BW(streamId)><BE64(version)><BW(Tag)> = ""
\xff/cdc/retiredTagPop/<BW(Tag)>                           = ""
\xff/cdc/proxies/<BW(streamId)><BW(UID proxyId)>           = ""
\xff/cdc/proxyAssignmentChange                            = <change token>
```

**Purpose**

Tag-history rows say which CDC TLog tag covers a stream from a given version. Big-endian versions make chronological range scans possible. Retired-tag markers coordinate final log popping after no active stream needs a tag. Proxy rows persist stream ownership so a failed CDC proxy can be replaced; the change key wakes assignment consumers.

### Retention watermarks

**Format**

```text
\xff\x02/cdc/minVersion/<BW(streamId)> = IncludeVersion(Version)
\xff\x02/cdc/retiredTagPopVersion/<BW(Tag)> = IncludeVersion(Version)
```

Initial registration may write `minVersion` through a versionstamped value operand; ordinary updates store the acknowledged version. These watermarks determine how far CDC-tagged TLog data may be popped.

**Operational meaning**

Commit proxies match user mutations to registered stream ranges and attach CDC tags. CDC proxies read those TLog streams and serve consumers. A slow or abandoned consumer can retain log history indefinitely until it advances or the stream is removed. The current design is explicitly behind `ENABLE_NATIVE_CDC`, disabled by default, and does not claim a stable external protocol. See [cdc.md](design/cdc.md), [NativeCdcInternal.h](fdbclient/NativeCdcInternal.h), and [ApplyMetadataMutation.cpp](fdbserver/logsystem/ApplyMetadataMutation.cpp).

## 12. Global configuration distribution

Global configuration is a runtime, eventually consistent broadcast mechanism distinct from recovery-triggering `\xff/conf/` configuration.

**Format**

```text
\xff/globalConfig/k/<raw logicalName> = <Tuple(single supported value)>

\xff/globalConfig/h/<VS> = <OW(VersionHistory)>
  where VersionHistory contains the logical SetValue/ClearRange mutations

\xff/globalConfig/v = <versionstamped value>
```

Supported tuple elements currently include UTF-8 string, integer, Boolean, float, double, and versionstamp. The special-key write surface is `\xff\xff/global_config/...`; `GlobalConfig::applyChanges()` translates it to these three stored families.

**Purpose and lifecycle**

The `k/` map is the latest complete state. The versionstamped `h/` log lets the cluster controller propagate incremental changes in `ServerDBInfo`; `v` is the latest-change watch/version token. A client that falls behind the retained history refreshes the entire `k/` range. Consumers cache decoded values in memory and receive callbacks on change.

Current uses include client transaction profiling limits, transaction-tag sampling, and visibility sampling. See [GlobalConfig.cpp](fdbclient/GlobalConfig.cpp) and [global-configuration.rst](documentation/sphinx/source/global-configuration.rst).

## 13. Backup mutation routing and backup-agent state

### V1 log-range routing

**Format**

```text
\xff/logRanges/<BW(UID logUid)><raw source-range-begin>
    = IncludeVersion(pair<Key end, Key destinationPrefix>)
```

This is a per-backup KRM. It tells commit proxies to duplicate mutations in `[begin, end)` under a destination prefix. The materialized backup log rows normally live under:

```text
\xff\x02/blog/...   # backup mutation log
\xff\x02/alog/...   # mutations staged for restore/application
\xff\x02/rlog/...   # restore-validation target prefix
```

The detailed `blog`/`alog` suffix is constructed by backup code from destination UID, commit version, part, and source key; it is intentionally not centralized as one public schema in `SystemData.h`.

**Purpose**

`ApplyMetadataMutation` converts the log-range map into an in-memory range map used while routing committed mutations. This is the original backup design: duplicate changes into storage-server-backed system data, then have backup agents upload them. `\xff/backupDataFormat = "4"` records the current format generation; `\xff/backupEnabled` is a pre-API-300 legacy flag.

### File backup and restore agent roots

**Format**

```text
\xff\x02/backup-agent/
\xff\x02/restore-agent/
\xff\x02/db-backup-agent/
\xff\x02/backupstatus/
```

These are KeyBacked/TaskBucket schemas. Common layout includes:

```text
<root>tag->uid/<Tuple(tag string)> = <Tuple(UID, abortedFlag)>
<root>uid->config/<BW(UID)><Tuple(propertyName)> = <property codec value>
```

Each job subspace also contains TaskBucket tasks/futures and maps/sets whose exact tuple suffixes come from `KeyBackedTypes`. Important file-backup properties include state, ranges, container configuration, snapshot interval and target versions, range-file and dispatch maps, byte/file counts, worker progress, mutation-log type, incremental/stop flags, and BulkDump integration. Restore properties include state, source container, add/remove prefixes, target versions, restore-range set, file sets, byte/block counts, mutation-log mode, and BulkLoad integration.

The DR agent root similarly stores job configuration, state transitions, task/future queues, source-log identities, apply progress, errors, and per-range work. Because property names are produced by `__FUNCTION__` and tuple packing, the source classes—not a hand-maintained literal list—are authoritative. See [BackupAgent.h](fdbclient/include/fdbclient/BackupAgent.h), [FileBackupAgent.cpp](fdbclient/FileBackupAgent.cpp), [DatabaseBackupAgent.cpp](fdbclient/DatabaseBackupAgent.cpp), and [BackupAgentBase.cpp](fdbclient/BackupAgentBase.cpp).

### Shared log configuration

**Format**

```text
\xff\x02/sharedLogRangesConfig/destUidLookup/<encoded range> = <destination UID association>
\xff\x02/sharedLogRangesConfig/backupLatestVersions/<destUid>/<logUid>
    = <latest durable backup version>
```

**Purpose**

These maps let several backups share mutation-log work and track the version safely persisted for each destination/log pair.

## 14. Backup workers and range-partitioned backup

### Worker progress and lifecycle signals

**Format**

```text
\xff\x02/backupProgress/<BW(UID workerId)> = IncludeVersion(WorkerBackupStatus)
\xff\x02/backupStarted = IncludeVersion(vector<pair<UID, Version>>)
\xff\x02/backupPaused  = "0" | "1"
```

**Purpose**

Backup workers publish progress, while the started vector records worker epochs/versions. `backupPaused` directly pauses BackupWorker and RangePartitionedBackupWorker roles when its value is `"1"`. FileBackupAgent has a separate TaskBucket-generated pause key inside the `\xff\x02/backup-agent/` schema; snapshot recovery sets that agent pause key so restored backup jobs cannot resume against ambiguous history without operator action.

### Range-partition map and coordination

**Format**

```text
\xff\x02/backupPartitionMap/<BE64(logEpoch)><BE64(version)>
    = IncludeVersion(PartitionMap)

\xff\x02/backupPartitionRequired = Unversioned(int8 requestType)
\xff\x02/backupPartitionList     = IncludeVersion(vector<KeyRange>)
```

Request type `1` asks data distribution to compute user-keyspace partitions; `2` aborts/clears them; absence or `0` means no request. Both numeric fields in the history key are big-endian so an epoch/version scan is chronological.

**Purpose and lifecycle**

Range-partitioned backup assigns disjoint key ranges to backup workers while they read TLog mutation streams. Partition-map history lets a worker finishing an older epoch route late mutations according to the map that was valid then. The design specifies periodic cleanup of history older than the retention window while preserving the latest entry. See [backup_v3_range_partitioned_logs.md](design/backup_v3_range_partitioned_logs.md), [RangePartitionedBackupWorker.cpp](fdbserver/backupworker/RangePartitionedBackupWorker.cpp), and [DataDistribution.cpp](fdbserver/datadistributor/DataDistribution.cpp).

## 15. Restore and mutation-application control

The restore pipeline stages mutations in ordinary system data but keeps the versions and transformation rules in transaction-state metadata so commit proxies apply them consistently.

**Format**

```text
\xff/applyMutationsEnd/<BW(UID restoreUid)>    = Unversioned(Version end)
\xff/applyMutationsBegin/<BW(UID restoreUid)>  = Unversioned(Version begin)
\xff/applyMutationsAddPrefix/<BW(UID)>         = <raw prefix>
\xff/applyMutationsRemovePrefix/<BW(UID)>      = <raw prefix>

\xff/applyMutationsKeyVersionMap/<BW(UID)><raw range boundary>
    = Unversioned(Version appliedThrough)

\xff\x02/applyMutationsKeyVersionCount/<BW(UID)> = <native 8-byte int64 count>
\xff\x02/alog/<restore-specific suffix>           = <staged mutation payload>

\xff/writeRecovery      = "1"
\xff/snapshotEndVersion = Unversioned(Version)
```

The key-version map is initialized at the UID prefix with `invalidVersion` and tracks application by key range. The count key is written from the in-memory bytes of an `int64_t`; it is not a portable text encoding.

**Purpose and lifecycle**

The begin/end pair gates which staged versions may be applied. Add/remove prefixes transform source keys into destination keys. Per-range applied versions make replay idempotent and resumable. The commit proxy watches these metadata rows and incorporates applicable restored mutations into commits.

`writeRecovery` marks a database created from a storage snapshot. On the first subsequent recovery, the cluster controller writes `snapshotEndVersion`, pauses restored backups, and clears the marker. Restore and DR then use `minRequiredCommitVersion` to keep the live version timeline above restored versions.

## 16. Bulk load, bulk dump, and range locks

### Bulk-load state

**Format**

```text
\xff/bulkLoadMode = Unversioned(int mode)

\xff/bulkLoadTask/<raw user range boundary> = <OW(BulkLoadTaskState)>   # KRM
\xff/bulkLoadJob/<raw user range boundary>  = <OW(BulkLoadJobState)>    # KRM

\xff/bulkLoadJobHistory/<raw jobId.toString()> = <OW(BulkLoadJobState)>
\xff/bulkLoadOwner/<BW(UID jobId)>              = <OW(BulkDumpOwnerInfo)>
```

**Purpose**

The task map tracks file ingestion and movement state per user range. The job map records the active job covering each range. History retains the latest completed record for a job ID, while the owner row preserves authorization/ownership independently for compatibility. Data distribution turns ready tasks into data moves; storage servers decode the associated bulk-load metadata and ingest external files.

### Bulk-dump state

**Format**

```text
\xff/bulkDumpMode = Unversioned(int mode)
\xff/bulkDump/<raw user range boundary> = <OW(BulkDumpState)>          # KRM
\xff/bulkDumpOwner/<BW(UID jobId)> = <OW(BulkDumpOwnerInfo)>
```

**Purpose**

The KRM records snapshot-export work and progress across user ranges. The owner record prevents an unrelated command from taking over or cancelling the job. Backup 8.0-era snapshot modes integrate BulkDump output with FileBackupAgent state.

### General range locks

**Format**

```text
\xff/rangeLock/<raw user range boundary> = <OW(RangeLockStateSet)>  # KRM
\xff/rangeLockOwner/<raw ownerUniqueId>  = <OW(RangeLockOwner)>
```

`RangeLockStateSet` can hold several lock states applying to the interval. `RangeLockOwner` records the unique owner name, description, and identity. Bulk load uses owner name `BulkLoad`.

**Purpose and enforcement**

Range locks stop incompatible writes or operations over selected user ranges while preserving ownership and recovery across role restart. Commit proxies load the KRM into their transaction-state view and reject transactions that conflict with active locks. Operators should use the documented management API in [rangelock.rst](documentation/sphinx/source/rangelock.rst); formats and modes are also described in [bulkload.rst](documentation/sphinx/source/bulkload.rst) and [bulkdump.rst](documentation/sphinx/source/bulkdump.rst).

## 17. Transaction-tag throttling

**Format**

```text
\xff\x02/throttledTags/tag/
    <u8 throttleType: manual=0, auto=1>
    <u8 transactionPriority>
    <u8 tagLength><tagBytes>
  = IncludeVersion(TagThrottleValue)

\xff\x02/throttledTags/signal                = <versionstamp>
\xff\x02/throttledTags/autoThrottlingEnabled = "0" | "1"
\xff\x02/throttledTags/manualThrottleLimit   = <binary uint64>
\xff\x02/throttledTags/manualThrottleCount   = <binary uint64>
```

The key codec is implemented explicitly in `TagThrottleKey::toKey()`. Although the byte format permits a sequence of length-prefixed tags, the current API asserts exactly one tag per throttle. `TagThrottleValue` contains the TPS rate, expiration time, initial duration, and throttle reason, guarded by a protocol version.

**Purpose and lifecycle**

Ratekeeper watches the signal and loads the complete throttle map. Manual throttles implement operator limits; automatic throttles react to storage-server busyness. Clients receive tag-specific rates through GRV/ratekeeper information. Expired rows are cleaned, and the count/limit pair caps the number of manual throttles. See [TagThrottle.cpp](fdbclient/TagThrottle.cpp), [TagThrottle.h](fdbclient/include/fdbclient/TagThrottle.h), and [TagThrottler.cpp](fdbserver/ratekeeper/TagThrottler.cpp).

## 18. Client transaction profiling and latency-band configuration

### Client transaction profiles

**Format**

```text
\xff\x02/fdbClientInfo/client_latency/
    <VS>/<16-char random id>/<BE32(chunkNo)><BE32(chunkCount)>/
    [<user transaction id>/]
  = <raw serialized transaction-info chunk>

\xff\x02/fdbClientInfo/client_latency_counter/ = <native int64 byte counter>
```

The generated versionstamped key operand also contains a four-byte little-endian offset at its end; that trailer is consumed by `SetVersionstampedKey` and is not part of the committed key. Large profiles are split into value-size-bounded chunks. The random ID groups chunks written for one sampled transaction.

Sampling controls moved to global configuration:

```text
logical global config: config/fdb_client_info/client_txn_sample_rate
logical global config: config/fdb_client_info/client_txn_size_limit
```

**Purpose and lifecycle**

Clients persist sampled transaction traces for `fdbcli profile` and status reporting. The counter supports bounded cleanup without scanning every value size. Profiling transactions explicitly clear their own trace context so maintenance does not recursively profile itself.

### Latency bands

**Format**

```text
\xff\x02/latencyBandConfig = <JSON document parsed by LatencyBandConfig::parse>
```

**Purpose**

The cluster controller watches this key, validates it against the latency-band JSON schema, and broadcasts the parsed configuration in `ServerDBInfo`. Commit proxies use it to classify latency and commit-size bands for observability.

## 19. Consistency scan, timekeeper, layer status, and operational flags

### Durable consistency-scan state

**Format**

```text
root = \xff/consistencyScanState

root + <Tuple("config")>            = <OW(ConsistencyScanState::Config)>
root + <Tuple("rangeConfig")> + <Tuple(raw boundary key)>
    = <OW(ConsistencyScanState::RangeConfig)>               # KRM
root + <Tuple("lifetimeStats")>     = <OW(LifetimeStats)>
root + <Tuple("currentRoundStats")> = <OW(RoundStats)>
root + <Tuple("roundStatsHistory")> + <Tuple(startVersion)>
    = <OW(RoundStats)>
root + <Tuple("_changeTrigger")>    = <versionstamp>
```

**Purpose**

Configuration sets enablement, byte rate, target/minimum round time, minimum start version, and history retention. The range KRM includes or temporarily skips ranges. Current/lifetime/history records make the scanner resumable and observable. Only config/range changes fire the normal trigger; frequently updated statistics do not. See [ConsistencyScanInterface.h](fdbclient/include/fdbclient/ConsistencyScanInterface.h).

The older operator switch is separate:

```text
\xff\x02/ConsistencyCheck/Suspend = Unversioned(bool)
```

`true` suspends the legacy consistency-check workload/command; the special-key façade represents that true state as an empty visible value. This is separate from the richer consistency-scan state object.

### Timekeeper

**Format**

```text
\xff\x02/timeKeeper/map/<Tuple(int64 UnixSeconds)> = <Tuple(Version)>
\xff\x02/timeKeeper/version = <format/version marker>
\xff\x02/timeKeeper/disable = <presence marker>
```

**Purpose**

The cluster controller periodically maps wall-clock seconds to database versions and trims old entries. Backup tools use the map to translate requested datetimes into versions and versions into approximate timestamps. The disable key stops maintenance for simulation or operator workflows; the version key lets the writer manage schema compatibility.

### Layer and backup status

**Format**

```text
\xff\x02/status/<layer-defined suffix>        = <layer-defined value>
\xff\x02/backupstatus/<agent-defined suffix> = <backup status value>
```

**Purpose and caveat**

These are delegated subspaces. FoundationDB reserves and exposes the roots, but the owning layer/backup agent defines the suffix and value. Tools should not assume a single cross-layer codec.

### Other operational markers

```text
\xff/triggerDDTeamInfoPrint = <change value>  # asks DD to emit team diagnostics
\xff/snapshotEndVersion     = Unversioned(Version)
```

`\xff\x02/monitorConf/` is also reserved in `SystemData.cpp`, but no reader or writer exists in this source snapshot; it has no verifiable active schema.

## 20. Automatic idempotency results and synthetic self-conflicts

### Automatic idempotency result index

**Format**

```text
\xff\x02/idmp/<BE64(commitVersion)><u8 highBatchIndex>
    = IncludeVersion(
        int64 insertionUnixSeconds,
        repeated { u8 idLength, raw idBytes, u8 lowBatchIndex }
      )

\xff\x02/idmpExpiredVersion = Unversioned(
    IdempotencyIdsExpiredVersion { Version expired, int64 expiredTime }
  )
```

One row packs all IDs from the same commit and high byte of the batch index. Looking up an ID scans candidate rows and reconstructs `CommitResult { commitVersion, batchIndex }` from the key's high byte and value's low byte.

**Purpose and lifecycle**

When a client cannot tell whether a commit reply was lost, the ID index lets it recover the original result instead of applying the logical operation twice. Keys sort by commit version for age-based cleanup. The cleaner removes old ranges, records the highest expired version/time, and status reports the remaining size and age. See [IdempotencyId.cpp](fdbclient/IdempotencyId.cpp) and the automatic-idempotency path in [NativeAPI.actor.cpp](fdbclient/NativeAPI.actor.cpp).

### Synthetic self-conflict keys

```text
\xff/SC/<transaction-unique bytes>
```

The native client adds a read and write conflict range on a randomized/self-derived key when a transaction must conflict with another attempt of itself. No value is written, so these are conflict-space coordinates rather than persisted system data.

## 21. Test-only, legacy, reserved, and out-of-scope definitions

### Active test-only range

```text
\xff/TESTONLYtxnStateStore/<raw suffix> = <test-defined value>
```

`ApplyMetadataMutation` deliberately copies this range into the transaction-state store so simulation/tests can exercise state-store behavior without inventing a production key family.

### Defined but unused/reserved prefixes

| Symbol | Defined format | Repository evidence |
|---|---|---|
| `systemTuplesPrefix` | `\xff/a/` | Definition and declaration only; no consumer found |
| `monitorConfKeys` | `[\xff\x02/monitorConf/, \xff\x02/monitorConf0)` | Definition and declaration only; no consumer found |
| `fastLoggingEnabled` | `\xff/globals/fastLoggingEnabled` | Written by a workload and broadcast, but no private-key reader found |

These names reserve address space but do not support a verifiable production function in the current tree.

### Stale declarations without definitions

The following `extern` declarations have no definition or reference outside [SystemData.h](fdbclient/include/fdbclient/SystemData.h) at the researched commit:

- `assignedEmptyShardId`
- `serverTagMaxKeys`
- `encryptionAtRestModeConfKey`

They must not be documented as existing stored keys or linked symbols. They appear to be remnants of earlier implementations.

### Related namespaces that are not stored system keys

- `[\xff\xff, \xff\xff\xff)` is the **special key space**. It presents virtual status, management, metrics, configuration, and transaction introspection. Some write modules translate operations into system keys described above; many reads are synthesized and never exist as stored rows.
- `\xff\xff/transaction/...` conflict-range views and `\xff\xff/metrics/data_distribution_stats/...` are special-key modules, not durable system maps.
- `\xff\xff/accumulativeChecksum` is a private mutation carrying `AccumulativeChecksumState`; storage servers use it while validating the mutation stream. It is not a normal stored `[\xff,\xff\xff)` row.
- `metricConfKeys` begins with `0x01`, not `0xFF`, and is outside the system range despite being declared near system-key constants.
- `maxUIDKey` is an all-`0xFF` sentinel above the supported stored/special ranges, not a normal record.

## Component and mutation-flow model

The most important high-level path is:

```text
management/client transaction
        |
        v
resolvers order metadata mutations
        |
        v
commit proxy: applyMetadataMutations()
        |                         \
        |                          \-- build routing maps / private mutations
        v
transaction-state store on every commit proxy
        |
        v
TLogs under transaction-state tags
        |
        v
recovery reconstructs identical metadata
```

For non-metadata `\xff\x02` rows, the ordinary path is used instead:

```text
client/server role -> commit pipeline -> TLog -> owning storage-server shard
```

The code's `isMetadataMutation()` check is intentionally conservative: a system-key mutation is treated as metadata unless its affected key/range lies in `[\xff\x02, \xff\x03)`. `ApplyMetadataMutation` then recognizes the specific metadata families that require transaction-state changes, routing-map updates, recovery triggers, or private delivery.

## Safe inspection guidance

For a read-only diagnostic transaction:

1. Set `READ_SYSTEM_KEYS` and, if needed, `READ_LOCK_AWARE`.
2. Read the narrowest documented range. Never scan `[\xff, \xff\xff)` casually on a busy cluster; backup logs and profiles can be large.
3. Decode with the exact helper from the running release. `IncludeVersion` values can change across protocol versions, and a Tuple UID is not interchangeable with a raw `BinaryWriter` UID.
4. Treat KRM rows as boundaries. A raw row is not necessarily a complete independent record; its effective range ends at the next row.
5. Prefer `fdbcli`, the management API, or the appropriate special-key module for operator changes. Do not write placement, recovery, lock, or log-routing rows directly.

## Source map

The analysis is based primarily on code, design documents, and maintained reference documentation in this repository:

- Central namespace and codecs: [SystemData.h](fdbclient/include/fdbclient/SystemData.h), [SystemData.cpp](fdbclient/SystemData.cpp)
- Metadata classification/materialization: [ApplyMetadataMutation.h](fdbserver/logsystem/include/fdbserver/logsystem/ApplyMetadataMutation.h), [ApplyMetadataMutation.cpp](fdbserver/logsystem/ApplyMetadataMutation.cpp)
- Transaction-state architecture: [transaction-state-store.md](design/transaction-state-store.md)
- Shard moves and bulk metadata: [MoveKeys.cpp](fdbserver/core/MoveKeys.cpp), [BulkLoading.h](fdbclient/include/fdbclient/BulkLoading.h), [BulkDumping.h](fdbclient/include/fdbclient/BulkDumping.h)
- Range locks: [RangeLock.h](fdbclient/include/fdbclient/RangeLock.h), [RangeLock.cpp](fdbclient/RangeLock.cpp), [rangelock.rst](documentation/sphinx/source/rangelock.rst)
- Configuration: [DatabaseConfiguration.cpp](fdbclient/DatabaseConfiguration.cpp), [GenericManagementAPI.h](fdbclient/include/fdbclient/GenericManagementAPI.h)
- Global configuration: [GlobalConfig.cpp](fdbclient/GlobalConfig.cpp), [global-configuration.rst](documentation/sphinx/source/global-configuration.rst)
- CDC: [cdc.md](design/cdc.md), [NativeCdcInternal.h](fdbclient/NativeCdcInternal.h)
- Backup/restore: [BackupAgent.h](fdbclient/include/fdbclient/BackupAgent.h), [FileBackupAgent.cpp](fdbclient/FileBackupAgent.cpp), [DatabaseBackupAgent.cpp](fdbclient/DatabaseBackupAgent.cpp), [backup_v3_range_partitioned_logs.md](design/backup_v3_range_partitioned_logs.md)
- KeyBacked/Tuple schemas: [KeyBackedTypes.h](fdbclient/include/fdbclient/KeyBackedTypes.h), [DataDistributionConfig.h](fdbclient/include/fdbclient/DataDistributionConfig.h), [ConsistencyScanInterface.h](fdbclient/include/fdbclient/ConsistencyScanInterface.h), [StorageWiggleMetrics.h](fdbclient/include/fdbclient/StorageWiggleMetrics.h)
- Throttling and idempotency: [TagThrottle.cpp](fdbclient/TagThrottle.cpp), [TagThrottle.h](fdbclient/include/fdbclient/TagThrottle.h), [IdempotencyId.cpp](fdbclient/IdempotencyId.cpp)
- Recovery and server delivery: [ClusterRecovery.cpp](fdbserver/clustercontroller/ClusterRecovery.cpp), [CommitProxyServer.cpp](fdbserver/commitproxy/CommitProxyServer.cpp), [storageserver.cpp](fdbserver/storageserver/storageserver.cpp)
- Public safety and special-key behavior: [developer-guide.rst](documentation/sphinx/source/developer-guide.rst), [special-keys.rst](documentation/sphinx/source/special-keys.rst), [special-key-space.md](design/special-key-space.md), [metadata-version.md](design/metadata-version.md)

## Explicit uncertainty and maintenance notes

- This is a source-snapshot report, not a compatibility contract. A different release may add, remove, or version-gate fields while keeping the same textual prefix.
- Several compound backup/DR and TaskBucket subspaces generate suffixes through Tuple/KeyBacked abstractions. This report documents their stable structural pattern and principal properties; the owning class is authoritative for every leaf key.
- `\xff\x02/monitorConf/` and `\xff/a/` have definitions but no current usage, so no purpose or value codec can be established from repository history at this commit.
- `fastLoggingEnabled` has a test/workload writer but no observable server consumer in the current tree.
- The header's `nonMetadataSystemKeys` comment and `versionEpochKey` literal comment disagree with implemented constants, as noted above.
- A literal-prefix search can miss a schema assembled indirectly from `Subspace`, `KeyBackedClass`, or a prefix imported from another header. This report followed those abstractions for the major active roots and cross-checked their writers/readers, but it should be regenerated when `SystemData.h`, `SystemData.cpp`, or `ApplyMetadataMutation.cpp` changes materially.
