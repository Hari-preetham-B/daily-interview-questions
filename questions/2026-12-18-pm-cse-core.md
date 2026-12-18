# 2026-12-18 PM — CSE Core (Medium)

## Question
Explain how the Clock (Second‑Chance) page replacement algorithm works and why it generally performs better than a pure FIFO approach.

## Hint
Consider a circular buffer of frames with a reference bit that can give a page a 'second chance' before eviction.

## Answer
The Clock algorithm arranges physical frames in a circular list, maintaining a pointer (the clock hand) and a reference bit for each frame. When a page fault occurs, the algorithm checks the frame pointed to: if its reference bit is 0, that page is evicted; if the bit is 1, the algorithm clears the bit and advances the pointer, giving the page a second chance. This process repeats until a frame with a cleared reference bit is found. By considering recent usage via the reference bit, Clock approximates LRU behavior while using only a single bit per frame, leading to fewer unnecessary evictions than FIFO, which discards pages solely based on arrival order regardless of recent accesses.
