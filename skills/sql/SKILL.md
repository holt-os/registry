---
name: sql
description: Write or explain a SQL query from a plain-language request, with assumptions and performance notes.
---

## When to use

Use this when someone describes what they want from a database in plain English
and needs a working SQL query, or when they paste a query and want it
explained. Good for analytics questions, reporting, and debugging queries.

## Instructions

For a request to write a query:

1. Restate the ask in one line so the intent is confirmed before you write SQL.
2. State assumptions about the schema: which tables, which columns, key
   relationships, and grain. If the request names no schema, propose a
   reasonable one and label it as assumed.
3. Write standard SQL. Prefer ANSI-standard syntax. If the answer depends on a
   specific dialect (Postgres, MySQL, BigQuery, SQLite), note which one you are
   targeting and why.
4. Explain the query briefly: what each main clause does and how it produces
   the result. Keep it to a few lines.
5. Flag performance notes when relevant: missing indexes, full-table scans,
   large joins, unbounded date ranges, or functions on indexed columns that
   block index use.

For a request to explain a query: walk through it clause by clause in plain
language, state what it returns and at what grain, and flag any correctness or
performance risks you notice.

## Example

Ask: total revenue per customer last month.

Assumes an orders table (customer_id, amount, created_at). Postgres.

  SELECT customer_id, SUM(amount) AS revenue
  FROM orders
  WHERE created_at >= date_trunc('month', current_date) - interval '1 month'
    AND created_at <  date_trunc('month', current_date)
  GROUP BY customer_id
  ORDER BY revenue DESC;

Note: an index on created_at keeps the date filter fast as the table grows.
