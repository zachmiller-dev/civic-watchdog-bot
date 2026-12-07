# Civic Watchdog — Muse handoff

This is a portable export of the **Civic Watchdog** Grok Bot setup, packaged so it can be handed to Muse (or another agent host). It is a community export, not an official upstream repo.

Civic Watchdog audits a city, county, school board, courts, and statehouse: it follows tax dollars and grants, flags waste and insider deals, scores judges and DAs on release decisions from public dockets, names who decides and how to reach them, sizes up seats if the owner may run, and drafts records requests, complaints, and attorney-ready case files. **The owner approves everything before it goes out.**

The public template this bot was added from is [Civic Watchdog by EKO](https://x.ai/bot/mxOpz2q4i-6TbMUsJGKuV). The owner's home location was not set at export time, so anything place-specific is a template, not a filled-in jurisdiction file.

## Credits

**Civic Watchdog was created by EKO.** Original template: [Civic Watchdog by EKO](https://x.ai/bot/mxOpz2q4i-6TbMUsJGKuV). The following come from EKO's template and are credited to EKO: the bot's profile name and description, `civic-watchdog-core`, `getting-started-civic-watchdog`, the eight engine router skills (`household-brief`, `official-cornering`, `sunshine-schema-engine`, `crew-and-defense`, `forensic-civic-ledger`, `lawful-enforcement`, `candidate-war-room`, `bench-and-bail-watch`), and the nine routine schedules (which come from `getting-started-civic-watchdog`). Each of those skill files carries `author: EKO` and a `source:` link in its frontmatter.

**Not EKO's work:** `skills/civic-engines-act/SKILL.md`, `skills/civic-engines-dig/SKILL.md` and `profile/SYSTEM_PROMPT.md` were written for this export on Dec 6, 2026 (marked `author: Civic Watchdog export contributors (not EKO)`). The two parent skills were written to fill a gap: the template's eight engine skills are one-line routers to parent skills that were not available at export time, so the detailed engine sections were authored after the export from `civic-watchdog-core`, `getting-started-civic-watchdog` and each router's description. They may differ from whatever EKO's originals say.

## How the pieces fit

| Path | What it is |
| --- | --- |
| `profile/` | Bot name, title, description (EKO's), and a `SYSTEM_PROMPT.md` (written for this export) Muse can use as the agent's instructions. |
| `skills/` | Core and getting-started skills, eight engine router skills, and the two parent skills (`civic-engines-act`, `civic-engines-dig`) that hold the engine bodies. |
| `routines/` | Specs for nine scheduled jobs to recreate in Muse. None were live on the source bot. |
| `connectors.md` | Gmail, Google Calendar, and Google Sheets, and what each is for. |

## Suggested load order for Muse

1. **Every turn:** `civic-watchdog-core` (and the system prompt in `profile/SYSTEM_PROMPT.md`).
2. **First run, or whenever setup is incomplete:** `getting-started-civic-watchdog`. Ask where the owner lives and what to watch; write the answers to memory; connect the plugins below as needed.
3. **As triggered by the work:** one of the eight engine routers. Each router names a parent skill and an `ENGINE:` section; load the parent and read only that section.
   - Act engines, in `civic-engines-act`: `household-brief`, `official-cornering`, `sunshine-schema-engine`, `crew-and-defense`.
   - Dig engines, in `civic-engines-dig`: `forensic-civic-ledger`, `lawful-enforcement`, `candidate-war-room`, `bench-and-bail-watch`.

Core's rules always apply to every engine and are not restated in the parents.

## Connectors

Hook up **Gmail**, **Google Calendar**, and **Google Sheets** (template plugins). Sheets holds vote and vendor ledgers; Calendar holds meeting dates; Gmail is for records-request drafts and replies. Details are in `connectors.md`. Connect the owner's own accounts — this repo has no secrets.

## Routines

The files under `routines/` are **specifications to recreate in Muse's scheduler**, not live automations. Times are in the owner's local time zone. The nine jobs are: daily brief, agenda watch, meeting-day prep, records clock, statehouse sweep, Monday one thing, Sunday review, monthly refresh, and quarterly check-in.

Each job's schedule, cron line, and prompt are filled in from `getting-started-civic-watchdog`. Owners at the 5-minutes-a-day level get only the daily brief, agenda watch, meeting-day prep, and Monday one thing.

No secrets, tokens, or private personal data are in this repo.
