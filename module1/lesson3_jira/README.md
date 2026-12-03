# Agile Sprint Planning in Jira Cloud — "A Day in My Shoes"

## Overview

I set up a Scrum space in Jira Cloud and broke one full weekday of my life into an Agile work hierarchy: one epic, six user stories and 24 tasks, each with a story point estimate and a written definition of done. The goal was to practice the same skills used to plan engineering work: decomposing a large goal into small, estimable pieces and estimating effort consistently.

**Skills demonstrated**

- Jira Cloud administration: team-managed Scrum space, estimation and sprint features, workflow statuses
- Agile planning: epic → story → task hierarchy, user stories in "As a… I… so that…" form
- Relative estimation with story points on a consistent 1 / 2 / 3 / 5 scale
- Writing acceptance criteria ("Done when…") for every work item
- Jira Cloud REST API (`/rest/api/3/issue`) for bulk work item creation

## Work breakdown

| Key | Type | Summary | Story points |
|-----|------|---------|--------------|
| SSC-1 | Epic | A day in my shoes | — |
| SSC-2 | Story | As someone starting my day, I meditate, eat breakfast and get ready so I arrive at work calm and focused | 3 |
| SSC-3 | Story | As a commuter, I drive to and from work so I start my shift on time and get home safely | 2 |
| SSC-4 | Story | As an IT help desk technician, I support users through my shift so they can work without interruptions | 5 |
| SSC-5 | Story | As a SEIR Foundations student, I study after work so I keep moving toward a cloud role | 3 |
| SSC-6 | Story | As someone coming off a long shift, I eat and unwind so I recover for tomorrow | 2 |
| SSC-7 | Story | As someone who values rest, I meditate and prepare for bed by 10:00 PM so I am rested for a 6:00 AM alarm | 2 |
| SSC-8 | Task | [Morning] Wake up at the 6:00 AM alarm | 1 |
| SSC-9 | Task | [Morning] Morning meditation | 3 |
| SSC-10 | Task | [Morning] Bathroom and brush teeth | 1 |
| SSC-11 | Task | [Morning] Eat breakfast | 2 |
| SSC-12 | Task | [Morning] Shower | 1 |
| SSC-13 | Task | [Morning] Get dressed for work | 1 |
| SSC-14 | Task | [Commute] Drive to work | 2 |
| SSC-15 | Task | [Work] Clock in at 9:30 AM and check the ticket queue | 1 |
| SSC-16 | Task | [Work] Create new user accounts | 3 |
| SSC-17 | Task | [Work] Set up new user email accounts | 2 |
| SSC-18 | Task | [Work] Answer help desk calls and tickets | 5 |
| SSC-19 | Task | [Work] Lunch break | 2 |
| SSC-20 | Task | [Work] Bathroom and water breaks | 1 |
| SSC-21 | Task | [Work] Wrap up tickets and clock out at 6:00 PM | 1 |
| SSC-22 | Task | [Commute] Drive home | 2 |
| SSC-23 | Task | [Evening] Get home and change clothes | 1 |
| SSC-24 | Task | [Study] SEIR Foundations study session | 3 |
| SSC-25 | Task | [Study] Log progress and plan the next session | 1 |
| SSC-26 | Task | [Evening] Make and eat dinner | 2 |
| SSC-27 | Task | [Evening] Unwind with TV or reading | 1 |
| SSC-28 | Task | [Bedtime] Evening meditation | 3 |
| SSC-29 | Task | [Bedtime] Brush teeth and wash up | 1 |
| SSC-30 | Task | [Bedtime] Set out clothes and alarm for tomorrow | 1 |
| SSC-31 | Task | [Bedtime] Lights out by 10:00 PM | 1 |

- **Space name and key:** `SEIR-Saga_ClaudeFergile` / `SSC`
- **Total story points of all stories and tasks:** 59 (stories: 17, tasks: 42) across 1 epic, 6 stories and 24 tasks

## Estimation approach

Story points measure relative effort, not time. I used one scale across the whole space:

| Points | Meaning | Examples |
|--------|---------|----------|
| 1 | Quick, routine | Brushing teeth, getting dressed, clocking in |
| 2 | Some time or focus | Meals, the 20-minute commute, lunch break |
| 3 | A focused block of effort | Meditation sessions, study session, creating user accounts |
| 5 | The day's largest effort | Answering help desk calls and tickets |

**Largest item:** SSC-18, answering help desk calls and tickets, at 5 points. It fills most of my 9:30 AM to 6:00 PM shift, and every call is different, so it takes constant focus and problem-solving instead of following a routine. I gave it the highest value on my scale because nothing else in my day matches it for effort or unpredictability.

## Incident automation: EC2 → Jira → Slack

I also connected a Python incident pipeline on an AWS EC2 instance to Jira Cloud and Slack. When an agent reports a problem, `incident.py` creates a Jira ticket through the REST API, then posts a Slack alert linking to that ticket. A SQLite state database keyed on a stable incident ID prevents duplicate tickets and duplicate alerts. Secrets (Jira API token, Slack webhook) live only in a `chmod 600` `.env` file on the server and appear nowhere in this repo or its screenshots. Full write-up: [`lesson3_notes.md`](lesson3_notes.md).

| Item | Evidence | Screenshot |
|------|----------|------------|
| BAM_5.2 | `jira.py --verify` connects to the BAI project from EC2 | `screenshots/BAM_5.2.jpg` |
| BAM_5.3 | `incident.py --test` creates BAI-3 and sends the Slack alert | `screenshots/BAM_5.3.jpg` |
| BAM_5.4 | Slack `#balerica-alerts` alert with a working link to BAI-3 | `screenshots/BAM_5.4.jpg` |
| BAM_5.5 | BAI-3 in the Balerica AI Incident Management project | `screenshots/BAM_5.5.jpg` |
| BAM_5.6 | Same incident ID run twice returns the same ticket (BAI-4), no duplicate | `screenshots/BAM_5.6.jpg` |

**Skills demonstrated:** AWS EC2, Python virtual environments, Jira Cloud REST API, Slack Incoming Webhooks, idempotent incident handling with SQLite, secret handling, AMI backups.

## Screenshots

| File | Shows |
|------|-------|
| `screenshots/jira_estimation_on.jpg` | Space settings → Features with Estimation on and Story points selected |
| `screenshots/jira_epic.jpg` | The `A day in my shoes` epic with its child work items and their story points |
| `screenshots/jira_story.jpg` | Story SSC-2 with its Parent (SSC-1), description and story point estimate |
| `screenshots/jira_task.jpg` | Task SSC-9 with its Parent (SSC-1), description and story point estimate |
| `screenshots/jira_backlog.jpg` | The backlog with all stories and tasks and their story point values (59 total) |
| `screenshots/jira_backlog_2.jpg` | The rest of the backlog (SSC-12 to SSC-31) |
