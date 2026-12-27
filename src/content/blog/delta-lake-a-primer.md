---
title: 'Delta Lake - A Primer'
description: 'Learning Delta Lake hands-on with Spark: what actually happens on disk for create, append, MERGE, UPDATE, DELETE, and checkpoints, one operation at a time.'
pubDate: 'Dec 27 2026'
tags: ['delta-lake', 'spark', 'data-engineering']
---

I am learning Delta Lake by running it locally and inspecting the filesystem after every operation. This post is Part 1 of my notes: what Delta Lake is for, and what actually happens on disk when you create, append, merge, update, and delete. Part 2 will cover data organization: OPTIMIZE, VACUUM, partitioning, Z-ordering, and liquid clustering.

The code is in [Spark_Deltalake](https://github.com/aadithramia/Spark_Deltalake) if you want to follow along.

## Why Delta Lake exists

A folder of Parquet files is a fine way to store data, until you need any of these:

- **Update or delete a row.** Parquet files are immutable. There is no "edit row 42".
- **Upsert.** Reconcile an incoming dataset against what is already stored, atomically.
- **Atomicity.** If a job crashes halfway through writing, readers should not see half the new data mixed with half the old.
- **History.** What did this table look like yesterday? Can I undo that bad pipeline run?
- **Schema discipline.** Reject data that does not match the table's schema, and evolve the schema deliberately when it needs to change.

Delta Lake's answer is disarmingly simple: **immutable Parquet files plus an append-only transaction log** in a `_delta_log` folder next to the data. Every feature above falls out of the log. The log is the table: a data file only counts when a commit in the log says `add` for it. Files that no commit references are invisible to readers, which is how you get atomicity on plain storage with no database server involved.

This is easy to verify: a writer that crashes partway leaves orphan Parquet files in the table folder, and the table is unaffected, because no commit ever referenced those files. A crashed writer leaves litter, not corruption.

## The lab

- Apache Spark 3.5.10, Delta Lake 3.3.3, Java 17, Maven, everything local
- One tiny table: `employees(id, name, salary)`
- One operation per run, then inspect the folder before the next step

The entry point is [`DeltaLab.java`](https://github.com/aadithramia/Spark_Deltalake/blob/main/src/main/java/lab/DeltaLab.java), which takes a step name (`create`, `append`, `merge`, ...) so each run does exactly one thing.

Two Windows-specific wrinkles, for anyone reproducing this: Spark on Java 17 needs a set of `--add-opens` flags, which live in [`.mvn/jvm.config`](https://github.com/aadithramia/Spark_Deltalake/blob/main/.mvn/jvm.config) so Maven picks them up automatically. And Hadoop on Windows normally shells out to `winutils.exe` for POSIX permission bookkeeping; the repo carries two small filesystem classes ([`WindowsLocalFileSystem`](https://github.com/aadithramia/Spark_Deltalake/blob/main/src/main/java/lab/WindowsLocalFileSystem.java) and [`WindowsLocalFs`](https://github.com/aadithramia/Spark_Deltalake/blob/main/src/main/java/lab/WindowsLocalFs.java)) that skip those calls for local files, so no winutils install is needed. On Linux, macOS, or HDFS, none of that is required.

## Create (version 0)

Three rows in: Asha (100), Bala (200), Chitra (300). The folder afterwards:

```
employees/
  part-00000-977d4df1-...-c000.snappy.parquet
  part-00001-2e85a182-...-c000.snappy.parquet
  _delta_log/
    00000000000000000000.json
```

Two Parquet files for three rows, because Spark ran with `local[2]` — two threads, each writing its partition. File count follows parallelism, not row count. This is worth internalizing early: at real scale, file count and file size are things you actively manage (that is most of Part 2).

The commit file `00.json` has five lines, one JSON action per line (trimmed here):

```json
{"commitInfo":{"operation":"WRITE","isolationLevel":"Serializable",
  "operationMetrics":{"numFiles":"2","numOutputRows":"3", ...},
  "engineInfo":"Apache-Spark/3.5.10 Delta-Lake/3.3.3", ...}}
{"metaData":{"id":"3b640aeb-...","format":{"provider":"parquet"},
  "schemaString":"{\"type\":\"struct\",\"fields\":[{\"name\":\"id\",...}]}",
  "partitionColumns":[], ...}}
{"protocol":{"minReaderVersion":1,"minWriterVersion":2}}
{"add":{"path":"part-00000-977d4df1-...parquet","size":918,"dataChange":true,
  "stats":"{\"numRecords\":1,\"minValues\":{\"id\":1,\"name\":\"Asha\",\"salary\":100},
            \"maxValues\":{\"id\":1,\"name\":\"Asha\",\"salary\":100}, ...}"}}
{"add":{"path":"part-00001-2e85a182-...parquet","size":927,"dataChange":true,
  "stats":"{\"numRecords\":2,\"minValues\":{\"id\":2,\"name\":\"Bala\",\"salary\":200},
            \"maxValues\":{\"id\":3,\"name\":\"Chitra\",\"salary\":300}, ...}"}}
```

![Create step output, folder listing, and version 0 commit actions](/images/delta-lake/create-output.png)

Four kinds of action: `commitInfo` (what operation, metrics, engine), `metaData` (schema and table configuration), `protocol` (minimum reader/writer versions), and one `add` per data file.

Look at the `stats` in each `add`: per-file `numRecords`, and min/max/null-count **per column**. At toy scale these look like rows, but they are not. Min and max are computed independently per column, so for a file containing `(1, Zara, 900)` and `(2, Amit, 100)`, the stats would claim min `(1, Amit, 100)` — a row that never existed. That is fine, because stats exist for **data skipping**: if a query filters `salary > 500` and a file's max salary is 300, the reader never opens that file. Two implementation details worth knowing: stats are a JSON string inside the JSON action, and by default they cover only the first 32 columns, with long strings truncated.

## Append (version 1)

Appending Deepak (400) writes one new Parquet file and `01.json` with just two lines: `commitInfo` and a single `add`. No schema is repeated. `metaData` is only rewritten when the table definition changes; a reader replays the log from the start and the latest `metaData` wins.

Append is also *blind*: it does not check keys. Append the same row twice and you have duplicates. Matching by key is MERGE's job.

## MERGE (version 2)

Now an upsert: Bala's salary goes 200 → 250, and Esha (500) is inserted.

```java
DeltaTable.forPath(spark, TABLE_PATH).alias("t")
    .merge(updates.alias("u"), "t.id = u.id")
    .whenMatched().updateAll()
    .whenNotMatched().insertAll()
    .execute();
```

Bala and Chitra shared a file, and Parquet files cannot be edited in place. So Delta rewrote that whole file: Bala with his new salary, Chitra copied unchanged, Esha added. The commit says exactly that:

```json
{"commitInfo":{"operation":"MERGE","readVersion":1,
  "operationMetrics":{"numTargetRowsCopied":"1","numTargetRowsUpdated":"1",
    "numTargetRowsInserted":"1","numTargetFilesAdded":"1",
    "numTargetFilesRemoved":"1", ...}}}
{"add":{"path":"part-00000-178a2ba0-...parquet","size":940,
  "stats":"{\"numRecords\":3,\"minValues\":{\"id\":2,\"name\":\"Bala\",\"salary\":250},
            \"maxValues\":{\"id\":5,\"name\":\"Esha\",\"salary\":500}, ...}"}}
{"remove":{"path":"part-00001-2e85a182-...parquet","size":927,
  "deletionTimestamp":1798248756237, ...}}
```

![MERGE step output and version 2 commit](/images/delta-lake/merge-output.png)

This is **copy-on-write**: updating one row rewrites its entire file, copying the untouched rows (`numTargetRowsCopied: 1` is Chitra). The old file is not deleted; it gets a `remove` action — a file-level tombstone — and stays on disk. That retention is what makes time travel possible, and cleaning it up later is VACUUM's job (Part 2).

The cost model follows directly: update one row in a 128 MB file and you rewrite 128 MB. The mitigations are to touch as few files as possible (partitioning and stats pruning, so the matching rows are concentrated), keep files at a sane size, or use deletion vectors, which mark rows as deleted and defer the rewrite. More on all of that in Part 2.

## UPDATE (version 3) and DELETE (version 4)

UPDATE changed Chitra's salary 300 → 350. Same copy-on-write mechanics; the metrics reported `numUpdatedRows: 1` and `numCopiedRows: 2`. The difference from MERGE is where the new values come from: UPDATE modifies existing rows by a condition and expression, with no external dataset, and it cannot insert. MERGE reconciles an incoming dataset against the table atomically — update, insert, and delete clauses in one operation.

DELETE removed Deepak (`id = 4`), who was alone in his file. The whole commit is two lines:

```json
{"commitInfo":{"operation":"DELETE",
  "operationMetrics":{"numDeletedRows":"1","numCopiedRows":"0",
    "numAddedFiles":"0","numRemovedFiles":"1", ...}}}
{"remove":{"path":"part-00000-1170f72c-...parquet","size":932, ...}}
```

![DELETE step output and the two-line version 4 commit](/images/delta-lake/delete-output.png)

No `add` at all — when a file's rows all die, there is nothing to rewrite. One detail: an empty Parquet file was still written to disk during the operation, but since no commit references it, it is just an orphan. If Deepak had shared his file with other rows, the commit would have been an `add` (survivors rewritten) plus a `remove`, with `numCopiedRows` reporting the survivors.


## Parallels with Cassandra's LSM-tree design

Anyone who has worked with Cassandra will recognize the family resemblance. Delta Lake is, in spirit, an LSM-tree design adapted to analytical storage:

- **Immutable files.** Cassandra writes SSTables and never modifies them; Delta writes Parquet files and never modifies them. In both systems, an update is a new write, not an edit.
- **Tombstones.** A delete in Cassandra writes a tombstone marker that shadows older data until compaction purges it. A Delta `remove` action does the same at file granularity: the file is shadowed immediately, physically deleted later.
- **Append-only writes, background cleanup.** Neither system pays the full cost of an update at write time. Cassandra defers it to compaction; Delta defers it to OPTIMIZE and VACUUM (Part 2). Write amplification is the shared price: one changed row can mean rewriting a whole file, just as one changed row in Cassandra eventually gets rewritten through compaction rounds.
- **Copy-on-write vs merge-on-read.** Classic Delta rewrites the file at update time, so reads stay simple. Deletion vectors — marking individual rows as deleted and filtering them at read time — move Delta toward the LSM merge-on-read end of the spectrum, trading read work for cheaper writes, exactly Cassandra's trade.

The differences are just as instructive:

- **Exact state vs merged state.** Delta's log names the precise set of live files for every version, so a read never merges competing versions of a row. Cassandra has no such manifest; reads merge across SSTables and resolve by timestamp, last-write-wins.
- **Snapshots.** Because every Delta version's file set is recorded, time travel and snapshot isolation come for free. Cassandra keeps only the current merged view; yesterday's state is gone once compaction passes.
- **Layout.** SSTables are sorted by partition/clustering key for point lookups. Parquet files are columnar, built for scanning a few columns across many rows, with per-file stats for skipping whole files.
- **Consistency.** Delta gives ACID snapshot isolation with conflict detection between concurrent writers. Cassandra gives tunable consistency and availability under partition, accepting that replicas converge eventually.

Same underlying trick — never mutate, append and clean up later — pointed at opposite ends of the workload spectrum: Cassandra at high-throughput point operations across a cluster, Delta at analytical scans over files in object storage.

## How a reader reconstructs the table

So how does a reader know which files are the table *right now*, out of everything sitting in the folder? It replays the log.

Starting from version 0, the reader applies each commit's actions in order, maintaining a set of live files:

- `add` puts a file into the live set
- `remove` takes a file out of the live set (the file itself stays on disk)
- `metaData` replaces the schema and table configuration; the latest one wins
- `protocol` sets the minimum reader/writer versions the reader must support

Walk through the lab versions. Version 0 adds two files — live set: {Asha's file, Bala+Chitra's file}. Version 1 adds Deepak's file. Version 2 adds the rewritten Bala+Chitra+Esha file and removes the old Bala+Chitra file. Version 3's UPDATE adds a rewritten file and removes its predecessor. Version 4's DELETE only removes Deepak's file. After replaying all five commits, the live set is two files, and those two files *are* the table. Everything else in the folder — tombstoned files, orphans — is ignored.

Three consequences fall out of this design:

- **Snapshot isolation.** A reader picks a version when it starts and reads exactly that version's live set, even if a writer commits version 5 mid-read. Writers record the version they based their work on (`readVersion` in the commitInfo above); if another writer commits first and the two conflict, one of them fails and retries rather than silently overwriting. That is the ACID story, implemented with nothing but files and atomic renames.
- **Time travel is free.** Reconstructing version 2 instead of the latest is the same replay, stopped early. There is no separate history mechanism.
- **Planning uses the stats.** The `add` actions carry per-file min/max stats, so during query planning the reader can skip live files whose stats rule them out, without opening them. Data skipping happens at replay/planning time, from the log alone.

The obvious cost: replay grows with history. A table with a hundred thousand commits makes every reader process a hundred thousand JSON files before reading a single row. Hold that thought; checkpoints, below, are the answer.

## History and time travel

Because every version is a commit in the log, history is just reading the `commitInfo` lines back — the git log of the table. And as noted above, time travel is the same replay stopped at an earlier version: after the MERGE, reading version 0 still showed Bala at salary 200.

![History and time travel to version 0](/images/delta-lake/history-timetravel.png)

Practical uses: undo a bad pipeline run (RESTORE), reproduce the exact snapshot a report or ML training run used, debug when data went wrong, answer as-of audit questions, verify a backfill by diffing versions. The limits are equally concrete: VACUUM's retention eventually deletes the old files and ends time travel (Part 2 shows this happening), and a past version is read-only — it is not a branch you can write to. For that there is CLONE.

A few filesystem details worth knowing: commits are first staged in a `_commits` folder and renamed into `_delta_log`; that rename is the atomic moment a version becomes visible. The `.crc` files next to each commit JSON are Hadoop checksum sidecars, not Delta data — Delta's own commit checksum is a separate thing. And if you run this lab yourself and see an `InterruptedException` stack trace *after* the output prints, that is Spark shutdown noise, not a failed write.

## Checkpoints (versions 5 and 6)

Replaying the log from version 0 on every read does not scale with history length. So periodically Delta writes a **checkpoint**: a Parquet file capturing the table state as of a version — which files are live, the current metaData and protocol — plus a small `_last_checkpoint` file pointing at it. A reader starts from the checkpoint and replays only the commits after it.

In summary, a checkpoint is the cached result of the log replay a reader would otherwise compute on the go.

In this lab, setting `delta.checkpointInterval` to 5, version 5 (the ALTER itself, with a fresh `metaData` action) immediately produced `00000000000000000005.checkpoint.parquet` and `_last_checkpoint`, using the new interval right away. Inside, the checkpoint has 7 rows — one per action — with columns for each action type (`txn`, `add`, `remove`, `metaData`, `protocol`, `domainMetadata`) and exactly one column populated per row. The 2 `add` rows are the current table files. Row order is meaningless; it is a state snapshot, not a sequence. The git analogy is a packfile.

Running the same ALTER again created version 6, an identical SET TBLPROPERTIES commit with **no** checkpoint, because 6 is not a multiple of 5. The next checkpoint lands at version 10. At toy scale the checkpoint was 17 KB, larger than all my JSON commits combined. Checkpoints pay off when history is long, not when the table has four rows.

What a checkpoint is not: not a data backup, not a version, and it does not delete the JSON commits. It is a disposable cache — delete it and readers just replay more log.

## The mental model so far

- A Delta table is a folder: immutable Parquet files, and a `_delta_log` that says which files count.
- Every write is a new version: data files first, then one commit JSON naming the adds and removes. The rename of that JSON is the atomic publish.
- Updates, deletes, and merges are copy-on-write at file granularity, with tombstones retaining old files for time travel.
- Per-file stats in the log power data skipping; how well they work depends on how data is organized across files.
- Checkpoints cache the log replay so reads stay fast as history grows.

Next, Part 2: data organization — OPTIMIZE, VACUUM, partitioning, Z-ordering, and liquid clustering, including why the shape of a space-filling curve matters.

Code: [github.com/aadithramia/Spark_Deltalake](https://github.com/aadithramia/Spark_Deltalake)
