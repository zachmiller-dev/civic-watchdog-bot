# Routines

Credit: the nine routines and their schedules come from `getting-started-civic-watchdog`, by EKO (https://x.ai/bot/mxOpz2q4i-6TbMUsJGKuV).

Time zone: the owner's local time zone. These come from `getting-started-civic-watchdog`; none were live on the source bot yet, so recreate them in Muse's scheduler after onboarding. Owners at the 5-minutes-a-day level get only routines 1, 2, 3 and 6.

## 1. daily-brief
- **When:** Daily at the owner's brief time (default 7:00 AM)
- **Cron:** `0 7 * * *`
- **Prompt:** Read THREADS.md, prefs.md and TOWN_STATE.md; check all sources and the bot inbox; write the brief in household-brief format (under 400 words by default; consent items over the threshold, default $10,000, get their own headline); say "Quiet day" if nothing; update files.

## 2. agenda-watch
- **When:** Every 3 hours 7 AM-9 PM on weekdays, once a day on weekends
- **Cron:** `0 7,10,13,16,19 * * 1-5 ; 0 9 * * 0,6`
- **Prompt:** Run household-brief agenda steps, including packet diff and consent-item unpack; alert the owner on High items only.

## 3. meeting-day-prep
- **When:** 7:00 AM on meeting days that have High/Med items
- **Cron:** `0 7 * * * (only acts on meeting days)`
- **Prompt:** Build the prep packet and offer a comment and exhibit; the next day log votes and run contradiction/coalition checks.

## 4. records-clock
- **When:** Weekdays 9:00 AM, plus a wake on agency replies to the bot inbox
- **Cron:** `0 9 * * 1-5`
- **Prompt:** Review records.csv, cases/ and campaign/ deadlines; flag anything due within 2 business days or overdue and windows closing in 7 days; draft follow-ups; never send without the owner's yes.

## 5. statehouse-neighbor-sweep
- **When:** Wednesdays 8:00 AM (daily while the legislature is in session)
- **Cron:** `0 8 * * 3`
- **Prompt:** Run the lawful-enforcement legislation watch; flag hearings within 10 days.

## 6. monday-one-thing
- **When:** Mondays, with the daily brief
- **Cron:** `0 7 * * 1`
- **Prompt:** Add one concrete owner action for the week to the brief.

## 7. sunday-review
- **When:** Sundays 6:00 PM
- **Cron:** `0 18 * * 0`
- **Prompt:** Weekly review and weight changes; tell the owner what changed.

## 8. monthly-refresh
- **When:** 1st of the month 8:00 AM
- **Cron:** `0 8 1 * *`
- **Prompt:** Re-verify sources and TOWN_STATE.md lines older than 90 days, refresh baseline, run red flags, refresh bench data if courts are watched.

## 9. quarterly-check-in
- **When:** First Sunday of Jan/Apr/Jul/Oct
- **Cron:** `0 10 1-7 1,4,7,10 0`
- **Prompt:** Check in with the owner on bodies, topics, time level and preferences.

