# Assignment 2: PostgreSQL JSONB

This assignment includes a written overview and a runnable SQL practical that demonstrates PostgreSQL JSONB storage and queries.

## Files

- [Assignment2.md](./Assignment2.md) — Research and comparison of PostgreSQL JSONB and document databases.
- [Assignment2.sql](./Assignment2.sql) — Executable examples for JSONB inserts, queries, updates, hybrid relational/document data, and GIN indexes.

## Requirements

- PostgreSQL 12 or later
- `psql` command-line client or pgAdmin
- A PostgreSQL database where you can create tables and indexes

## Run with psql

From this directory, run the script against a database you can use for coursework:

```bash
psql -U postgres -d postgres -f Assignment2.sql
```

Replace `postgres` after `-U` with your PostgreSQL username and the value after `-d` with your database name. `psql` may prompt for your password.

The script creates `public.assignment2_users` and `public.assignment2_products`. It does not drop or truncate existing tables, and its sample inserts can be run more than once.

## Run with pgAdmin

1. Connect to your PostgreSQL server and select the database for the assignment.
2. Open the Query Tool.
3. Open `Assignment2.sql` in the Query Tool and execute it.
4. Review the result grids for each `SELECT` and the query plan returned by `EXPLAIN`.

## Practical steps

1. Run the inserts and compare the two different user document shapes stored in the same `profile` column.
2. Observe the difference between `->` (JSON result) and `->>` (text result).
3. Run the nested city, containment (`@>`), and array existence (`?`) queries.
4. Run the updates and inspect the changed profile document.
5. Compare the product query: `name` and `price` use regular SQL columns while product-specific values come from JSONB.
6. Create the GIN indexes and inspect the `EXPLAIN` output for a containment query.

