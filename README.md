# Doris adapter validation evidence

Screenshots captured from a local Superset instance using synthetic test data, on 2026-12-03 and 2026-12-07. This branch stores review evidence only and is not intended to be merged into Superset.

The demo includes both minute grains and sample aggregates. Each feature PR contains only its own implementation and tests.

- Superset source baseline for the original validation: `8c454ae50c58e2ad726383757d9f10d04c42b8cf`.
- Runtime: official master-dev image built at `4db989bac5febaf1c4b9ee7c89164eded5196b15`, with the modified adapter/formatter overlaid; not a released Superset version.
- Doris: 4.1.3-rc02; pydoris: 1.2.0; mysqlclient: 2.3.2; SQLGlot: 30.31.0; SQLAlchemy: 2.0.58; Python: 3.11.18.
- Time buckets were checked with DATETIME(0)/DATETIME(6) and session time zones +00:00/+08:00. The chart connection used UTC.
- 11-statistics-query.png is BEFORE the formatter fix (the aggregate opt-in was already applied): VAR_SAMP is incorrectly displayed as VARIANCE. 19-formatting-fixed.jpg is AFTER.
- The two metric-editor screenshots show Simple metric selections separately. 15-statistics-final.png shows the executed chart results; N/A represents NULL.

See each fork PR for exact branch test results, reproduction SQL, expected outputs and outstanding checks. Screenshots alone do not establish compatibility with other versions.
