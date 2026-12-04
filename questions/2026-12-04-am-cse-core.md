# 2026-12-04 AM — CSE Core (Medium)

## Question
Describe the two‑phase commit (2PC) protocol used in distributed transaction processing. What are its main steps, and what are the key drawbacks that can affect system availability?

## Hint
Think about how a coordinator communicates with participants and the commit/abort decisions.

## Answer
In 2PC a coordinator first sends a PREPARE message to all participating nodes, asking them to lock resources and vote to commit or abort. Each participant replies with a VOTE_COMMIT or VOTE_ABORT. If all vote to commit, the coordinator sends a COMMIT command; otherwise it sends ABORT. The main drawbacks are that a single coordinator failure or a network partition can leave participants in a locked state, blocking progress and reducing availability. Additionally, the protocol is blocking: if the coordinator crashes after voting, participants cannot proceed until recovery.
