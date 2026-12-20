# 2026-12-20 AM — CSE Core (Hard)

## Question
Describe the Write‑Ahead Logging (WAL) protocol used in relational database systems to ensure durability and atomicity. How does the log differ from the database, and what steps are involved during a transaction commit and recovery?

## Hint
Think about the order in which changes are recorded and applied to disk, and how the log can be used to replay or roll back changes.

## Answer
Write‑Ahead Logging requires that every change made by a transaction is first written to a log file before the database pages are updated on disk. The log is a sequential, append‑only file that records the transaction ID, operation type, affected page identifiers, and the new data. During a commit, the transaction’s log record is flushed to stable storage and a commit marker is written; only then is the transaction considered durable. If the system crashes, the recovery process scans the log, replays all committed but unapplied changes (forward recovery), and undoes any incomplete transactions by applying compensating records (reverse recovery). This guarantees atomicity (all or nothing) and durability (committed changes survive crashes) without needing to lock pages until the very end of the transaction. The log is separate from the database because it is optimized for sequential writes and can be flushed independently of the potentially random‑access database pages, reducing I/O overhead during normal operation.
