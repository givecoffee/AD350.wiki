# Dev Logs: AD350 Database Technology
---

### Week 1: No SSH Required

Coming from running MySQL on a VPS, the Supabase setup was disorienting. No `apt install`, no `mysql_secure_installation`, no opening ports in ufw, no `.cnf` file to dig through. You fill out a form, pick a region, wait two minutes, and there is a Postgres instance with a connection string ready to go.

The tradeoff is real though. On a VPS you know exactly what is running and where. You can inspect the config, tail the logs, tune `max_connections` yourself. Supabase abstracts all of that. You gain time. You give up visibility into the layer underneath.

The first query was just `SELECT version();` to confirm the connection. PostgreSQL 15, running on hardware I will never touch.

---

### Week 2: Type Decisions That Actually Matter

MySQL and Postgres handle types differently in a few places that bit me early on. MySQL is more permissive about what it will accept into a column. Postgres is stricter, and that strictness is useful.

The plant schema this week had a `price` column. In MySQL I probably would have reached for `DECIMAL` and moved on. The assignment pushed on the `NUMERIC` vs `FLOAT` distinction. `FLOAT` uses binary floating-point, which means $3.50 can end up stored as 3.4999999 internally. Fine for scientific data, wrong for money. `NUMERIC(5,2)` stores exact decimal values. Slower for heavy arithmetic, exact for everything else.

`BOOLEAN` was another one. In MySQL, `TINYINT(1)` is the conventional boolean. Postgres has an actual `BOOLEAN` type. Using `VARCHAR` to store "yes" or "no" is a pattern I have seen in old MySQL codebases and it is always a mess to query against. `WHERE is_edible = TRUE` is just cleaner.

The `metadata` column for external API data went to `JSONB`. MySQL has a `JSON` type now but it does not support the same indexing options. Postgres `JSONB` stores binary, which means you can build a GIN index on the contents of the column.

---

### Week 3: ALTER TABLE and What It Costs

Built the `movies` table for StreamFlix, then changed it. Added `viewer_rating`, renamed `genre` to `category`. In MySQL on a small VPS these operations could be slow depending on the engine and table size. InnoDB in older versions would copy the whole table to apply an `ALTER`. Postgres has similar behavior for certain column changes.

On a dev database with five rows it is instant. On a production table with millions of rows, some `ALTER TABLE` operations cause a full table rewrite and block writes for the duration. Tools like `pg_repack` exist to handle this without locking, but it is something you have to plan for.

The `TEMPORARY TABLE` for session tracking was a concept I had not used much in MySQL. The table exists only for the current session and drops automatically when the connection closes. Useful for intermediate results in a multi-step query, or session-specific state that does not belong in a permanent table.

The Big Data question this week was about when to leave Postgres behind for something like Spark. Postgres scales vertically, meaning you get a bigger server. Spark scales horizontally, meaning you add more machines and distribute the computation. At 500 million events per hour you are not reading individual rows anymore, you are running aggregations across massive volumes. The shift happens when the database starts becoming the bottleneck.

---

### Week 4: Foreign Keys Do the Work Your App Code Shouldn't

MySQL with MyISAM does not enforce foreign keys at all. InnoDB does, but a lot of older MySQL setups I have seen had constraints defined in the schema but not active, or skipped them entirely and relied on the application layer to maintain referential integrity. That works until it doesn't.

This week added a `ratings` table with a foreign key back to `movies` using `ON DELETE RESTRICT`. The constraint means you cannot delete a movie that has ratings. The database stops you at the query level. The alternative is trusting every code path that deletes movies to also clean up ratings first.

`ON DELETE CASCADE` is the other common option, where deleting a movie removes its ratings automatically. For user-generated content that feels wrong. Ratings represent activity that happened. Silently removing them when a movie gets delisted is a different kind of integrity problem.

The Schema-on-Write vs Schema-on-Read concept maps cleanly onto tools I already knew. MySQL as a traditional relational database is Schema-on-Write: data has to conform to the table structure before it gets stored. S3 with raw JSON logs is Schema-on-Read: ingest it now, figure out the structure when you need to query it. For high-velocity unstructured data, requiring a schema upfront creates a bottleneck.

---

### Week 5: EXPLAIN ANALYZE

MySQL has `EXPLAIN`. Postgres has `EXPLAIN ANALYZE`, which actually runs the query and reports real execution times alongside the estimated plan. MySQL's `EXPLAIN` shows what the query planner thinks will happen. Postgres shows what actually happened. That distinction matters when you are trying to debug a slow query.

Seeded one million rows into `ratings` and ran the query unindexed. The plan showed a Sequential Scan: every row read, most of them discarded. Around 900,000 rows removed by filter. Execution time was several hundred milliseconds.

Added a B-Tree index on `score`. Same query, the plan switched to an Index Scan. Execution time dropped around 90%.

MySQL B-Tree indexes work the same way conceptually. The difference is that Postgres gives you more index types. B-Tree for equality and range queries. GIN for JSONB and arrays. BRIN for large sequential data. MySQL's indexing options are narrower. The GIN index in Week 6 was new territory coming from MySQL.

