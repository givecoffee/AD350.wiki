# AD350 Practicum Wiki

Week-by-week tracking of issues, pull requests, branches, and notes for the AD350 coursework hosted at [[givecoffee/AD350](https://github.com/givecoffee/AD350)](https://github.com/givecoffee/AD350).

## Topics

- **Focus** — the main thing the week was about, in one line
- **GitHub Issues** — every issue opened or worked on that week
- **Pull Requests** — every PR opened, merged, or reviewed
- **Branches** — branches created for the week's work
- **Notes** — anything worth remembering (decisions made, things that broke, what carried over to the next week)

Links go to GitHub directly. If a link 404s, the branch was probably deleted after merge — that's expected.

---

### Week 1 - Supabase provisioning and environment setup

**Focus:** Stand up the Postgres instance on Supabase and confirm the local dev environment matches the assignment requirements.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/1
- https://github.com/givecoffee/AD350/issues/3
- https://github.com/givecoffee/AD350/issues/5

**Pull Requests**
- https://github.com/givecoffee/AD350/pull/2
- https://github.com/givecoffee/AD350/pull/4

**Branches**
- https://github.com/givecoffee/AD350/tree/1-provision-supabase-postgresql-instance
- https://github.com/givecoffee/AD350/tree/setup/week1-version-check

**Notes**
- Provisioned the Supabase Postgres instance and confirmed connection from local tooling.
- Locked in version check workflow so later weeks don't drift on Postgres or psql versions.

---

### Week 2 - Mapping Real World Data to Postgres Types

**Focus:** Design and implement PostgreSQL schema for plant management, demonstrate proper data type selection, document type justifications, and create comprehensive SQL examples.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/6
- https://github.com/givecoffee/AD350/issues/7
- https://github.com/givecoffee/AD350/issues/8
- https://github.com/givecoffee/AD350/issues/9

**Pull Requests**
- https://github.com/givecoffee/AD350/pull/30
- 2
- 3

**Branches**
- https://github.com/givecoffee/AD350/tree/schema/week2-type-analysis
- https://github.com/givecoffee/AD350/tree/schema/week2-plants-table
- https://github.com/givecoffee/AD350/tree/test/week2-sample-data
- https://github.com/givecoffee/AD350/tree/docs/week2-submission

**Notes**
- Ran into UUID issue, decided to set default if there is none to generate a random UUID.
- JSONB Syntax - there was confusion between single quotes and JSON format.

---

### Week 3 - Building "StreamFlix" & The Big Data Threshold 

**Focus:** Build StreamFlix schema with movies table, handle schema evolution through ALTER/RENAME operations, and explain vertical vs horizontal scaling for high-velocity data.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/10
- https://github.com/givecoffee/AD350/issues/11
- https://github.com/givecoffee/AD350/issues/12
- https://github.com/givecoffee/AD350/issues/13
- https://github.com/givecoffee/AD350/issues/14

**Pull Requests**
- 1
- 2
- 3

**Branches**
- https://github.com/givecoffee/AD350/tree/feature/week3-streamflix-movies-schema
- https://github.com/givecoffee/AD350/tree/feature/week3-alter-rename-columns
- https://github.com/givecoffee/AD350/tree/feature/week3-temporary-session-table
- https://github.com/givecoffee/AD350/tree/demo/week3-truncate-drop-comparison
- https://github.com/givecoffee/AD350/tree/docs/week3-big-data-scaling-strategy

**Notes**
- TRUNCATE vs DROP finally made sense—one keeps the table structure alive, the other completely nukes it from orbit.
- Temporary tables disappear after session ends, perfect for tracking active users without polluting the main schema.
- 500M events/hour is where Postgres starts sweating—that's when you bail to Spark for horizontal scaling instead of throwing more RAM at a single box.

---

### Week 4 - Building the Referential Bridge

**Focus:** Implement foreign key constraints between movies and ratings tables to prevent orphaned records and demonstrate referential integrity protection.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/15
- https://github.com/givecoffee/AD350/issues/16
- https://github.com/givecoffee/AD350/issues/17
- https://github.com/givecoffee/AD350/issues/18
- https://github.com/givecoffee/AD350/issues/19

**Pull Requests**
- 1
- 2
- 3

**Branches**
- https://github.com/givecoffee/AD350/tree/feature/week4-ratings-foreign-key
- https://github.com/givecoffee/AD350/tree/test/week4-seed-ratings-data
- https://github.com/givecoffee/AD350/tree/test/week4-illegal-insert
- https://github.com/givecoffee/AD350/tree/test/week4-protected-delete
- https://github.com/givecoffee/AD350/tree/docs/week4-schema-on-write-vs-read

**Notes**
- ON DELETE RESTRICT saved us from accidentally nuking ratings when a movie got removed—constraint violations are features, not bugs.
- Tried inserting a rating for movie_id 9999 and Postgres rightfully told us to get lost. Working as intended.
- Schema-on-Write (Postgres) forces clean data upfront; Schema-on-Read (Data Lake) lets you dump messy logs fast and figure them out later when you actually need them.

--- 

### Week 5 - Supabase Performance Tuning

**Focus:** Generate 1 million test ratings, establish baseline query performance with EXPLAIN ANALYZE, create B-Tree index, and measure massive speedup.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/20
- https://github.com/givecoffee/AD350/issues/21
- https://github.com/givecoffee/AD350/issues/22
- https://github.com/givecoffee/AD350/issues/23
- https://github.com/givecoffee/AD350/issues/24

**Pull Requests**
- 1
- 2
- 3

**Branches**
- https://github.com/givecoffee/AD350/tree/test/week5-seed-million-ratings
- https://github.com/givecoffee/AD350/tree/perf/week5-baseline-explain-analyze
- https://github.com/givecoffee/AD350/tree/feature/week5-btree-index-score
- https://github.com/givecoffee/AD350/tree/perf/week5-indexed-verification
- https://github.com/givecoffee/AD350/tree/docs/week5-performance-report

**Notes**
- Sequential Scan on 1M rows took forever—Postgres was checking every single row like a caveman counting on his fingers.
- B-Tree index cut execution time by 88%—turns out binary search beats brute force. Who knew.
- Indexes aren't free lunch—they slow down writes and eat storage, but for read-heavy dashboards they're absolutely worth it.

---

### Week 6 - StreamFlix extra features (JSONB movie metadata)

**Focus:** Extend the existing movies table with a flexible JSONB details column to handle varying metadata without rigid schema changes.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/25
- https://github.com/givecoffee/AD350/issues/26
- https://github.com/givecoffee/AD350/issues/27
- https://github.com/givecoffee/AD350/issues/28
- https://github.com/givecoffee/AD350/issues/29

**Pull Requests**
- 1
- 2
- 3

**Branches**
- https://github.com/givecoffee/AD350/tree/feature/week6-jsonb-details-column
- https://github.com/givecoffee/AD350/tree/feature/week6-heterogeneous-movie-data
- https://github.com/givecoffee/AD350/tree/feature/week6-jsonb-query-operators
- https://github.com/givecoffee/AD350/tree/feature/week6-gin-index-jsonb
- https://github.com/givecoffee/AD350/tree/docs/week6-jsonb-vs-rigid-schema

**Notes**
- Schema change is purely additive: `ALTER TABLE movies ADD COLUMN details JSONB`. Rollback is a single `DROP COLUMN`.
- `->` returns JSON, `->>` returns text. Mixing them up in a `WHERE` clause fails silently because the types don't match.
- Containment operator `@>` is the cleanest way to query JSONB arrays: `details->'cast' @> '["Brad Pitt"]'` reads almost like English.
- GIN indexes are the right index type for JSONB containment queries. B-tree won't help.
- JSONB beats "Swiss Cheese" tables full of NULL columns—each movie stores only what it actually needs instead of leaving 50 empty fields.

---

### Week 7 - The StreamFlix "Curation & Clean-up" Challenge

**Focus:** Write precise PostgreSQL filtering queries using BETWEEN for date ranges, ILIKE for case-insensitive pattern matching, and IS NULL for data quality audits.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/30
- https://github.com/givecoffee/AD350/issues/31
- https://github.com/givecoffee/AD350/issues/32
- https://github.com/givecoffee/AD350/issues/33
- https://github.com/givecoffee/AD350/issues/34

**Pull Requests**
- 1
- 2
- 3

**Branches**
- https://github.com/givecoffee/AD350/tree/test/week7-standardized-catalog-seed
- https://github.com/givecoffee/AD350/tree/feature/week7-90s-classics-filter
- https://github.com/givecoffee/AD350/tree/feature/week7-franchise-keyword-search
- https://github.com/givecoffee/AD350/tree/feature/week7-null-ratings-audit
- https://github.com/givecoffee/AD350/tree/docs/week7-null-handling-explained

**Notes**
- BETWEEN is inclusive on both ends—1990 AND 1999 catches both years, not just 1991-1998.
- ILIKE is PostgreSQL's gift to humanity—case-insensitive pattern matching without wrestling with LOWER() everywhere.
- `WHERE rating = NULL` returns zero rows every time because NULL = NULL is UNKNOWN, not TRUE. Three-valued logic strikes again. Always use `IS NULL`.

---

### Week 8 - The StreamFlix "User Engagement" Analytics Challenge

**Focus:** Write INNER JOIN, LEFT JOIN, and FULL OUTER JOIN queries to connect movies and ratings tables, revealing active reviews, unreviewed movies, and orphaned data.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/35
- https://github.com/givecoffee/AD350/issues/36
- https://github.com/givecoffee/AD350/issues/37
- https://github.com/givecoffee/AD350/issues/38
- https://github.com/givecoffee/AD350/issues/39

**Pull Requests**
- 1
- 2
- 3

**Branches**
- https://github.com/givecoffee/AD350/tree/test/week8-ratings-table-seed
- https://github.com/givecoffee/AD350/tree/feature/week8-inner-join-active-reviews
- https://github.com/givecoffee/AD350/tree/feature/week8-left-join-unreviewed-movies
- https://github.com/givecoffee/AD350/tree/feature/week8-full-outer-join-integrity
- https://github.com/givecoffee/AD350/tree/docs/week8-join-types-comparison

**Notes**
- INNER JOIN is the intersection—only shows rows where both tables have a match. Everything else gets tossed.
- LEFT JOIN keeps all rows from the left table and fills NULLs where the right table has nothing. Perfect for finding gaps.
- FULL OUTER JOIN is the union—everything from both tables shows up, orphans and all. Use this when you need the complete picture for data integrity audits.

---

## Conventions

**Issue titles** follow the format used in Week 1: a verb-led description that maps cleanly onto a branch name. Example: _Provision Supabase PostgreSQL instance_ → branch `1-provision-supabase-postgresql-instance`.

**Branch naming** uses one of two patterns depending on the work:
- `<issue-number>-<short-description>` for issue-driven work (e.g., `1-provision-supabase-postgresql-instance`)
- `<type>/<week>-<short-description>` for setup or recurring work (e.g., `setup/week1-version-check`, `feature/jsonb-movie-details`)

**Pull requests** reference the issue they close with `Closes #N` in the description so the issue auto-closes on merge.

**Wiki updates** happen at the end of each week as part of the dev update. If a week's section is still showing placeholder text, that week hasn't been wrapped up yet.