# Known limitations

**Applies to:** Tables **2.5.0** on Nextcloud **35**. Measured on MariaDB 12.3. The batch size problem was also measured on MariaDB 10.11, MySQL, PostgreSQL and SQLite (see [How we measured](#how-we-measured)). Other versions may behave differently.

## TL;DR

- **The limit is cells, not rows.** Cells = rows × columns. When you open a table, Tables loads **every row** of it at once.
- **Rule of thumb:** each loaded cell needs about **1.3 KB** of PHP memory. With PHP `memory_limit = 512M`, opening a table fails at about **390,000 cells**. With `1G` it is about **780,000 cells**. (Calculated from the measurements below; the exact boundary was not measured.)
- **Slow before it fails.** On MariaDB, 25,000 rows × 10 columns took about **6 seconds** to load, 50,000 rows about **44 seconds** (only with `memory_limit = 1G`; at 512M it fails).
- **Writing is cheap, unless the table is widely shared.** Each user with access adds work to every row change.
- **Big imports are slow:** about **25 rows per second**. 10,000 rows take about 7 minutes.

Approximate maximum rows you can open, by number of columns:

| Columns | `memory_limit = 512M` | `memory_limit = 1G` |
|---:|---:|---:|
| 5 | ~78,000 (estimate) | ~156,000 (estimate) |
| 10 | **~38,000** (25k OK, 50k failed) | ~78,000 (50k OK, 100k failed) |
| 20 | ~19,000 (estimate) | ~39,000 (estimate) |
| 30 | **~13,000** (25k failed) | ~26,000 (25k OK) |

"Estimate" means calculated from the 1.3 KB rule, not measured. Long texts (for example big rich text cells) need more memory per cell, so the real limit is lower for them.

## What you will notice

| Symptom | Likely cause | Section |
|---|---|---|
| A table takes many seconds to open, or shows "Could not load rows" | Too many cells, all loaded at once | [Opening large tables](#opening-large-tables) |
| A table got slower although it did not grow | Other tables on the instance grew (MariaDB 10.11) | [Slow loading on MariaDB](#slow-loading-on-mariadb) |
| Search in the table lags | Search runs in the browser over all rows | [Search, filter, sort and export in the browser](#search-filter-sort-and-export-in-the-browser) |
| Deleting a row takes a second or more | Missing database index | [Deleting rows](#deleting-rows) |
| Editing a row in a shared table is slow, the activity list explodes | Work per user with access | [Shared tables and activity](#shared-tables-and-activity) |
| An import runs for ages, fails, or imports nothing | Import is row by row and memory-hungry | [Import](#import) |

---

## Opening large tables

**What happens.** Opening a table or a view loads all its rows and cells in one request. The server builds everything in memory before sending it.

**When.** At about **390k cells** with 512M, **780k cells** with 1G. The failure is an HTTP 500 ("Allowed memory size exhausted"). It comes **late**: after 30 to 110 seconds in our tests.

**Why.** The web interface has no paging towards the server. Only the display is paged (100 rows per page by default). In addition, every cell value is sent twice in the response, which makes it about twice as big as needed.

**The same applies to:** unfiltered views, the API v1 row endpoints without `limit`, public link shares, and (from code reading, not measured) Applications pages and the interactive table widget in Text, Talk and Collectives.

**What you can do today:**

- **Admins:** raise PHP `memory_limit` for the web server, not only for the command line: in the PHP-FPM pool (`php_admin_value[memory_limit]`), the php.ini used by Apache's mod_php, or the `PHP_MEMORY_LIMIT` environment variable of the Docker Hub `nextcloud` image. 1G doubled the limit in our tests. The limit applies per PHP process, so check that the number of PHP workers (`pm.max_children`, `MaxRequestWorkers`) × limit still fits your RAM.
- **Admins:** check wall-clock timeouts too, a 50k-row table took 44 seconds even with enough memory: nginx `fastcgi_read_timeout` / `proxy_read_timeout` (default 60 s), Apache `Timeout` / `ProxyTimeout`, PHP-FPM `request_terminate_timeout`. Most of the time is spent waiting for the database, which PHP's `max_execution_time` does not count on Linux.
- **Users:** work with **filtered views**. Only matching rows are loaded, so a view showing 10% of the rows needs about 10% of the memory. It is not 10% of the time, though: on MariaDB with default settings a view showing 11% of a 100k-row table still took 11 s (see [Slow loading on MariaDB](#slow-loading-on-mariadb)). A view that hides columns should also help, because only the view's columns are loaded. (The column part comes from code reading; we did not measure it.)
- **Users:** keep tables narrow. Fewer columns means more rows fit.
- **Integrations:** use the paginated API, for example `GET https://nextcloud.example.com/index.php/apps/tables/api/1/tables/{id}/rows?limit=100&offset=0`. Paginated requests took **30–75 ms** at any table size up to 200k rows (unsorted tables; paginated views were not measured, and they still evaluate filters and sorting over the whole table). Keep page sizes below 1,000: on MariaDB, 1,000 or more hits the slow path described below. The public link share API caps `limit` at 500.

Discussion: [#3358](https://github.com/nextcloud/tables/issues/3358). Related: [#941](https://github.com/nextcloud/tables/issues/941), [#1508](https://github.com/nextcloud/tables/issues/1508), [#2158](https://github.com/nextcloud/tables/issues/2158).

**Historic note.** According to [#1422](https://github.com/nextcloud/tables/issues/1422) and [#1508](https://github.com/nextcloud/tables/issues/1508), up to Tables 2.2.0 PostgreSQL could fail completely at about **13,000 rows** (too many query parameters), and Oracle had a similar problem. This was fixed in **2.2.1**. If you run an older version, update.

## Slow loading on MariaDB

**What happens.** On MariaDB, loading time grows much faster than the table: 1k rows 0.08 s, 10k rows 1.2 s, 25k rows 5.9 s, 50k rows 44 s (MariaDB 12.3, 50k with `memory_limit = 1G`). MariaDB 10.11 is slower still: 25k rows took 9.9 s.

**When.** It gets worse with the size of the table you open. On MariaDB 10.11 it also gets worse with the **total number of rows of all tables on the instance**. Our test instance held about 4.6 million cells.

**Who is affected.** Tables and views with at least 1,000 matching rows. Smaller tables and paginated API requests are not affected.

**Why.** Tables fetches the cells of the rows in batches of 1,000 row IDs. From 1,000 IDs on, MariaDB switches to a different query strategy (setting `in_predicate_conversion_threshold`, default 1000). For these queries that strategy reads far more than needed for every batch: MariaDB 12.3 reads every cell of the opened table's columns, MariaDB 10.11 reads the rows of all tables on the instance.

**What admins can do today:** stop MariaDB from rewriting these queries. Pick the narrowest option that fits your setup:

1. **Only for Nextcloud's connections** (preferred). In `config.php`:
   ```php
   'dbdriveroptions' => [
       PDO::MYSQL_ATTR_INIT_COMMAND => 'SET SESSION in_predicate_conversion_threshold=0',
   ],
   ```
   On PHP 8.4 and newer the constant is `\Pdo\Mysql::ATTR_INIT_COMMAND`. If you already have an init command there, combine both into one. Other databases on the same MariaDB server are not affected. We did not test this variant end to end.
2. **MariaDB server shared with other applications:** set `in_predicate_conversion_threshold = 1001`. Nextcloud sends at most 1,000 values per `IN (...)` list, so for Nextcloud this works like `0`. Lists of 1,001 values or more are still rewritten (measured). Other applications only see a change for lists of exactly 1,000 values.
3. **MariaDB server used only by Nextcloud:** set `in_predicate_conversion_threshold = 0`. This switches the rewrite off completely.

In our tests (median of 3 runs; "batches of 999" is a patched Tables with default MariaDB settings):

| MariaDB | Request | Default (1000) | Set to 0 | Batches of 999 |
|---|---|---:|---:|---:|
| 10.11 | 25k rows × 10 columns | 9.9 s | **1.9 s** | **2.0 s** |
| 10.11 | Filtered view on 100k rows | 10.2 s | **1.1 s** | **1.1 s** |
| 12.3 | 25k rows × 10 columns | 5.8 s | **1.8 s** | **1.8 s** |
| 12.3 | Filtered view on 100k rows | 10.5 s | **0.9 s** | **1.0 s** |

At the SQL level, one batch took 196 ms with 1,000 row IDs and 58 ms with 999 on MariaDB 12.3, and 390 ms vs. 57 ms on MariaDB 10.11.

Memory use does not change, so this does not move the out-of-memory limit.

Be aware:

- **Options 2 and 3 are server-wide.** They affect every database and application on that MariaDB server.
- **Downside of `0`:** the rewrite makes very long `IN (...)` lists faster. In a synthetic test (2 million rows), a lookup of 50,000 IDs took 0.25 s instead of 0.06 s with the rewrite switched off. Applications that send such long lists get slower. Nextcloud itself does not send lists longer than 1,000 values.
- **Nextcloud core** also queries in batches of 1,000 and is rewritten by default too. Plain lookups were equally fast with and without the rewrite in our tests. We did not check every query of Nextcloud core and its apps.
- **Known MariaDB bugs** in the rewrite (for example [MDEV-27937](https://jira.mariadb.org/browse/MDEV-27937), wrong results in some 10.3–10.6 releases) are avoided when it is switched off. Switching it off does not add known bug risk.
- `SET GLOBAL in_predicate_conversion_threshold = 0;` (needs the `SUPER` or `SYSTEM_VARIABLES_ADMIN` privilege) applies only to new connections and is lost on restart. To keep it, add the setting to the `[mysqld]` or `[mariadb]` section of your MariaDB configuration. MariaDB older than 10.3.18 / 10.4.8 ignores it in the configuration file ([MDEV-16871](https://jira.mariadb.org/browse/MDEV-16871)).
- **Test it** on a staging system or watch your slow query log after the change.
- It exists only on MariaDB. MySQL and PostgreSQL do not have this setting.

**Other databases are not affected.** MySQL, PostgreSQL and SQLite use the same query plan for 999 and 1,000 row IDs. Loading times with batches of 1,000 and 999 were the same within noise:

| Database | 25k rows × 10 columns, batches of 1,000 | Batches of 999 |
|---|---:|---:|
| MySQL 8.4 | 1.80 s | 1.82 s |
| MySQL 9.7 | 1.82 s | 1.87 s |
| PostgreSQL 14 | 1.37 s | 1.40 s |
| PostgreSQL 18 | 1.18 s | 1.15 s |
| SQLite | 1.04 s | 1.04 s |

**Affected versions.** Tables 2.2.1 and newer: since then rows are fetched in batches of exactly 1,000. A batch size of 999 in Tables avoids the problem without any server setting, and showed no downside on any of the databases above; see the discussion issue.

Discussion: [#3359](https://github.com/nextcloud/tables/issues/3359).

## Search, filter, sort and export in the browser

**What happens.** The search box, quick filters, column sorting and "Export as CSV" all work in your browser, over every loaded row.

**When.** Search took 1.5 s at 25k rows × 10 columns, and **4.8 s at 25k × 30 columns** (both including a 500 ms input delay). Three times the columns made search about 3–4× slower. The page's JavaScript heap used 210 MB (25k × 10) to 438 MB (25k × 30). We did not measure sorting, cell editing or CSV export time.

**Why.** The browser has all data and recalculates the full list after each change. In the code, the cell lookup grows with rows × columns² (code reading).

**What you can do today:** use filtered views with fewer columns. A view's filters run on the server, so the browser receives less data. There is nothing to configure on the server.

**Export:** CSV export works only for what the browser could load. There is no server-side export of rows.

Discussion: same issue as [Opening large tables](#opening-large-tables).

## Deleting rows

**What happens.** Deleting a single row took **1.3 seconds** on our instance. Deleting many selected rows at once sends one request per row, all at the same time.

**When.** It grows with the **total number of cells on the whole instance**, not with the size of the table. Our instance had about 4.6 million cells. We measured only this one size, and we did not measure bulk delete.

**Why.** The database has no index to find a row's cells directly, so each delete searches all cell tables. A test index made a delete **30× faster** (0.044 s). This index is not part of Tables 2.5.0, and adding it by hand is unsupported.

**What you can do today:** nothing to configure. Bulk delete fires all requests at once, so smaller selections keep the server load lower (code reading, not measured). Bulk delete closes the dialog and clears the selection right away, while the deletions are still running. If some rows fail, you get one "Could not remove row" message per failed row without telling which ones, and the failed rows are no longer selected (reproduced, see [#3357](https://github.com/nextcloud/tables/issues/3357)).

Discussion: [#3360](https://github.com/nextcloud/tables/issues/3360). Related: [#3092](https://github.com/nextcloud/tables/issues/3092).

## Shared tables and activity

**What happens.** Every created, changed or deleted row produces one activity entry **per user with access**. Groups and teams are expanded to their members.

**When.** Updating one cell:

| Table shared with | Time | Database queries | Activity entries |
|---|---:|---:|---:|
| Nobody | 0.05 s | 35 | 3 |
| Group of 50 users | 0.21 s | 187 | 53 |
| Group of 500 users | **1.75 s** | **1,538** | **503** |

Views of the same table did not multiply this in our test (the views were not shared separately).

**Why.** Tables sends the activity to each recipient one by one, for every single row change. Imports go through the same path.

**What you can do today:**

- Share write-heavy tables with **small groups** rather than large groups or teams.
- **Import first, share afterwards.** An import of 10,000 rows into a table shared with 500 users would write about 5 million activity entries (calculated, not measured).

Notifications take the same per-row path, but only reach users who switched them on for that table or view. Those users get one notification per imported row (code reading, not measured). See [Notifications](Notifications#imports).

Discussion: [#3361](https://github.com/nextcloud/tables/issues/3361). Related: [#2871](https://github.com/nextcloud/tables/issues/2871).

## Import

**What happens.** Imports insert rows one by one: about **25 rows per second** with 10 columns.

| Rows (10 columns) | Import time |
|---:|---:|
| 1,000 | 41 s |
| 10,000 | ~7 min |
| 25,000 | ~17 min |
| 50,000 | ~34 min (estimate) |
| 100,000 | not possible at 512M (the upload ran out of memory) |

**Limits found:**

- Files above **4,000 cells** (for example 200 rows × 20 columns) are imported by a **background job** (web interface and the v2 import endpoints; the older import endpoints, including API v1, always import directly in the request). They only run when background jobs run.
- The upload request reads the whole file once just to count its cells. With 512M it failed at **100k rows × 10 columns**, for both CSV and XLSX. XLSX needs more memory than CSV (50k rows: 446 MB vs. 302 MB).
- The background job needs about 40 MB more than the upload request, because it loads the whole file again. Calculated, not measured: a CSV job fails at 512M around 75–80k rows × 10 columns, an XLSX job just above 50k (it used 487 MB at 50k).
- **XLSX files uploaded through the web interface imported 0 rows** while reporting success. CSV works. See [#3354](https://github.com/nextcloud/tables/issues/3354).
- **Multi-selection values given as labels** ("Tag 2, Tag 5") were rejected and imported empty. See [#3355](https://github.com/nextcloud/tables/issues/3355).
- Link values were rejected because our link column did not allow plain URLs. Check the column's link settings before importing.

**Why.** The whole file is held in memory, and each row is written like a manual row change, including activity entries (see [Shared tables and activity](#shared-tables-and-activity)).

**What you can do today:**

- **Admins:** use **system cron** for background jobs (see [Background jobs](https://docs.nextcloud.com/server/latest/admin_manual/configuration_server/background_jobs_configuration.html) in the admin manual). With AJAX or webcron the import job runs inside a normal web request with its timeouts (code reading, not tested).
- **Admins:** give PHP CLI (used by cron) enough `memory_limit`.
- **Users:** prefer **CSV** for uploads. Split very large files.
- **Users:** import into an unshared table, then share it.

Discussion: [#3362](https://github.com/nextcloud/tables/issues/3362). Related: [#3260](https://github.com/nextcloud/tables/issues/3260).

## Missing indexes after upgrading to 2.5.0

**What happens.** Tables 2.5.0 adds indexes on cell values (numbers, dates, selections, users/groups) that make view filters on these columns much faster. New installations get them automatically. **Upgraded installations do not**: `occ setupchecks` and the admin overview then list them as missing, for example `"tables_row_cells_number_cv" in table "tables_row_cells_number"`.

**What admins can do:** run `occ db:add-missing-indices`. Building the indexes on large cell tables can take a while and add load, so do it outside peak hours. The developers measured filters such as "number equals x" on a 100k-row table going from 356 ms to 0.3 ms, with no significant cost for writes ([#3092](https://github.com/nextcloud/tables/issues/3092)).

Text columns get no such index by design, see below.

Known side effect: on installations created with Tables 0.8.0 or newer, the same command also adds a second, identical index on `tables_row_sleeves`. It is harmless apart from a bit of disk space and write overhead ([#2922](https://github.com/nextcloud/tables/issues/2922)).

## Other limits

- **Numbers with 0 decimal places** are cut off, not rounded: `2.7` is shown as `2`. This happens easily after a CSV import with "create missing columns", because the import picks 0 decimal places when the value it samples (in our test: the first row) is a whole number. The stored values are correct: set the column to the right number of decimal places and they show up again ([#3364](https://github.com/nextcloud/tables/issues/3364)).
- **Long identifiers** such as card or tracking numbers belong in a text column. Number columns keep only 14 significant digits (`9007199254740993` becomes `9007199254741000`).
- **Text filters** (`contains`, `ends with`) cannot use an index: text cells have no value index by design (see [Missing indexes after upgrading](#missing-indexes-after-upgrading-to-250)), and a leading wildcard cannot use one anyway.
- **Many views** (code reading, not measured): opening the app counts the rows of every view, one database query each, with the view's filters. Many filtered views on large tables may slow down the app start. Discussion: [#3363](https://github.com/nextcloud/tables/issues/3363).

## How we measured

- **Versions:** Tables 2.5.0 (release tarball), Nextcloud 35.0.3 (community-maintained Docker Hub image `nextcloud:35-apache`, not Nextcloud AIO), **PHP 8.5.13** with OPcache and APCu, **MariaDB 12.3.3** (`innodb_buffer_pool_size = 1G`, otherwise defaults). For the batch size comparison also MariaDB 10.11.19, MySQL 8.4.13 and 9.7.4, PostgreSQL 14.25 and 18.7, and SQLite 3.46.1 (bundled with PHP in the image), each with about 4.6 million cells, measured end to end and at the SQL level.
- **Hardware:** one laptop (Intel i7-13620H, 16 threads, 32 GB RAM). Database, PHP and browser in containers on the same machine, so no network latency.
- **PHP:** `memory_limit = 512M`, with a comparison at 1G. Browser tests used 1G.
- **Data:** seeded directly into the database, so each table's row IDs are contiguous (in real tables they interleave, which can change query plans and timings). Tables with 1k to 200k rows and 10 or 30 columns of mixed types (text, rich text, number, selections, dates, yes/no, stars, link). Average cell size about 43 bytes. About 4.6 million cells on the instance in total.
- **Method:** median of 3 runs per request (5 for writes). PHP peak memory recorded per request. Browser timings with Chromium (Playwright).
- **Rate limiting** was disabled for the test.
- **Fresh installation**, so the value indexes of Tables 2.5.0 were present (see [Missing indexes after upgrading](#missing-indexes-after-upgrading-to-250)).

**Caveats:**

- One machine, one session. **Treat all numbers as indicative.** Times on your hardware will differ. Memory figures should transfer better than times.
- **Everything except the batch size comparison was measured on MariaDB 12.3 only.**
- **Not measured:** server load of bulk delete from the UI (its behaviour in the browser was reproduced with 30 rows), sorting and cell editing in the browser, CSV export time, imports with 20+ columns or with an ID column (update import), tables with hundreds of columns, the table widget in other apps, user placeholder filters such as "me".
- Tables with long texts need more memory per cell than our test data.

See also: [Administration](Administration), [API](API).
