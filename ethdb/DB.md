# Ethereum state and database layout

## Scope and short answer

This document describes the Ethereum-style execution database implemented by
this BSC checkout. It is based on local source inspection, not a running node or
external documentation. BSC-specific tables and configuration can differ from
other Ethereum clients and upstream Geth versions.

**Blockchain history and smart-contract state are different logical datasets,
but they normally share the same key-value database.** Prefixes and accessors
separate records; there is not normally one database per contract.

- **Chain history** records what happened: headers, block bodies containing
  transactions, receipts containing logs, canonical-chain mappings, and indexes.
- **World state** records the result: account balances, nonces, contract storage,
  and references to contract bytecode.
- **Contract code** is stored separately from account/storage trie nodes, keyed
  by its hash, but normally in the same underlying key-value store.
- **Ancient storage (the freezer)** moves older canonical chain data into
  separate files. Path-based state storage also has separate history freezers.

A block header connects chain history to world state through its `Root`
(`stateRoot`): the commitment to the state after that block.

## 1. What `ethdb` does

[`database.go`](database.go) defines storage interfaces, not Ethereum's account
model or key schema:

| Interface | Responsibility |
| --- | --- |
| `KeyValueReader` / `KeyValueWriter` | Read and write arbitrary byte keys and values |
| `KeyValueStore` | Add batches, iteration, compaction, synchronization, and closing |
| `AncientStore` | Read and append numbered records in ancient tables; support truncation |
| `Database` | Combine key-value and ancient storage, plus freezer setup |

[`batch.go`](batch.go) supplies buffered writes; [`iterator.go`](iterator.go)
supplies ordered key iteration. The `leveldb/` and `pebble/` directories contain
persistent key-value backends; `memorydb/` is an in-memory implementation.
`dbtest/` contains shared database tests and `remotedb/` contains remote database
access code.

An `ethdb.Database` interface does not guarantee a real freezer is attached:
`rawdb.NewDatabase` wraps a key-value store with unsupported ancient operations.

The higher-level ownership is:

```text
core.BlockChain                        core/state.StateDB
  chain import and canonical head        execution working set and journal
           |                                      |
           |                            core/state.MPTDatabase
           |                              /               \
           |                     triedb.Database          CodeDB
           |                      /          \              |
           |                   hashdb      pathdb           |
           |                      \          /              |
           +-------------------- core/rawdb ----------------+
                                      |
                                ethdb.Database
                                /            \
                       key-value backend   ancient files
                       (LevelDB/Pebble)    (when enabled)
```

This diagram focuses on the Merkle Patricia Trie (MPT) implementation. The
checkout also contains unified binary trie and transition-trie implementations;
their presence does not establish that a particular network uses them.

## 2. World state: accounts, storage, and code

### Account trie

The MPT world state is a trie mapping:

```text
Keccak256(account address) -> RLP([nonce, balance, storageRoot, codeHash])
```

The four fields are defined by
[`types.StateAccount`](../core/types/state_account.go):

| Field | Meaning |
| --- | --- |
| `Nonce` | Account nonce used by transaction/creation rules |
| `Balance` | Native currency balance; BNB on BSC, ETH on Ethereum |
| `Root` | Root hash of this account's storage trie |
| `CodeHash` | Hash of this account's stored bytecode |

Externally owned accounts and contracts belong to the **same account trie**.
Ordinary code-free accounts have an empty code hash and usually an empty storage
root; contract accounts use the same record format. Account type is not a
separate database table. Protocol extensions can add nuances to code handling,
so “all EOAs always have no code” is not a universal rule.

### Per-account storage trie

In the MPT model, each account has its own logical storage trie:

```text
Keccak256(32-byte storage slot key) -> RLP(nonzero value with leading zeros removed)
```

The EVM exposes 256-bit slot keys and values. An absent slot reads as zero;
writing zero removes the slot rather than preserving a zero-valued leaf.

These are logical trees, **not individual LevelDB/Pebble databases**. Their nodes
share the backend. Hash mode identifies persisted nodes by content hash; path
mode identifies storage nodes by account hash plus trie path.

Solidity variable names, types, mappings, and arrays are not database tables.
The compiler assigns or derives EVM slots. For example, a mapping entry commonly
derives a slot from `Keccak256(encoded key || mapping base slot)`; the MPT then
hashes that resulting slot again for trie lookup. Decoding slots requires the
contract's storage layout.

### Contract bytecode

For the MPT implementation, bytecode is not embedded in the account leaf:

```text
account.CodeHash = Keccak256(runtime bytecode)
database["c" || codeHash] = runtime bytecode
```

`CodeDB` caches and accesses code; `rawdb.WriteCode` writes the prefixed record.
`rawdb.ReadCode` also supports the older unprefixed code layout.
Identical bytecode can therefore be shared by multiple accounts.

