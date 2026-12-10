# 2026-12-10 PM — CSE Core (Medium)

## Question
Explain the concept of the 'write-back' and 'write-through' cache policies in the context of a two-level cache hierarchy. Discuss the trade‑offs in terms of consistency, performance, and complexity.

## Hint
Consider how a write operation is handled with respect to the next cache level or main memory and the effect on hit latency.

## Answer
In a write‑through cache, every write to the cache is immediately forwarded to the next level (or main memory). This guarantees that the data in all levels is always coherent, but it increases write latency and traffic, which can hurt performance, especially under heavy write workloads. In a write‑back cache, writes are only updated in the cache and marked dirty; the data is written to the next level only when the block is evicted. This reduces write traffic and improves performance, but it introduces a consistency problem—other processors or devices might see stale data until the dirty block is flushed, so additional coherence protocols or explicit flushes are needed. Thus write‑through prioritizes consistency and simplicity, while write‑back prioritizes performance at the cost of added complexity in maintaining coherence.
