# Lesson 3 Notes — Jira + Slack Incident Integration

## Jira setup checklist (`jira_install.md` Step 5)

- [x] I created my own Atlassian account.
- [x] I can open my Jira Cloud site.
- [x] I selected or confirmed the Free plan.
- [x] I created the Balerica AI Incident Management project.
- [x] I know my **actual** project key (`BAI`).
- [x] I created and opened a manual test incident (`BAI-1`).
- [x] I saved the site URL, email, project key, and test issue key privately.
- [x] I have **not** shared any passwords or API tokens.

## BAM

**EC2 instance used for every terminal screenshot:** `i-094b92f96a41c6c2c` (`lab_0_instance`, t3.micro, us-east-1)

| Item | Screenshot | Instance ID | Result |
|------|------------|-------------|--------|
| BAM_5.2 | `screenshots/BAM_5.2.jpg` | i-094b92f96a41c6c2c | `jira.py --verify` connected to project BAI (Balerica AI Incident Management) |
| BAM_5.3 | `screenshots/BAM_5.3.jpg` | i-094b92f96a41c6c2c | `incident.py --test` created **BAI-3**, Slack status `sent` |
| BAM_5.4 | `screenshots/BAM_5.4.jpg` | — (Slack) | `#balerica-alerts` alert from `incident.py` with a working link to BAI-3 |
| BAM_5.5 | `screenshots/BAM_5.5.jpg` | — (Jira) | BAI-3 open in the BAI project, showing key, title and project |
| BAM_5.6 | `screenshots/BAM_5.6.jpg` | i-094b92f96a41c6c2c | Two runs of `bam_dup_check.py` both returned **BAI-4**; run 2 had `jira_created: False` |

After testing, I saved the configured server as the AMI `balerica-jira-lesson3` and terminated the instance.

### How the integration works

When something goes wrong, a Balerica agent calls `report_incident()` in `incident.py` with an agent name, severity, message and a stable incident ID. `incident.py` first checks its local SQLite state database to see whether that incident ID has already been reported. If not, it calls `jira.py`, which uses the Jira Cloud REST API to create a Task in the BAI project and returns the issue key and URL. `incident.py` saves that key and URL, then calls `slack.py`, which posts the alert to `#balerica-alerts` through the Incoming Webhook, with the Jira link included. Jira is called **before** Slack so that every alert points at a real ticket: an alert without a ticket has no owner or record, and if Jira fails, no misleading Slack message goes out. I verified both sides: the terminal showed `jira_key: BAI-3` and `slack_status: sent`, the Slack alert's link opened BAI-3, and BAI-3 appeared in the BAI project with the expected title and description.

### Troubleshooting note

Before running any test, I confirmed that adding the Jira settings had not broken the Slack configuration. I backed up `.env`, appended the Jira variables instead of overwriting the file, set it to `chmod 600`, and checked that the four existing `SLACK_` variables were still present (by name only, never printing values). I also made sure to create a **plain** Atlassian API token, not a "with scopes" token, because scoped tokens return 401 against an `*.atlassian.net` site URL. Then I ran `jira.py --verify`, which checks project access without creating a ticket, before running anything that creates issues.

### Duplicate detection (BAM_5.6)

The incident ID is stored in the SQLite database at `/opt/balerica-bank/data/incident_state.db` (set by `INCIDENT_STATE_DB`), in the `incidents` table. Each row holds the incident ID, Jira key, Jira URL, whether Slack was sent, and the creation time. On the first run of `BAM-DUP-CF-001`, no row existed, so `incident.py` created BAI-4, sent the Slack alert and recorded both. On the second run, it found the row, reused BAI-4 (`jira_created: False`) and skipped Slack (`slack_status: already_sent`). A **different** incident ID has no matching row, so it would create a new Jira issue and send a new Slack alert. That is why agents must build incident IDs from stable facts about the problem instead of random values or timestamps.
