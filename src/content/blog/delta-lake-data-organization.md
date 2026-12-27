---
title: 'Delta Lake - Data Organization'
description: 'Part 2 of learning Delta Lake hands-on: OPTIMIZE, VACUUM, partitioning, Z-ordering, and liquid clustering — how files are organized so data skipping actually works.'
pubDate: 'Dec 27 2026 14:12'
tags: ['delta-lake', 'spark', 'data-engineering']
---

[Part 1](/posts/delta-lake-a-primer) covered how Delta Lake writes: immutable Parquet files, an append-only transaction log, copy-on-write updates, tombstones, and checkpoints. This part covers how the data is *organized* across files: OPTIMIZE, VACUUM, partitioning, Z-ordering, and liquid clustering. Same lab, same tiny `employees` table, code in [Spark_Deltalake](https://github.com/aadithramia/Spark_Deltalake).

## The problem: files are neighborhoods

Part 1 introduced per-file stats: every `add` action in the log carries min/max values per column, and a reader skips files whose stats rule them out for a query. That only helps if similar values live in the same files. If salaries are scattered randomly, every file's min/max spans nearly the whole range, no file can be skipped, and every query reads everything.

Two failure modes accumulate naturally:

- **Many small files.** Every append, merge, and update writes new files. Thousands of tiny files mean thousands of file opens per query, and per-file overhead dominates.
- **Scattered values.** Rows arrive in ingestion order, not query order. Stats overlap everywhere; data skipping is useless.

One more constraint from Part 1 shapes everything below: by default, per-file stats cover only the **first 32 columns** of the schema (`delta.dataSkippingNumIndexedCols`). A filter on column 40 gets no data skipping at all, no matter how well organized the files are. So column ordering is a design decision: columns that queries filter on — and especially clustering columns — belong early in the schema. The limit can be raised, at the cost of a larger transaction log, since stats are stored per file per column.

Data organization is the discipline of fixing both: pack rows into right-sized files, and arrange which rows share a file so that each file is a *neighborhood* of similar values. Everything below is a different tool for that job.

## OPTIMIZE: bin-packing

Plain `OPTIMIZE` does exactly one thing: compact small files into larger ones (target size around 1 GB by default in open-source Delta; tunable). It does not sort, cluster, or change any rows.

In the lab, after the Part 1 operations the table had 2 active files. OPTIMIZE produced version 7:

![OPTIMIZE step output and version 7 commit](/images/delta-lake/optimize-output.png)

Details worth noticing:

- 2 active files became 1 (955 bytes, 4 rows — toy scale, same mechanics).
- The `add` and `remove` actions carry `dataChange: false`. The rows did not change, only their file layout. That flag matters downstream: streaming readers and change data feed can ignore pure reorganization instead of reprocessing the same rows.
- Nothing was physically deleted. The 2 old files are tombstoned and still on disk, so time travel to earlier versions still works. Physical deletion is a separate, deliberate step.
- The commit records empty `zOrderBy` and `clusterBy` — plain OPTIMIZE organized nothing, it only packed.

## VACUUM: physical cleanup, and the end of time travel

VACUUM deletes files that are no longer referenced by the log and older than a retention threshold (default 7 days). The retention exists to protect readers: someone mid-query on an older snapshot, or a writer that has not committed yet, may still need those files. Deleting them early breaks that reader.

A dry run lists what would go, deleting nothing. In the lab it listed exactly 6 files: the 5 tombstoned files from Part 1's operations plus the orphaned empty file from DELETE. Then the real VACUUM, with retention forced to 0 hours for the lab:

![VACUUM dry run, VACUUM, and time travel failing afterwards](/images/delta-lake/vacuum-output.png)

- VACUUM writes two commits of its own: VACUUM START (version 8, `numFilesToDelete: 6`) and VACUUM END (version 9, 6 deleted), plus a `_last_vacuum_info` file.
- The folder went from 7 Parquet files to the 1 active file. Current table unchanged: same 4 rows.
- Time travel to versions 0–6 is now unreadable — the log still describes those versions, but their data files are gone. That is by design, and it is why retention is a policy decision, not housekeeping: retention *is* your time-travel window.
- Log cleanup is separate: old commit JSONs are expired by `delta.logRetentionDuration` (default 30 days), independent of VACUUM.

## Partitioning: folders per value

The oldest organization tool: partition the table by a column, and rows are stored in folders named by value, like `dept=eng/`, `dept=sales/`. The partition value lives in the path, not inside the files, and each commit's `add` actions record `partitionValues`.

![Partitioned table folder tree](/images/delta-lake/partitioning-output.png)

Partitioning gives exact pruning: a query filtering `dept = 'eng'` never looks in other folders. In the lab's partitioned table (90 rows, three departments), the commit's `add` actions carry paths like `dept=eng/part-...` with `partitionValues: {"dept": "eng"}`, and `dept` does not appear in the file stats at all — it is not stored in the files, only in the path. The constraints are equally exact:

- **Low cardinality only.** Partition by date or department: fine. Partition by user ID: millions of folders, each with tiny files — the small-file problem, weaponized.
- **Rigid.** Changing the partition scheme means rewriting the table. Skewed values mean skewed folder sizes.
- **One dimension.** You partition by the column you filter on most; other columns get no help.

The standard pattern is coarse partitioning (date, region) plus clustering within partitions, which is where the next two tools come in.

## Z-ordering: a clause on OPTIMIZE

Z-ordering is an instruction attached to a single OPTIMIZE run: when merging files, organize rows by these columns so similar values co-locate.

```sql
OPTIMIZE employees ZORDER BY (salary)
```

Under the hood, values from the chosen columns are interleaved bit by bit into a single Z-order (Morton) value, rows are sorted by it, and files are cut from that sorted stream. Multi-dimensional closeness becomes one-dimensional closeness, approximately. Each resulting file covers a tight range in all the Z-ordered columns at once, so min/max stats become selective and data skipping works.

![ZORDER BY run and its commit](/images/delta-lake/zorder-output.png)

In a separate test table — 200 rows appended in four batches, so four files with almost completely overlapping salary ranges (each spanning roughly 100–1090) — `OPTIMIZE ... ZORDER BY (salary)` compacted them into one file, and the commit records `zOrderBy: ["salary"]` with `dataChange: false`, same as plain OPTIMIZE.

Characteristics:

- **Per-run and forgotten.** The table does not remember the Z-order columns. New appends land unorganized until the next Z-ordered OPTIMIZE, and every run re-sorts everything it touches.
- **Column choice matters.** Pick 1–4 columns that queries actually filter on. More columns dilute the clustering benefit for each.
- **Works everywhere.** Z-ordering is plain open-source Delta; no platform dependency.

## Liquid clustering: a property of the table

Liquid clustering inverts the relationship. Instead of instructing each OPTIMIZE run, you declare clustering keys once as a table property, and plain OPTIMIZE maintains them:

```sql
CREATE TABLE employees (...) CLUSTER BY (salary)
-- or later:
ALTER TABLE employees CLUSTER BY (salary)
OPTIMIZE employees
```

![Liquid clustering test in open-source Delta](/images/delta-lake/liquid-clustering-output.png)

Three differences from Z-ordering:

- **Incremental.** OPTIMIZE does not re-sort the whole table. It selects files that are not yet clustered plus clustered neighbors whose ranges overlap them, and rewrites only that batch. Already-clustered, disjoint data is untouched, so maintenance cost stays proportional to new data, not table size. (`OPTIMIZE FULL` forces a complete re-clustering when needed.)
- **Keys can change.** Alter the clustering columns without rewriting the table; subsequent OPTIMIZE runs converge the layout gradually.
- **Hilbert curve instead of Morton.** Liquid clustering maps rows along a Hilbert space-filling curve, which preserves locality better than Z-order (next section).

Liquid clustering arrived Databricks-first, but it is no longer Databricks-only: in this lab, open-source Delta 3.3.3 accepted `CREATE TABLE ... CLUSTER BY (salary)`, recorded the clustering columns in a `delta.clustering` domain metadata entry, and plain `OPTIMIZE` maintained them — the commit carries `clusterBy: ["salary"]` and `isFull: false`, marking it as an incremental pass rather than a full re-clustering. One protocol detail to check before adopting: the table's minimum writer version jumped to 7 with a `clustering` writer feature, so older writers can no longer write to it. Verify support on your platform and Delta version, and check what else reads or writes the table.

## Space-filling curves: the idea underneath Z-ordering and liquid clustering

This is the one genuinely new idea in this part, and it deserves a slow explanation, because everything about Z-ordering and liquid clustering is just an application of it.

### The problem: points in space, rows in a line

Each row is a point in a multi-dimensional space. Take two clustering columns, salary and id: every employee is a point in that 2D plane. Add department and it is a 3D space. Queries filter on regions of that space — "salary between 200 and 300 and id below 1000" is a rectangle.

But storage is one-dimensional. A file is a sequence of rows in some order, and a table is a sequence of files. Deciding the layout means deciding a single ordering of all points, then cutting that ordering into file-sized segments. Which rows share a file — and therefore what min/max stats each file gets — is entirely determined by the ordering.

The naive ordering, sort by one column, sacrifices the rest. Sort by salary and each file covers a tight salary range, but ids inside it are scattered across the full range, so an id filter can skip nothing. Sort by id and the reverse happens. There is no ordering that is simultaneously sorted by two columns; that is the fundamental tension.

### The trick: draw one line through every point

A space-filling curve resolves the tension approximately. Draw a single continuous line that passes through every cell of the grid, visiting one neighborhood at a time before moving to the next, the way you would mow a lawn in strips rather than teleporting around the yard. Then define each row's sort key as its position along that line.

Rows close together along the line are close together in the multi-dimensional space — not perfectly, but in all dimensions at once, which no single-column sort can offer. Cut the line into segments and each segment becomes a file covering a compact region of the space. Its min/max stats are tight on every clustered column, so a query rectangle overlaps only the few files whose regions intersect it, and data skipping discards the rest without opening them.

That is the entire mechanism. Z-ordering and liquid clustering differ only in which line they draw.

### Two lines: Morton (Z-order, used by ZORDER BY) and Hilbert (used by liquid clustering)

![Morton (Z-order) curve, used by OPTIMIZE ... ZORDER BY, vs Hilbert curve, used by liquid clustering](/images/delta-lake/zorder-vs-hilbert.png)

The **Morton (Z-order) curve**, used by `OPTIMIZE ... ZORDER BY`, is built by interleaving the bits of the coordinates: take salary and id in binary, alternate their bits, and the result is the sort key. It is cheap to compute, and it produces the characteristic Z pattern — but look at the jumps. The line repeatedly leaps diagonally across the grid. Points adjacent along the line can be far apart in the space, and a square query region is entered and exited many times — in the diagram's shaded square, the Morton line enters 4 times against Hilbert's 3, and the gap widens with grid size. Each entry means another file to open, and files straddling a jump carry inflated min/max ranges.

The **Hilbert curve**, used by liquid clustering (`CLUSTER BY`), snakes continuously: every step moves to a neighboring cell, no jumps, ever. Neighborhoods along the line are genuine neighborhoods in the space. A query region intersects the line in fewer, longer runs, files cover tighter regions, and skipping discards more. Same idea, strictly better locality — at the cost of a more expensive curve computation, which is why it arrived later.

### Parallels from elsewhere

If the idea feels unfamiliar, it has been hiding in other systems:

- **Geohash** encodes latitude/longitude by interleaving bits — literally Morton order on a map. Nearby places usually share a geohash prefix, with the same jump artifacts at cell boundaries.
- **Database indexes** face the same tension: a B-tree sorts by one column order, which is why multi-column indexes are ordered by their most selective prefix column. Space-filling curves are the answer when no single column deserves to go first.
- **Cassandra's clustering columns** sort rows within a partition by the declared column order — again one dimension first, the rest subordinate. Delta's clustering is what you reach for when queries filter on several columns with no natural priority.

### Why liquid clustering's incrementality follows from the curve

The curve picture also explains liquid clustering's best property. Once data is laid out along the Hilbert line, each file owns a known segment of the line. New appends arrive as unorganized files whose points scatter across segments. To restore order, OPTIMIZE only needs to rewrite the new files together with the existing files whose segments they overlap — merging points back into their stretches of the line. Segments with no new points are already correct and stay untouched. Maintenance cost tracks new data, not table size. Z-ordering, being a per-run instruction with no memory of the layout, cannot do this: every run re-sorts whatever it touches from scratch.

## Putting it together

| Tool | What it does | Remembered by table? | Cost profile |
|---|---|---|---|
| Partitioning | Folder per value, exact pruning | Yes, in layout | Rigid; low-cardinality only |
| OPTIMIZE | Pack small files into big ones | No | Rewrites touched files |
| Z-ordering | Co-locate similar values, Morton curve | No, per-run clause | Re-sorts on every run |
| Liquid clustering | Co-locate similar values, Hilbert curve | Yes, `CLUSTER BY` property | Incremental; only unclustered + overlapping files |
| VACUUM | Physically delete unreferenced files | Retention policy | Ends time travel past retention |

Three generations of the same idea: physical folders (partitioning), periodic re-sorting (Z-ordering), continuous tidying (liquid clustering). A sane default: partition coarsely if a natural low-cardinality filter exists, cluster on the columns queries filter by, run OPTIMIZE regularly, and set VACUUM retention to the time-travel window you actually need.

Code: [github.com/aadithramia/Spark_Deltalake](https://github.com/aadithramia/Spark_Deltalake)