The deployed runtime bytecode is not the same as deployment initialization code.
Solidity source and ABI are not automatically stored as separate node records.

The complete relationship is:

```text
block header.Root
    |
    v
account trie
    |
    +-- hashed address -> [nonce, balance, storageRoot, codeHash]
                                             |          |
                                             v          v
                                       storage trie   code blob
                                       hashed slots   "c" || hash
```

The header commits to storage and code through the account's storage root and
code hash, even though their bytes are stored separately.

## 3. How chain data and state are separated on disk

[`core/rawdb/schema.go`](../core/rawdb/schema.go) defines the key namespaces.
The table below shows representative records, not the entire schema.
`||` means byte concatenation, `N` is an 8-byte big-endian block number, and hashes
are raw bytes, not printable hexadecimal strings.

| Dataset | Key | Value |
| --- | --- | --- |
| Header | `"h" || N || blockHash` | Encoded header |
| Canonical block mapping | `"h" || N || "n"` | Canonical block hash at height N |
| Header number lookup | `"H" || blockHash` | Block number |
| Block body | `"b" || N || blockHash` | Encoded body, including transactions |
| Receipts | `"r" || N || blockHash` | Encoded receipts in storage format |
| Transaction lookup | `"l" || transactionHash` | Lookup metadata |
| Contract code | `"c" || codeHash` | Bytecode |
| Hash-scheme trie node | `nodeHash` | Encoded trie node |
| Path-scheme account trie node | `"A" || nodePath` | Encoded trie node |
| Path-scheme storage trie node | `"O" || accountHash || nodePath` | Encoded trie node |
| Flat account state | `"a" || accountHash` | Account in slim RLP format |
| Flat storage state | `"o" || accountHash || slotHash` | Encoded storage value |
| Optional key preimage | `"secure-key-" || hash` | Original key bytes |

Additional records include head markers such as `LastBlock`, chain
configuration, sync progress, history indexes, and log indexes. This BSC checkout
also defines Parlia consensus snapshot and blob-sidecar prefixes.

Important distinctions:

- Trie **leaf keys** such as hashed addresses are not generally direct
  key-value database keys. Trie traversal resolves the nodes containing them.
- A trie **node path** is a sequence of nibbles in the trie, not a filesystem
  path or Solidity variable name.
- Block records include both height and hash, allowing competing blocks at the
  same height. A separate mapping selects the canonical hash.
- Logs belong to receipts/history, not to a contract's persistent storage trie.
- A header has separate `Root`, `TxHash`, and `ReceiptHash` commitments.
  Transaction and receipt tries are not the world-state trie; their roots do not
  imply that all their trie nodes are retained in the state database.

The shared-store wiring is visible in
[`eth/backend.go`](../eth/backend.go), which opens `ChainData` and passes it to
`core.NewBlockChain`. In
[`core/blockchain.go`](../core/blockchain.go), both `triedb.NewDatabase(db, ...)`
and `state.NewCodeDB(db)` receive the same database.

## 4. Hash mode, path mode, and flat state

The database engine and state scheme are independent choices:
**LevelDB/Pebble describes the key-value engine; hash/path describes how trie
nodes are addressed and managed.**

### Hash-based scheme

Persisted trie nodes use `Keccak256(encoded node)` as their database key.
Unchanged subtrees can be shared between state roots. Small child nodes can be
embedded in parent encodings, so not every logical node is a separate record.

`triedb/hashdb` manages cached nodes and references. This checkout's blockchain
code explicitly manages references, flushing, and garbage collection in hash
mode; in archive mode it commits each resulting root. Retaining a root hash
alone does not guarantee its reachable nodes are still available.

### Path-based scheme

`triedb/pathdb` maintains one persistent base layer and a tree of recent
in-memory diff layers. Persistent node keys identify a location; writing a newer
version can overwrite that location rather than create a new content-addressed
record.

Recent branches are represented by diff layers. Deeper rollback depends on
retained histories. This checkout also exposes historical state and node readers,
with availability dependent on retained history and indexing.

Hash and path schemes can represent the same MPT consensus state and root.
Changing the storage scheme does not itself change the account model.
Scheme selection depends on configuration and the existing database; do not
infer the running node's mode from the available implementations.

### Flat state and snapshots

Flat account/slot records allow direct reads without walking trie nodes.
`MPTDatabase.StateReader` can combine flat readers and a trie reader:

- Hash mode can use a standalone `core/state/snapshot` tree.
- Path mode can obtain flat state through `triedb.StateReader`.

Flat data is a performance representation of state, not another independent
consensus state. Its persistent records and diff layers must be interpreted
relative to their associated state root. A flat snapshot is not an archive of
every block. This checkout also has a `NoTries` option; normal trie-backed
descriptions should not be taken as guarantees for that specialized mode.

## 5. Execution and persistence

A simplified lifecycle is:

