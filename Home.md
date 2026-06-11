# AD350 Practicum Wiki

GitHub Pages website: https://givecoffee.github.io/AD350/index.html 

Week-by-week tracking of issues, pull requests, branches, and notes for the AD350 coursework hosted at [givecoffee/AD350](https://github.com/givecoffee/AD350). 
## Topics

- **Focus** - the main thing the week was about, in one line
- **GitHub Issues** - every issue opened or worked on that week
- **Pull Requests** - every PR opened, merged, or reviewed
- **Branches** - branches created for the week's work
- **Notes** - anything worth remembering (decisions made, things that broke, what carried over to the next week)
- **Demos** - Walkthroughs of the assignments and any visual information

Links go to GitHub directly. If a link 404s, the branch was probably deleted after merge.

---

## Week 1 - Supabase provisioning and environment setup
Repo: https://github.com/givecoffee/AD350/tree/main/assignments/setting-up-supabase 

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

**Time Spent** 
1 Hour

---

## Week 2 - Mapping Real World Data to Postgres Types
Repo: https://github.com/givecoffee/AD350/tree/main/assignments/mapping-real-data 

**Focus:** Design and implement PostgreSQL schema for plant management, demonstrate proper data type selection, document type justifications, and create comprehensive SQL examples.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/6
- https://github.com/givecoffee/AD350/issues/7
- https://github.com/givecoffee/AD350/issues/8
- https://github.com/givecoffee/AD350/issues/9

**Pull Requests**
- https://github.com/givecoffee/AD350/pull/30
- https://github.com/givecoffee/AD350/pull/31
- https://github.com/givecoffee/AD350/pull/32
- https://github.com/givecoffee/AD350/pull/33

**Branches**
- https://github.com/givecoffee/AD350/tree/schema/week2-type-analysis
- https://github.com/givecoffee/AD350/tree/schema/week2-plants-table
- https://github.com/givecoffee/AD350/tree/test/week2-sample-data
- https://github.com/givecoffee/AD350/tree/docs/week2-submission

**Notes**
- Ran into UUID issue, decided to set default if there is none to generate a random UUID.
- JSONB Syntax - there was confusion between single quotes and JSON format.

Demo: https://youtu.be/4uc9YTbF57Y

**Time Spent** 
2 Hours

---

## Week 3 - Building "StreamFlix" & The Big Data Threshold
Repo: https://github.com/givecoffee/AD350/tree/main/assignments/building-streamflix-bigdata 

**Focus:** Build StreamFlix schema with movies table, handle schema evolution through ALTER/RENAME operations, and explain vertical vs horizontal scaling for high-velocity data.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/10
- https://github.com/givecoffee/AD350/issues/11
- https://github.com/givecoffee/AD350/issues/12
- https://github.com/givecoffee/AD350/issues/13
- https://github.com/givecoffee/AD350/issues/14

**Pull Requests**
- https://github.com/givecoffee/AD350/pull/34
- https://github.com/givecoffee/AD350/pull/35
- https://github.com/givecoffee/AD350/pull/36

**Branches**
- https://github.com/givecoffee/AD350/tree/feature/week3-streamflix-movies-schema
- https://github.com/givecoffee/AD350/tree/feature/week3-alter-rename-columns
- https://github.com/givecoffee/AD350/tree/feature/week3-temporary-session-table
- https://github.com/givecoffee/AD350/tree/demo/week3-truncate-drop-comparison
- https://github.com/givecoffee/AD350/tree/docs/week3-big-data-scaling-strategy

**Notes**
- TRUNCATE clears the table but keeps the structure. DROP deletes the whole thing. Took way too long to understand this.
- Temporary tables vanish when you close the session. Great for tracking who's online without cluttering up the real database.
- Hit 500M events per hour and Postgres can't keep up anymore. That's when you stop adding more RAM and switch to Spark.

Demo: https://youtu.be/NRHhZ1cdLwY

**Time Spent** 
2 Hours

---

## Week 4 - Building the Referential Bridge
Repo: https://github.com/givecoffee/AD350/tree/main/assignments/building-referential-bridge

**Focus:** Implement foreign key constraints between movies and ratings tables to prevent orphaned records and demonstrate referential integrity protection.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/15
- https://github.com/givecoffee/AD350/issues/16
- https://github.com/givecoffee/AD350/issues/17
- https://github.com/givecoffee/AD350/issues/18

**Pull Requests**
- https://github.com/givecoffee/AD350/pull/38
- https://github.com/givecoffee/AD350/pull/39
- https://github.com/givecoffee/AD350/pull/40
- https://github.com/givecoffee/AD350/pull/41

**Branches**
- https://github.com/givecoffee/AD350/tree/feature/week4-ratings-foreign-key
- https://github.com/givecoffee/AD350/tree/data/week4-seed-movies-ratings
- https://github.com/givecoffee/AD350/tree/test/week4-foreign-key-validation
- https://github.com/givecoffee/AD350/tree/test/week4-protected-delete
- https://github.com/givecoffee/AD350/tree/docs/week4-wearehouse-lake-comparison

**Notes**
- ON DELETE RESTRICT stops you from deleting a movie that still has ratings. The error message looks scary but it's actually saving your data.
- Tried adding a rating for movie_id 9999 (doesn't exist) and got rejected. Foreign key doing its job.
- Postgres makes you format data before saving it (Schema-on-Write). Data Lakes let you dump raw logs and sort them out later (Schema-on-Read). Pick based on how fast data's coming in.

Demo: https://youtu.be/kgHVkP4GGSc

**Time Spent** 
2 Hours

--- 

## Week 5 - Supabase Performance Tuning
Repo: https://github.com/givecoffee/AD350/tree/main/assignments/performance-tuning

**Focus:** Generate 1 million test ratings, establish baseline query performance with EXPLAIN ANALYZE, create B-Tree index, and measure massive speedup.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/19
- https://github.com/givecoffee/AD350/issues/20
- https://github.com/givecoffee/AD350/issues/21

**Pull Requests**
- https://github.com/givecoffee/AD350/pull/49
- https://github.com/givecoffee/AD350/pull/50
- https://github.com/givecoffee/AD350/pull/51
- https://github.com/givecoffee/AD350/pull/52

**Branches**
- https://github.com/givecoffee/AD350/tree/perf%2Fweek5-baseline-millions-rows
- https://github.com/givecoffee/AD350/tree/perf%2Fweek5-btree-index-optimization
- https://github.com/givecoffee/AD350/tree/docs%2Fweek5-performance-report

**Notes**
- Sequential Scan checked all 1 million rows one by one. Took forever. Like searching for a book by reading every page in the library.
- Added a B-Tree index and query time dropped by 88%. Binary search is faster than checking everything. Obvious in hindsight.
- Indexes make reads faster but writes slower. Also take up disk space. Worth it if you're querying more than inserting.

**Time Spent** 
2 Hours

---

## Week 6 - StreamFlix extra features (JSONB movie metadata)
Repo: https://github.com/givecoffee/AD350/tree/main/assignments/streamflix-extra-features

**Focus:** Extend the existing movies table with a flexible JSONB details column to handle varying metadata without rigid schema changes.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/22
- https://github.com/givecoffee/AD350/issues/23
- https://github.com/givecoffee/AD350/issues/24
- https://github.com/givecoffee/AD350/issues/25

**Pull Requests**
- https://github.com/givecoffee/AD350/pull/53
- https://github.com/givecoffee/AD350/pull/54
- https://github.com/givecoffee/AD350/pull/55
- https://github.com/givecoffee/AD350/pull/56

**Branches**
- https://github.com/givecoffee/AD350/tree/feature/week6-jsonb-details-column
- https://github.com/givecoffee/AD350/tree/feature/week6-json-queries
- https://github.com/givecoffee/AD350/tree/perf/week6-gin-index
- https://github.com/givecoffee/AD350/tree/docs%2Fweek6-jsonb-vs-rigid-schema


**Notes**
- Adding the JSONB column is just ALTER TABLE. Rolling back is DROP COLUMN. Simple.
- Arrow operator `->` gives you JSON. Double arrow `->>` gives you text. Used the wrong one in a WHERE clause and nothing worked. Silent failure is the worst.
- The `@>` operator checks if JSON contains something. `details->'cast' @> '["Brad Pitt"]'` actually makes sense when you read it.
- Need a GIN index for JSONB queries. B-Tree doesn't work here.
- JSONB stops you from making tables full of empty NULL columns. Each movie only stores what it needs.


**Time Spent** 
2 Hours

---

## Week 7 - The StreamFlix "Curation & Clean-up" Challenge
Repo: https://github.com/givecoffee/AD350/tree/main/assignments/streamflix-curation 

**Focus:** Write precise PostgreSQL filtering queries using BETWEEN for date ranges, ILIKE for case-insensitive pattern matching, and IS NULL for data quality audits.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/26


**Pull Requests**
- https://github.com/givecoffee/AD350/pull/58 

**Branches**
- https://github.com/givecoffee/AD350/tree/docs%2Fweek7-null-handling-explained 

**Notes**
- BETWEEN includes both ends. So 1990 AND 1999 gets you both 1990 and 1999, not just everything in between.
- ILIKE does case-insensitive matching in Postgres. No more wrapping everything in LOWER() just to search.
- `WHERE rating = NULL` never works. NULL equals NULL is UNKNOWN, not TRUE. SQL has three-valued logic and it's weird. Use `IS NULL` instead.


**Time Spent** 
1 Hour

---

## Week 8 - The StreamFlix "User Engagement" Analytics Challenge
Repo: https://github.com/givecoffee/AD350/tree/main/assignments/user-engagement 

**Focus:** Write INNER JOIN, LEFT JOIN, and FULL OUTER JOIN queries to connect movies and ratings tables, revealing active reviews, unreviewed movies, and orphaned data.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/27
- https://github.com/givecoffee/AD350/issues/28 
- https://github.com/givecoffee/AD350/issues/43 

**Pull Requests**
- https://github.com/givecoffee/AD350/pull/59
- https://github.com/givecoffee/AD350/pull/60
- https://github.com/givecoffee/AD350/pull/61

**Branches**
- https://github.com/givecoffee/AD350/tree/feature/week8-joins-implementation
- https://github.com/givecoffee/AD350/tree/docs/week8-joins-comparison  

**Notes**
- INNER JOIN only shows rows that match in both tables. Everything else gets left out.
- LEFT JOIN keeps everything from the left table. If the right table has nothing, you get NULLs. Good for finding what's missing.
- FULL OUTER JOIN shows everything from both tables. All the matches, all the orphans, all the gaps. Use it when you need to see the whole mess.

**Time Spent** 
1 Hour

---

## Week 9 - The StreamFlix "Executive Insights & Catalog Cleanup" 
Repo: https://github.com/givecoffee/AD350/tree/main/assignments/executive-insights

**Focus:** Students will write precise PostgreSQL queries using aggregation (GROUP BY, HAVING) and conditional logic (CASE, COALESCE) to build clean business intelligence reports in Supabase.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/44
- https://github.com/givecoffee/AD350/issues/45
- https://github.com/givecoffee/AD350/issues/46
- https://github.com/givecoffee/AD350/issues/47 

**Pull Requests**
- https://github.com/givecoffee/AD350/pull/62
- https://github.com/givecoffee/AD350/pull/63
- https://github.com/givecoffee/AD350/pull/64
- https://github.com/givecoffee/AD350/pull/65

**Branches**
- https://github.com/givecoffee/AD350/tree/44-analytics%2Fweek9-group-by-having
- https://github.com/givecoffee/AD350/tree/analytics%2Fweek9-coalesce-null-cleanup
- https://github.com/givecoffee/AD350/tree/analytics%2Fweek9-case-sentiment-labels
- https://github.com/givecoffee/AD350/tree/docs%2Fweek9-aggregation-reflection

**Notes**
- Comedy fell below the 7.0 threshold because of a mismatch in IDs so had to RESTART IDENTITY
- Truncating was successful after resetting IDs to their correct sequence, having to clear the previous rows

**Time Spent** 
2 Hours

---
## Conventions

**Issue titles** follow the format used in Week 1: a verb-led description that maps cleanly onto a branch name. Example: _Provision Supabase PostgreSQL instance_ → branch `1-provision-supabase-postgresql-instance`.

**Branch naming** uses one of two patterns depending on the work:
- `<issue-number>-<short-description>` for issue-driven work (e.g., `1-provision-supabase-postgresql-instance`)
- `<type>/<week>-<short-description>` for setup or recurring work (e.g., `setup/week1-version-check`, `feature/jsonb-movie-details`)

**Pull requests** reference the issue they close with `Closes #N` in the description so the issue auto-closes on merge.

**Wiki updates** happen at the end of each week as part of the dev update. If a week's section is still showing placeholder text, that week hasn't been wrapped up yet.