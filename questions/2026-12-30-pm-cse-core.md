# 2026-12-30 PM — CSE Core (Medium)

## Question
In database systems, Bloom filters are often used to accelerate query processing. Explain how a Bloom filter works, how it is constructed, and how it is employed during query execution. What are the trade‑offs in terms of false positives and storage overhead?

## Hint
Think about using multiple hash functions to set bits in a fixed‑size array, and how this structure can quickly indicate non‑membership.

## Answer
A Bloom filter consists of a bit array of length m and k independent hash functions. To add an element, each hash function maps the element to a bit position and sets that bit to 1. To test membership, the k hash functions are applied; if all corresponding bits are 1, the element is *probably* in the set, otherwise it is definitely not. Bloom filters are used in query execution to pre‑filter tuples or blocks before expensive disk I/O; for example, a Bloom filter on a column can eliminate blocks that cannot contain a desired value. The main trade‑off is that Bloom filters can return false positives—reporting an element as present when it is not—which leads to unnecessary work, but they never produce false negatives. The storage cost is small (m bits per filter) compared to the data size, and the probability of false positives can be tuned by choosing m and k relative to the expected number of elements.