The cost of an index is write overhead and disk space. Every insert or update has to update the index too. For `score`, a column that gets filtered on constantly and changes rarely, that tradeoff is straightforward. For a high-write column that rarely gets queried, you would think harder about it.

---

### Week 6: JSONB as a Pressure Valve

MySQL has a `JSON` type but using it for flexible per-row metadata always felt awkward. Querying it requires `JSON_EXTRACT()` or the `->` shorthand, and you cannot build the same kind of index on it that Postgres supports.

This week added a `details JSONB` column to `movies`. Interstellar got technical specs: resolution, audio format, a cast array. Toy Story got studio, voice cast, an `is_animated` flag. Different keys, different structures, same column.

The rigid alternative is a column for every possible attribute. Most of them NULL for most rows. A table like that is hard to query and painful to extend. Every new attribute type is an `ALTER TABLE`, which on a production database means a migration and coordination overhead.

JSONB lets each row store only what is relevant to it. The cost is that you lose column-level type enforcement. Postgres will not stop you from storing a string in a field you are treating as a number. That is a valid tradeoff for metadata, not for columns that core business logic depends on.

The GIN index indexes the keys and values inside the JSON, not just the column. That is what makes containment queries with `@>` fast. In MySQL you can index a generated column extracted from JSON, but it is more manual setup and less flexible.

---

### Week 7: Filtering and a NULL Quirk

Nothing in this week's queries was surprising coming from MySQL. `BETWEEN`, `AND`, `ILIKE` (the MySQL equivalent is `LIKE` with `LOWER()`, or relying on a case-insensitive collation). The catalog filter and keyword search worked as expected.

The NULL behavior is worth noting. `WHERE rating = NULL` returns zero rows, always. This trips people up in MySQL too, but MySQL's permissiveness sometimes hides the issue. In Postgres it is consistent and strict.

SQL uses three-valued logic: TRUE, FALSE, and UNKNOWN. NULL is unknown. Comparing anything to an unknown value produces UNKNOWN, not FALSE. The WHERE clause only includes rows where the condition is TRUE, so every row gets filtered out, including the ones where `rating` is actually NULL.

`IS NULL` is a predicate, not a comparison. It does not evaluate to UNKNOWN. That is why it works.

`ILIKE` is Postgres-specific. MySQL handles case sensitivity at the collation level. If your MySQL table uses a case-insensitive collation, `LIKE` is already case-insensitive. Postgres `LIKE` is always case-sensitive unless you use `ILIKE` or cast to lowercase first.

---

### Week 8: Joins and What Gets Left Out

MySQL supports all three join types covered this week. The behavior is the same. What changed was thinking about which join to use based on what you want to exclude, not just what you want to include.

The dataset had five movies, five ratings, one orphan (a rating with `movie_id = NULL`), and one unreviewed movie (Gladiator II with no ratings).

`INNER JOIN` returned only the four rows where both sides matched. The orphan disappeared. Gladiator II disappeared. Right for a live feed, wrong for an audit.

`LEFT JOIN` from `movies` kept all five movies and matched ratings where they existed. Filtering on `WHERE user_rating IS NULL` surfaced only Gladiator II. Useful for finding gaps in the catalog.

`FULL OUTER JOIN` kept everything: four valid pairs, Gladiator II with NULLs on the ratings side, and the ghost review with a NULL title. MySQL does not have `FULL OUTER JOIN` natively. You simulate it with a `LEFT JOIN` unioned with a `RIGHT JOIN`. Postgres supports it directly.

The practical difference between INNER and LEFT is what happens to unmatched rows from the left table. INNER drops them. LEFT keeps them with NULLs.

---

### Week 9: Aggregation and Cleaning Up Messy Data

This week moved away from filtering individual rows and into summarizing sets of them. The content strategy report used `GROUP BY genre` with `COUNT()` and `AVG()` to see which genres had the most reviews and the highest average scores. The `HAVING` clause filtered the grouped results down to genres with more than one review and an average above 7.0.

The reason you cannot use `WHERE` for that filter is that `WHERE` runs before grouping happens. At the point `WHERE` executes, the `COUNT()` and `AVG()` values do not exist yet. `HAVING` runs after `GROUP BY`, so the aggregated values are available to filter against. In MySQL this works the same way.

`COALESCE` was new to me in practice, though the concept is straightforward. It takes a list of values and returns the first one that is not NULL. The homepage cleanup query used it to replace NULL `user_email` values with the string `'Anonymous Streamer'`. On the VPS MySQL projects I worked on, this kind of display logic usually ended up in the application layer rather than the query. Putting it in the query keeps the frontend from having to handle the NULL case at all.

The `CASE` expression for sentiment labeling worked like a standard conditional. Ratings 8.5 and above got `'Highly Acclaimed'`, 7.0 to 8.4 got `'Positive'`, anything lower got `'Mixed/Negative'`. MySQL supports `CASE` the same way. The main thing this week reinforced is that a lot of what feels like frontend or application logic can be pushed down into the query itself, which cuts round trips and keeps that transformation close to the data.

---


*Repository: github.com/givecoffee/AD350*
