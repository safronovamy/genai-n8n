# LinguaProgressBot — Language Learning Tracker

An educational n8n project that lets learners set weekly language goals and log study sessions in Telegram. A scheduled workflow compares time spent with each goal and sends a weekly summary.

## Video Demo

[Watch LinguaProgressBot in action on YouTube](https://youtu.be/O4qgy8dAPY0)

## Workflows

- [Intake](workflows/intake.json) uses an OpenAI model to interpret messages, validates the result, and stores goals and study logs in Google Sheets. It asks for clarification when needed.
- [Weekly report](workflows/weekly-report.json) aggregates study time, compares it with weekly targets and prepares feedback for Telegram. It includes a separate path for users with no study logs.

### Telegram intake

```mermaid
flowchart TD
    N0["Telegram Trigger"]
    N1["Normalize to JSON"]
    N2["Extract Context"]
    N3["intent"]
    N4["Validate + Enrich + Normalize"]
    N5["Split out goals"]
    N6["Append or update row in sheet1"]
    N7["Confirm goals"]
    N8["Help"]
    N9["Clarification"]
    N10["If goal exists for language?"]
    N11["Append study_logs"]
    N12["Confirm log"]
    N13["Ask set goal"]
    N14["Upsert user"]
    N15["Build goals summary"]
    N16["Get row(s) in sheet"]
    N17["Check goal by goal_key"]
    N0 --> N2
    N1 --> N4
    N2 --> N1
    N3 --> N5
    N3 --> N16
    N3 --> N8
    N3 --> N9
    N4 --> N14
    N4 --> N3
    N5 --> N6
    N6 --> N15
    N10 -->|Yes| N11
    N10 -->|No| N13
    N11 --> N12
    N15 --> N7
    N16 --> N17
    N17 --> N10
```

### Weekly report

```mermaid
flowchart TD
    N0["Schedule Trigger"]
    N1["Send a text message"]
    N2["Read users"]
    N3["Read study_logs"]
    N4["Read weekly goals"]
    N5["Aggregate + Compare"]
    N6["Message"]
    N7["Weekly feedback"]
    N8["Compose report text"]
    N9["Merge"]
    N10["Prepare feedback input"]
    N11["Attach feedback"]
    N12["Determine report week"]
    N13["If has logs?"]
    N0 --> N2
    N2 --> N12
    N3 --> N9
    N4 --> N9
    N5 --> N13
    N7 --> N11
    N8 --> N1
    N9 --> N5
    N10 --> N7
    N11 --> N8
    N12 --> N4
    N12 --> N3
    N13 -->|Yes| N10
    N13 -->|No| N6
```

## Local demo

1. Copy .env.example to .env. Choose a supported n8n image tag compatible with the exported nodes, generate a fresh random encryption key and set the public HTTPS webhook base URL for Telegram. Keep the editor private. The included Compose file binds the editor to localhost and uses a new named volume. A public webhook endpoint is not included.
2. Run `docker compose up -d` and open http://localhost:5678. Complete the local account setup.
3. Create a blank Google spreadsheet with these tabs and first-row headers in the order shown.

| Tab | Headers |
| --- | --- |
| users | user_id, username, first_name, last_seen |
| weekly_goals | goal_key, week_id, user_id, language, goal_minutes, updated_at |
| study_logs | timestamp, week_id, user_id, language, minutes, topic, raw_text |

4. Import both JSON files separately. Both are inactive. Assign your own Telegram bot, Google Sheets OAuth2 and OpenAI credentials in the relevant nodes. Replace YOUR_SPREADSHEET_ID in every Sheets node, reselect the tab if needed and verify column mappings.
5. Check the schedule, time zone and models before activating either workflow. Use a dedicated test bot, test account and spreadsheet. Keep the bot restricted to trusted testers.

## Manual checks

Try “Set my Spanish goal to 120 minutes this week” and “I studied Spanish grammar for 30 minutes”. Verify the goal and log in Sheets. Run the report for the same week and check that the test chat receives 30 of 120 minutes. Also check missing goals and a week without logs. These are suggested checks, not recorded test results.

## Privacy and limitations

The workflows process Telegram identifiers, message text and learning activity. Data passes through external services, including OpenAI, and model calls may incur charges. Use fictional demo data. Review any new exports for identifiers and credentials before sharing. Never commit .env or the n8n data volume.
