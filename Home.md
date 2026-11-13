**English** · [中文](Home.zh)

# dbgraph

Database structure the agent already knows, so it answers with **one tool call instead of five**.

A DSH plugin that indexes a remote database's *catalog* — every table, column, comment, key, index, and a bounded sample of enum literals — into a local SQLite index under `~/.dsh/dbgraph`. The model reads that index (plus a digest placed in the system prompt) instead of spending round-trips on `SHOW TABLES` and `DESCRIBE`, then fetches actual rows with exactly one query.

```sh
dsh plugin --profile web add dsh-plugin-dbgraph
```

## Why

Without an index, answering *"what is 张三's password?"* looks like this: `SHOW TABLES` → `DESCRIBE sys_user` → a wrong `WHERE status = 1` → a corrected one → 2,000 rows into the transcript. Four model turns, four round trips, two wrong guesses.

**The expensive part is not the database — it is the model's turns.** Each one costs seconds; a 100 ms query does not.

## The eight operations

| Operation | Answers |
|---|---|
| `connections` | Configured connections and their index state |
| `schema` | One connection's structural overview |
| `objects` | Tables matching a word, ranked |
| `columns` | One table's columns |
| `find` | Words → table and columns, **offline**, then ONE parameterized read |
| `sql` | One statement, or up to **six** in a batch |
| `impact` | What a change to a table reaches |
| `refs` | What references a table |

`find` is the fast path. `where` accepts nine operators — `eq, ne, gt, gte, lt, lte, in, like, is_null` — all parameterized and closed to a known vocabulary, plus up to three `order` terms. Batch `sql` runs statements in order: one failing does not stop the rest, and one that never ran says `skipped: <reason>` instead of a server error.

## Structure local, data online

| | Where | Why |
|---|---|---|
| Tables, columns, comments, keys, indexes, enum samples, row estimates | **Local index** | Zero network, offline, no credential needed to ask what a column means |
| Actual row values | **Always the server** | A cached password is a wrong password |

Two levels: **L1** (names and types, inline, seconds) and **L2** (comments, keys, indexes, row estimates, enum samples). A failed enrichment never discards the structural snapshot.

## Performance, measured

Against a production Doris warehouse (read-only account, 29.2 M rows per partition):

| | Time |
|---|---|
| Local resolution + SQLite | 0.3 ms |
| Network round trip alone (`SELECT 1`, warm pool) | 32 ms |
| `find` with three named columns | 35 ms |
| `find` reading all 27 columns | 126–902 ms |
| `count(*)` over one partition | 1039 ms |

The plugin's own work is free; what costs time is **width** and **aggregation**. So a `find` that reads every column of a table ten columns or wider says so in its answer, with the measured multiplier, and every session warms each connection with one `SELECT 1` so the ~110 ms of TCP and authentication is not charged to your first question.

Index writes run in a Rust kernel (napi `AsyncTask`): 500 tables / 10,000 columns in **218 ms** versus 1992 ms for the JavaScript writer — and the blocking cost on the host drops 59×. The JavaScript writer remains the parity reference and the fallback.

## Masking

Sensitive columns (`password`, `passwd`, `pwd`, `secret`, `token`, `salt`, `id_card`, …) come back as `[REDACTED]`. Credentials never live in `connections.json`: a connection stores a credential *reference*, resolved through the host's `ctx.credentials` seam on each operation.

## Human entry points

- `/dbgraph status | index | connections | add | remove` — no model turn spent
- The system-prompt digest lists every indexed table, so the model can name one without asking

## Links

- [GitHub](https://github.com/CC19990113/dsh-plugin-dbgraph)
- [npm](https://www.npmjs.com/package/dsh-plugin-dbgraph)
- [README](https://github.com/CC19990113/dsh-plugin-dbgraph#readme)
