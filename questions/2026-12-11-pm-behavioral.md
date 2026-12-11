# 2026-12-11 PM — Behavioral (Medium)

## Question
Describe a situation where you had to transition a project from a monolithic codebase to a microservices architecture while under a tight deadline, and how you managed the risks and communicated with the team.

## Hint
Consider how you prioritized components, communicated changes, and mitigated potential disruptions.

## Answer
In my internship, I was tasked with refactoring a legacy e‑commerce application into microservices before a major product launch. I first identified the most decoupled modules (payment, inventory) and built small, unit‑tested services for them, using a feature‑flag approach to keep the monolith running. I established a shared contract (OpenAPI spec) and a CI/CD pipeline so each team could deploy independently. I held daily stand‑ups to surface integration issues and documented rollback procedures in case of failures. By splitting the migration into two sprints and keeping the monolith functional, we avoided any downtime and met the launch deadline.
