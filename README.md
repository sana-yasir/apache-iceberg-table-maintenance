# Iceberg table maintenance, planned before it runs

A sanitized rebuild of the maintenance logic I put in front of Iceberg tables, with a made-up `analytics.orders` table instead of anything real. It plans compaction, snapshot expiry and orphan cleanup, and checks schema changes. It deletes nothing.

## Where the cost actually hides

Nobody's Iceberg bill is the data. It's the shape of the data. A streaming job committing every few minutes leaves thousands of 40 MB files, and every query pays to list them, open them and read their footers before it reads a single row. Planning time goes up, scan parallelism gets lopsided, and the table feels slow in a way that has nothing to do with its size.

The second cost is snapshot metadata. Every commit adds manifests, and every retained snapshot keeps its files alive. Compaction without snapshot expiry saves nothing — you've written bigger files and kept the small ones too. That's the part people miss when they schedule `rewrite_data_files` and wonder why storage grew.

## Why a dry run first

The procedure calls are one line each. The decisions inside them are not: which partitions are actually unhealthy, how far back time travel has to reach, which old snapshot is tagged for an audit and must not expire. `src/planner.py` makes those decisions from the metadata and prints a plan with reasons, including the partitions it skipped and why. A plan can be read in review. A procedure call that already ran cannot.

The order in `sql/maintenance.sql` matters for the same reason: compact first, expire snapshots second (that's what releases the old files), remove orphans last and only past a grace period. An unreferenced file is not automatically garbage — it might belong to a writer that hasn't committed yet. Deleting that file is the classic maintenance accident, and the grace period is the whole defence.

## What's in here

- `src/planner.py` — bin-packs small files by partition toward a 512 MB target, skipping partitions that are already healthy or down to a single small file. Snapshot expiry takes a retention window plus keep-last-N, and never expires a tagged snapshot or a branch head. Orphan candidates must be unreferenced and older than the grace period; younger ones are reported, not hidden, because a growing count there means a writer is failing mid-commit.
- `src/schema_evolution.py` — checks a proposed schema against Iceberg's rules, matched by field id. Rename is free, adding a column is fine, dropping one is flagged rather than silent, and only the allowed widenings pass: `int` to `long`, `float` to `double`, decimal precision up at the same scale. `string` to `int` and friends come back breaking, with the reason.
- `src/cli.py` — reads the sample metadata and prints the whole plan as JSON.
- `sql/maintenance.sql` — the Spark procedure calls that execute a plan, with the ordering argued in comments, plus a short Trino variant.
- `sample_data/table_metadata.json` — synthetic files and snapshots, including a tagged snapshot old enough to expire if you weren't careful, and an unreferenced file from an hour ago that must not be touched.

One thing the planner deliberately doesn't model: partition evolution. Iceberg lets you change the partition spec — day to hour as a table grows, say — without rewriting old data, and old files keep the old spec. That's a genuine advantage over Hive-style partitioning, but it means "files per partition" stops being one number, and my per-partition grouping would need to group by spec as well as value before I'd trust it on such a table.

## Running it

```bash
python3 src/cli.py
python3 src/cli.py --retention-days 14 --keep-last 5 --grace-days 7
python3 -m unittest discover -s tests
```

The sample plan's summary, so you can see the shape before running anything:

```json
{
  "compaction_groups": 3,
  "compaction_input_files": 28,
  "compaction_estimated_output_files": 3,
  "partitions_skipped": 2,
  "snapshots_to_expire": 3,
  "snapshots_kept": 5,
  "orphan_candidates": 2,
  "unreferenced_within_grace_period": 1
}
```

Standard library only, so the tests run anywhere. They cover the bin-packing (including three 300 MB files against a 512 MB target, which naive packing strands), tagged snapshots surviving any retention setting, the orphan grace period boundary, and the schema verdicts.

## What I'd do differently

On a real table I wouldn't run this on a schedule and walk away. I'd trigger compaction from file-count and average-size metrics per partition, because a fixed nightly job rewrites quiet partitions for no gain and still falls behind on the busy ones. I'd also add manifest rewriting to the plan — many small commits mean many small manifests, and every query reads those before it reads data.

And the retention window would come from whoever owns the data, not from me. How far back someone might legitimately need to time-travel is a business question; storage cost is just the price of the answer.
