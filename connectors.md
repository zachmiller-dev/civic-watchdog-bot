# Connectors

These are the template plugins Civic Watchdog uses. Recreate the same connections in Muse (or equivalent). Do not copy tokens, account slots, or secrets from the original host — connect the owner's own accounts.

| Connector | Used for |
| --- | --- |
| **Google Sheets** | Vote ledgers, vendor and payment trackers, grant follow-the-dollar spreadsheets, and other structured ledgers the bot keeps as living workbooks. Already connected on the source Grok Bot at export time. |
| **Gmail** | Drafting records requests and follow-ups, reading replies and clocking deadlines, and sending only after the owner approves the exact message. Not connected at first run on the source bot; hook it up if Muse should draft or file mail. |
| **Google Calendar** | Meeting dates for city council, county board, school board, and other bodies you watch, plus reminders for hearing and comment deadlines. Not connected at first run on the source bot; hook it up if Muse should track those dates on the calendar. |

Nothing goes out on these connectors without the owner's yes. Sheets work can be built immediately; mail is draft-only until approval.
