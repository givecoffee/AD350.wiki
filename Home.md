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

## Week 1 - Supabase provisioning and environment setup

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

## Week 2 - Mapping Real World Data to Postgres Types

**Focus:** Design and implement PostgreSQL schema for plant management, demonstrate proper data type selection, document type justifications, and create comprehensive SQL examples.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/6
- https://github.com/givecoffee/AD350/issues/7
- https://github.com/givecoffee/AD350/issues/8
- https://github.com/givecoffee/AD350/issues/9

**Pull Requests**
- https://github.com/givecoffee/AD350/pull/30
- 

**Branches**
- https://github.com/givecoffee/AD350/tree/schema/week2-type-analysis
- https://github.com/givecoffee/AD350/tree/schema/week2-plants-table
- https://github.com/givecoffee/AD350/tree/test%2Fweek2-sample-data
- https://github.com/givecoffee/AD350/tree/docs%2Fweek2-submission

**Notes**
- Ran into UUID issue, decided to set default if there is none to generate a random UUID
- JSONB Syntax - there was confusion between single quotes and JSON format

---

## Week 3 - Building "StreamFlix" & The Big Data Threshold 

**Focus:** Build a schema that can track movies, handle a sudden rebranding of your data columns, and demonstrate how you would manage a massive influx of temporary "watch-session" data.

**GitHub Issues**
- https://github.com/givecoffee/AD350/issues/10
- https://github.com/givecoffee/AD350/issues/11
- https://github.com/givecoffee/AD350/issues/12
- https://github.com/givecoffee/AD350/issues/13
- https://github.com/givecoffee/AD350/issues/14


**Pull Requests**
- 
- 

**Branches**
- https://github.com/givecoffee/AD350/tree/%60feature%2Fweek3-streamflix-movies-schema%60
- https://github.com/givecoffee/AD350/tree/feature%2Fweek3-alter-rename-columns
- https://github.com/givecoffee/AD350/tree/feature%2Fweek3-temporary-session-table
- https://github.com/givecoffee/AD350/tree/demo%2Fweek3-truncate-drop-comparison
- https://github.com/givecoffee/AD350/tree/docs%2Fweek3-big-data-scaling-strategy

**Notes**
- 

---

## Week 4 - Building the Referential Bridge

**Focus:** 

**GitHub Issues**
- 

**Pull Requests**
- 
- 

**Branches**
- 

**Notes**
- 
--- 

## Week 5 - 

**Focus:** 

**GitHub Issues**
- 

**Pull Requests**
- 
- 

**Branches**
- 

**Notes**
- 

---

## Week 6 — StreamFlix extra features (JSONB movie metadata)

**Focus:** Extend the existing `movies` table with a flexible JSONB `details` column to handle per-movie metadata that varies a lot between titles. Build out the query patterns needed to read it cleanly.

**GitHub Issues**
- _paste JSONB issue URL_

**Pull Requests**
- _paste JSONB PR URL_

**Branches**
- _paste JSONB branch URL — likely_ `https://github.com/givecoffee/AD350/tree/feature/jsonb-movie-details` _or similar_

**Notes**
- Schema change is purely additive: `ALTER TABLE movies ADD COLUMN details JSONB`. Rollback is a single `DROP COLUMN`.
- `->` returns JSON, `->>` returns text. Mixing them up in a `WHERE` clause fails silently because the types don't match.
- Containment operator `@>` is the cleanest way to query JSONB arrays: `details->'cast' @> '["Brad Pitt"]'` reads almost like English.
- GIN indexes are the right index type for JSONB containment queries. B-tree won't help.
- Image links in the README needed to use full `raw.githubusercontent.com` URLs to render reliably from a subdirectory.

---

## Conventions

**Issue titles** follow the format used in Week 1: a verb-led description that maps cleanly onto a branch name. Example: _Provision Supabase PostgreSQL instance_ → branch `1-provision-supabase-postgresql-instance`.

**Branch naming** uses one of two patterns depending on the work:
- `<issue-number>-<short-description>` for issue-driven work (e.g., `1-provision-supabase-postgresql-instance`)
- `<type>/<week>-<short-description>` for setup or recurring work (e.g., `setup/week1-version-check`, `feature/jsonb-movie-details`)

**Pull requests** reference the issue they close with `Closes #N` in the description so the issue auto-closes on merge.

**Wiki updates** happen at the end of each week as part of the dev update. If a week's section is still showing placeholder text, that week hasn't been wrapped up yet.