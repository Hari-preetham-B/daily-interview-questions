# 2026-12-28 AM — CSE Core (Medium)

## Question
What is copy‑on‑write (COW) in virtual memory, how does the kernel implement it during fork(), and what are its performance benefits and potential pitfalls?

## Hint
Consider how the kernel can delay copying pages until a write occurs.

## Answer
During fork(), the kernel creates a new process with a copy of the parent’s page tables but marks all shared pages as read‑only. Both the parent and child therefore share the same physical pages. When either process attempts to write to a shared page, a page‑fault occurs; the kernel then allocates a private copy of that page, updates the faulting process’s page table to point to the new page, and restores write permission. This lazy copying avoids duplicating the entire address space, saving memory and reducing fork time. However, if many pages are modified, the copy‑on‑write overhead can approach that of a full copy, and the read‑only marking can trigger costly page faults.
