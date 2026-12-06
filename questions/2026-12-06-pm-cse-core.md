# 2026-12-06 PM — CSE Core (Medium)

## Question
Explain how the Linux kernel’s Completely Fair Scheduler (CFS) determines the scheduling priority of a task, and how it uses the notion of virtual runtime to achieve fairness?

## Hint
Think about how CFS maintains a virtual run time counter for each task and what happens when tasks share CPU time.

## Answer
CFS assigns each task a weight based on its nice value. Every time a task runs, the kernel increases its virtual runtime (vruntime) by the actual elapsed time multiplied by the inverse of its weight. The scheduler keeps a red‑black tree of tasks ordered by vruntime, always picking the task with the smallest vruntime to run next. This ensures that lighter‑weight (higher‑priority) tasks are scheduled more often, while heavier tasks only get CPU time proportional to their weight. When a task finishes, its vruntime remains, so future scheduling continues to respect accumulated run time, maintaining long‑term fairness across all tasks.

