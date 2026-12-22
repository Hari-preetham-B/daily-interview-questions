# 2026-12-22 PM — CSE Core (Medium)

## Question
What is the difference between logical and physical replication in relational databases, and in which scenarios would each be preferred?

## Hint
Consider how data changes are propagated and whether the replication can be schema‑agnostic or requires the same physical storage layout.

## Answer
Logical replication copies data at the level of rows or tables, transmitting changes as SQL statements or logical logs. It allows replication between heterogeneous database versions and enables selective table or row replication. Physical replication, on the other hand, copies the entire database file system or data files, requiring identical storage engines and configurations. It is faster for large volumes of data and provides point‑in‑time consistency, but is less flexible. Logical replication is preferred for cross‑platform or version upgrades, or when only a subset of tables needs to be replicated, while physical replication is used for disaster recovery, load balancing, or when identical replicas are required.
