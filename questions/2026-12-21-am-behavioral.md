# 2026-12-21 AM — Behavioral (Hard)

## Question
Can you describe a time when you had to lead your team through an unexpected outage in a production system, outlining how you coordinated the incident response, communicated with stakeholders, and implemented lessons learned to prevent recurrence?

## Hint
Think about the roles you assigned, the communication channels you used, and the post‑mortem process you followed.

## Answer
During a mid‑night outage of our user‑facing API, I immediately called a stand‑up with the on‑call engineer, the backend team, and the dev‑ops lead. We used a shared Slack channel for real‑time updates, and I escalated to the product manager to notify customers via the status page. While the engineers isolated the root cause—an accidental deployment of a buggy schema migration—I coordinated a rollback and drafted a brief incident report. After restoring service, we held a blameless post‑mortem, documented the failure point, added automated schema validation, and updated our deployment checklist to include a pre‑deploy test. The result was a 30% reduction in similar incidents over the next quarter and improved confidence in our release process.
