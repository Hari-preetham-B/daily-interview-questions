# 2026-12-13 AM — Behavioral (Medium)

## Question
Tell me about a situation where you and another teammate disagreed on the best testing strategy for a feature you were working on. How did you resolve the conflict and ensure the final approach met project requirements?

## Hint
Think about how you listened, gathered data, and negotiated a compromise.

## Answer
In a recent project I was developing a user‑registration flow, my teammate preferred unit tests only while I argued for end‑to‑end tests to catch integration issues. I first listened to their concerns about test speed, then shared data from our sprint retrospectives showing that a few integration failures cost us days to fix. I suggested a hybrid approach: keep most logic in unit tests but add a small suite of end‑to‑end tests for critical paths. We agreed on a test budget, documented the plan, and after release the new tests caught a session‑token bug early, preventing a production outage.
