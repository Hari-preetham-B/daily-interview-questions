# 2026-12-08 AM — CSE Core (Medium)

## Question
In a database system, how do optimistic locking and pessimistic locking differ in managing concurrent transactions? Discuss scenarios where each would be preferable and the trade‑offs involved.

## Hint
Think about when you detect conflicts versus when you prevent them, and how that affects transaction throughput and resource usage.

## Answer
Optimistic locking assumes that conflicts are rare and lets transactions proceed without acquiring locks; it records the original values read and, on commit, checks whether those values have changed. If a conflict is detected, the transaction rolls back and may retry. This reduces lock contention and is efficient for read‑heavy workloads with infrequent updates. Pessimistic locking, by contrast, acquires locks (shared or exclusive) on data items as they are accessed, preventing other transactions from modifying them until the lock is released. This guarantees isolation but can lead to higher contention, deadlocks, and reduced concurrency, making it suitable for write‑intensive workloads where conflicts are common. The trade‑off is between higher concurrency and lower overhead (optimistic) versus stronger isolation and simpler rollback logic (pessimistic).
