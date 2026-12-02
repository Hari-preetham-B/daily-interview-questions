# 2026-12-02 PM — CSE Core (Medium)

## Question
Explain the difference between preemptive and cooperative multitasking in an operating system, and give an example of a modern OS that uses each.

## Hint
Consider whether the kernel can interrupt a running process or if it relies on the process to yield control.

## Answer
In preemptive multitasking the kernel can forcibly interrupt a running process at any time (usually on a timer interrupt) to give CPU time to another task, ensuring responsive scheduling even if a task misbehaves. In cooperative multitasking a process must voluntarily yield control (e.g., via a system call or blocking operation); if it never yields the whole system can hang. Modern operating systems like Linux, Windows, and macOS use preemptive multitasking, while classic Mac OS 9 and early versions of Windows (pre‑Windows 95) employed cooperative multitasking.
