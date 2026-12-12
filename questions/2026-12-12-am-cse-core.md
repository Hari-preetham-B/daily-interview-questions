# 2026-12-12 AM — CSE Core (Medium)

## Question
Explain the concept of multilevel queue scheduling and how it differs from multilevel feedback queue scheduling in operating systems.

## Hint
Consider whether processes can change queues during execution and how priorities are assigned.

## Answer
Multilevel queue scheduling partitions processes into several separate queues based on fixed criteria (e.g., foreground vs. background) and assigns each queue its own scheduling algorithm; processes stay in their initial queue for their lifetime. In contrast, multilevel feedback queue scheduling allows a process to move between queues dynamically, typically promoting I/O‑bound or interactive jobs to higher‑priority queues and demoting CPU‑bound jobs to lower‑priority ones, providing a form of feedback based on observed behavior. This feedback mechanism helps improve overall responsiveness and CPU utilization, whereas the static multilevel queue can lead to starvation if lower‑priority queues receive insufficient CPU time.
