# Frankensqlite #73 sanitized rowid seek-vs-scan fixture

This bundle contains a page-shape-preserving sanitized SQLite database copied from a pre-repair application database backup that reproduces the Frankensqlite #73 invariant violation:

- a rowid table row is visible through scan/range traversal;
- the same `INTEGER PRIMARY KEY` value is invisible to rowid equality lookup;
- `UPDATE ... WHERE id = ?` silently changes zero rows.

## Files

- `frankensqlite-73-rowid-scan-divergence-sanitized.db` — sanitized fixture DB.
- `frankensqlite-73-rowid-scan-divergence-sanitized.db-wal` — empty/32-byte WAL sidecar copied for mode fidelity.
- `repro.sql` — reproduction SQL.
- `repro-output.txt` — observed output from Frankensqlite main.
- `sanitize_sqlite_payloads.py` — sanitizer used to create this fixture from the private source backup.

## Reproduction

Using a Frankensqlite checkout with `fsqlite` built:

```bash
./target/debug/fsqlite frankensqlite-73-rowid-scan-divergence-sanitized.db --batch < repro.sql
```

Key observed output:

```text
'range_singleton_878'
878 | 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'

'point_878_start'
'point_878_end'

'changes_after_update_878' | 0

'eqp_point_878'
2 | 0 | 0 | 'SEARCH tasks USING INTEGER PRIMARY KEY (rowid=?)'

'eqp_range_singleton_878'
1 | 0 | 0 | 'SCAN tasks'
```

## Fixture metadata

- affected table: `tasks`
- table rootpage: `5`
- DDL includes `id INTEGER PRIMARY KEY AUTOINCREMENT`
- `PRAGMA journal_mode;` => `wal`
- `PRAGMA page_size;` => `4096`
- `PRAGMA mmap_size;` => `0`
- `PRAGMA foreign_keys;` => `0`
- `PRAGMA page_count;` => `1116`
- `PRAGMA freelist_count;` => `21`
- `PRAGMA quick_check;` => `ok`
- `PRAGMA integrity_check;` => `database disk image is malformed: page 7 is never used`

## Sanitization notes

This is not a SQL rebuild. A SQL rebuild would destroy the page shape that carries the bug. Instead, the sanitizer preserves page count, b-tree cells, rowids, payload lengths, and overflow layout while replacing record TEXT fields with repeated `x` bytes and BLOB fields with zero bytes. It leaves `sqlite_master`/schema pages parseable, then scrubs known local path/user substrings with same-length placeholders.

A `strings` scan after sanitization was checked for known private substrings such as local user names, home-directory path markers, workspace names, and repo names; none of those known substrings remain. The database schema itself remains visible because Frankensqlite needs it to open and route the repro query.

## Caveat

The fixture is intentionally pathological beyond the minimal issue-body example: the nearby scan range returns duplicated/out-of-order rows around `878/879/880`. That is useful for debugging because it preserves the real malformed legacy page shape, but the core assertion for issue #73 is the singleton case:

```sql
SELECT id,title FROM tasks WHERE id BETWEEN 878 AND 878 ORDER BY id; -- sees row 878
SELECT id,title FROM tasks WHERE id = 878;                            -- misses row 878
UPDATE tasks SET title = 'UPDATED_BY_POINT' WHERE id = 878;           -- changes() = 0
```
