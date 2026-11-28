# 2026-11-28 PM — CSE Core (Medium)

## Question
Explain the difference between a soft page fault and a hard page fault in Linux. Under what circumstances does each occur, and how does the kernel handle them differently?

## Hint
Consider whether the missing page is already in memory but not mapped, versus not present on disk at all.

## Answer
In Linux a soft page fault happens when the page is in RAM but not yet mapped into the process's address space (e.g., the page is present in a shared memory region or a copy-on-write page that hasn’t been allocated to the process yet). The kernel simply updates the process’s page table and continues execution, incurring little overhead. A hard page fault occurs when the page is not in RAM; the kernel must fetch it from disk (or another backing store), possibly allocating physical memory, and then update the page tables before resuming the process. Hard faults involve I/O and may block the process until the page is loaded, whereas soft faults are instantaneous and non-blocking. The kernel tracks and reports these separately in /proc/stat and vmstat to help diagnose performance issues.
