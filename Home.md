Welcome to the readiness-dashboard-prototype wiki!

a single-page HTML prototype of an agent-readiness dashboard for a capability team. Show a table of 12 services with score, level (L0–L4), top finding and open PRs. Clicking a service opens a side panel with its findings, evidence and a ‘view suggested fix’ button.

It’s a live page you can open from the card. All the data is made up and labeled as a prototype.

It shows the Infra Provisioning team’s 12 services:

Summary bar at the top: human interventions needed in the last 7 days (the north-star metric), the average score, how many services are at L3 or above, open blockers, and open fix PRs.
Table: each service’s score, its level from L0 to L4, its most serious finding, open fix PRs and a 6-week trend. You can filter by level, search, and sort by clicking a column heading.
Side panel: click any service to see what it needs to reach the next level, the share of agent tasks done without a person, and every finding. Each finding shows its evidence and what caught it (a rule check, the AI reviewer, or a sandbox test).
View suggested fix: shows the drafted change as a before-and-after code diff, its PR number and expected score gain. Some findings correctly say there’s no automatic fix because they need a design change by the team.