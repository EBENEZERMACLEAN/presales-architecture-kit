# ADR-001 — Transformation engine for the silver and gold layers

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 2026-11-29 |
| Decision makers | CIO, Head of Analytics (fictitious roles) |
| Related | P1, P2, P3, Section 2 (C3, C5), Section 8.2, QR3 |
| Supersedes / Superseded by | — |

## Context and problem

The client is implementing a unified analytics platform in Microsoft Fabric (constraint C3) to give store managers, directors, the supply team and analysts previous-day reports on sales and stock. Data must be ingested from the sources, transformed and stored following a medallion architecture (bronze, silver, gold). The data team is proficient in SQL but has no Spark experience. The transformation engine and the data store types must be chosen.

**Decision drivers:** team skills (SQL, no Spark), data loaded and checked on time (QR3, P3), governed access to personal data (P2), maintainability and code review in Git, capacity cost on an F8 (Section 13).

## Options considered

### Option 1 — Stored procedures, Lakehouse (bronze) and Warehouse (silver, gold)

Source data lands as Delta tables in a lakehouse (bronze). T-SQL stored procedures in a Fabric warehouse build silver and gold, triggered by a pipeline stored procedure activity.

- **Pros:** matches the team's SQL skills, productive from day 1. Full T-SQL with multi-table transactions, which suits controlled loads (QR3). Granular SQL security (schema, object and column level) controls direct SQL access inside a single workspace, for example analysts reading the gold schema only, never silver, which holds direct identifiers (P2). Tables stored in Delta format in OneLake, readable by Power BI in Direct Lake and by other engines. SQL scripts easy to version and review in Git.
- **Cons:** two item types to manage (lakehouse and warehouse). Some T-SQL features are not supported in the Fabric warehouse (to check during build). Less suited to semi-structured data or machine learning. T-SQL code is less portable than Spark to another platform.

### Option 2 — Notebooks and Lakehouse (bronze, silver, gold)

Spark notebooks (PySpark or Spark SQL) transform data in a single lakehouse.

- **Pros:** most flexible option, handles semi-structured data and large volumes. Python ecosystem available for data quality and machine learning. One item type. Spark code portable to other platforms (for example Databricks).
- **Cons:** the team has no Spark experience, which means training, a longer delivery and a maintenance risk if the trained person leaves. Spark session start-up adds latency to short nightly jobs. Code reviews are harder for a SQL team.

### Option 3 — Dataflow Gen2 and Lakehouse

Low-code Power Query transformations writing to a lakehouse.

- **Pros:** closest to Power Query, which the team already uses in Power BI. Low-code, many connectors, fast to start.
- **Cons:** complex transformations become hard to read, test and maintain. Changes are harder to review line by line than SQL scripts. Can consume more capacity than SQL for heavy transformations, which matters on an F8 (to be measured). Less control over error handling and reruns.

## Decision

**Option 1.** Stored procedures in a Fabric warehouse for silver and gold, bronze in a lakehouse. It is the only option that uses the team's existing skills (no Spark) while giving transactional, checkable loads (QR3, P3) and the granular security needed for the identifier rule (P2).

## Consequences and trade-offs

- **Easier:** the team delivers and maintains the transformations without training, and every change is a reviewable SQL script in Git.
- **Harder:** bronze and silver/gold live in two different item types, so the pipeline must chain lakehouse and warehouse steps.
- **Accepted:** report-level row security is defined in the Power BI semantic model (fixed identity connection), not in the warehouse. SQL row-level security on tables used by reports would make Direct Lake on SQL fall back to DirectQuery, and is not applied at all by Direct Lake on OneLake. Warehouse security only controls which schemas analysts can query in SQL (gold only), with no row filter since analysts see all stores (Section 8.2).
- **Accepted:** T-SQL is tied to the Fabric warehouse. Moving to another platform would mean rewriting the transformations.
- **Future extension:** if semi-structured sources or machine learning arrive later, notebooks will be added for those cases only, without changing silver and gold.

## Confidence level

**High** — Revisit this decision if semi-structured or very large sources become a significant part of the scope, if the team gains Spark skills, or if a required T-SQL feature turns out to be unsupported in the Fabric warehouse.
