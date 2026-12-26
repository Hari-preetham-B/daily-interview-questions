# 2026-12-26 PM — CSE Core (Medium)

## Question
What is two-phase locking (2PL) in database transaction management, and how does it guarantee serializability? Explain the difference between strict 2PL and regular 2PL, and a scenario where strict 2PL prevents cascading aborts.

## Hint
Consider the phases a transaction goes through when acquiring and releasing locks, and how holding locks until commit affects other transactions.

## Answer
Two‑phase locking (2PL) requires a transaction to acquire all locks it needs during a growing phase, and it may not acquire any new locks after it starts releasing locks in a shrinking phase. By ensuring that all locks are held until the transaction commits or aborts, 2PL guarantees that the resulting schedule is conflict‑serializable. Strict 2PL is a stricter variant where all locks (both read and write) are held until the transaction commits, which eliminates cascading aborts because no transaction can read a value that was written by an uncommitted transaction. In contrast, regular 2PL may release read locks early, allowing other transactions to see intermediate values and potentially abort later if a conflict occurs. A classic example is two transactions T1 and T2 where T1 writes x and then commits; if T2 reads x before T1 commits under strict 2PL, T2 will be forced to wait, preventing a cascading abort if T1 later aborts.