1. Open state at the parent block's root.
2. Execute transactions against `core/state.StateDB`. Account, code, and slot
   changes accumulate in its working set; its journal supports execution reverts.
3. Finalize state changes and calculate the resulting root. Block validation
   checks the execution results against the header commitments.
4. Commit the state update. `MPTDatabase.Commit` writes dirty code, updates any
   standalone snapshot, and submits trie nodes/state changes to `triedb.Update`.
5. Persist block components and receipts through `rawdb`; advance canonical
   mappings and head markers as appropriate.
6. Flush, merge, journal, or prune state layers according to the scheme and
   retention configuration.

This is a conceptual lifecycle, not a single atomic transaction across all
stores. In this checkout, `BlockChain.writeBlockWithState` writes block records
in a batch concurrently with committing state. Code and trie management also
have separate write paths. A state commit can publish a cached/diff-layer version
without immediately flushing every trie node to durable storage.

`StateDB.Snapshot`/execution reversion, flat state snapshots, and filesystem
backups are different mechanisms. EVM memory, stack, and transient storage are
not persistent contract slots. Reverted execution does not retain its reverted
storage changes or logs, although a failed transaction can still have a receipt
and charge gas.

## 6. Ancient data and historical state

Ancient storage is a separate physical storage tier, not another key prefix.
[`core/rawdb/ancient_scheme.go`](../core/rawdb/ancient_scheme.go) defines:

| Store | Contents |
| --- | --- |
| `chain` | Canonical hashes, headers, bodies, receipts, difficulties, and blob sidecars |
| `state` | MPT account/storage history metadata, indexes, and data |
| `trienode` | MPT trie-node history |

The source also defines `state_verkle` and `trienode_verkle` names for the
alternative-tree history stores. Which stores exist depends on configuration.
Legacy chain freezers can live directly in the ancient root rather than its
`chain/` subdirectory.

Chain freezers normally append numbered canonical records. Despite the term
“immutable,” the interfaces support head/tail truncation, and this checkout marks
chain tables as prunable. They are not guaranteed to retain history forever.
Chain accessors can consult the freezer and key-value store transparently.

**Keeping old blocks is not the same as keeping old state.** A node can retain
a block's header, body, and receipts while lacking the account/storage nodes or
histories required to answer a state query at that block. An archive policy
retains historical state according to the selected scheme; a state root by
itself cannot reconstruct deleted data. Re-execution requires an available
starting state and the necessary chain data.

## 7. Practical lookup examples

| Question | Conceptual lookup |
| --- | --- |
| What transactions were in block N? | Canonical hash for N, then body from KV/freezer |
| What did a transaction emit? | Transaction lookup, then its receipt/logs |
| What was address X's balance at block B? | B's state root, then account X in that state |
| What was contract X's slot S at block B? | B's state root, X's account/storage root, then S |
| What code did X have at block B? | X's account in B's state, then code by `CodeHash` |

Reads can be served by caches or flat-state/history readers instead of literal
trie traversal. Historical queries still require the relevant retained data.
Storage-slot changes are not automatically enumerated in transaction receipts.

## Source map

All links are relative to this document:

- [`ethdb/database.go`](database.go), [`batch.go`](batch.go),
  [`iterator.go`](iterator.go): storage contracts.
- [`core/rawdb/schema.go`](../core/rawdb/schema.go): key prefixes and encodings.
- [`core/rawdb/accessors_chain.go`](../core/rawdb/accessors_chain.go):
  chain reads/writes and freezer integration.
- [`core/rawdb/accessors_state.go`](../core/rawdb/accessors_state.go),
  [`accessors_trie.go`](../core/rawdb/accessors_trie.go),
  [`accessors_snapshot.go`](../core/rawdb/accessors_snapshot.go):
  code, node, and flat-state records.
- [`core/rawdb/database.go`](../core/rawdb/database.go),
  [`ancient_scheme.go`](../core/rawdb/ancient_scheme.go): database wrappers and
  ancient-store layout.
- [`core/types/state_account.go`](../core/types/state_account.go),
  [`block.go`](../core/types/block.go): account fields and header commitments.
- [`trie/secure_trie.go`](../trie/secure_trie.go): hashed account/slot keys and RLP.
- [`core/state/state_object.go`](../core/state/state_object.go),
  [`statedb.go`](../core/state/statedb.go): execution state and storage updates.
- [`core/state/database_mpt.go`](../core/state/database_mpt.go),
  [`database_code.go`](../core/state/database_code.go): state readers, commits,
  and code storage.
- [`triedb/database.go`](../triedb/database.go),
  [`triedb/pathdb/database.go`](../triedb/pathdb/database.go): scheme dispatch,
  state layers, recovery, and historical readers.
- [`eth/backend.go`](../eth/backend.go),
  [`core/blockchain.go`](../core/blockchain.go): shared database wiring and block
  persistence.
