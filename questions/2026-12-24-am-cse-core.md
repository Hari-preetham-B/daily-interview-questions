# 2026-12-24 AM — CSE Core (Medium)

## Question
Explain the CAP theorem in the context of distributed databases. Identify one real-world database system that prioritizes Consistency over Availability and another that prioritizes Availability over Consistency. Briefly discuss the trade-offs each design makes.

## Hint
Consider how each system handles network partitions and the impact on user experience.

## Answer
The CAP theorem states that a distributed system can satisfy at most two of the following three guarantees: Consistency (all nodes see the same data at the same time), Availability (every request receives a response), and Partition tolerance (the system continues to operate despite network partitions). Spanner (Google’s globally distributed database) prioritizes Consistency and Partition tolerance; it sacrifices Availability during partitions by blocking writes or reads to maintain a single source of truth. In contrast, Cassandra and Dynamo prioritize Availability and Partition tolerance; they allow writes to proceed during partitions, accepting eventual consistency where replicas converge over time. The trade‑off for consistency‑first systems is higher latency or downtime during failures, whereas availability‑first systems may deliver stale data but remain responsive.

