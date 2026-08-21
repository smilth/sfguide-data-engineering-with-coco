---
name: new-dbt-model
description: Use this skill when the user wants to create a new dbt model, add a transformation, or build a new table from TPC-H source data.
---

# Conventions

1. Always use `dbt build` (not `dbt run`) so tests run together with compilation.
2. Every model's primary key must have `not_null` and `unique` tests in `_schema.yml`.
3. All raw tables must be referenced through `_sources.yml` using `source()` - never reference the source database directly in model SQL.

# Workflow

1. Confirm which source table(s) to model - ask if not specified.
2. Write the model SQL in `dbt/models/<model_name>.sql` using `{{ source(`<source>`,`<table>`) }}` references.
3. Add the model entry to `dbt/models/_schema.yml` with a description and primary key tests.
4. Run `dbt build --select <model_name> --project-dir dbt/` and report the result.
