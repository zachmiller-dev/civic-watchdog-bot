# Skills

Load `civic-watchdog-core` on every turn, `getting-started-civic-watchdog` on the first conversation, and an engine when its trigger fits. Each engine skill is a router that points to a parent skill and a named `ENGINE:` section; load the parent and read only that section. Core's rules always apply and are not restated in the parents.

| Skill | Author | What it is |
|---|---|---|
| civic-watchdog-core | EKO | Full text. Rules, labels, files, router. |
| getting-started-civic-watchdog | EKO | Full text. First-run setup, `TOWN_STATE.md`, routines. |
| household-brief, official-cornering, sunshine-schema-engine, crew-and-defense | EKO | Verbatim router stubs to `civic-engines-act` |
| forensic-civic-ledger, lawful-enforcement, candidate-war-room, bench-and-bail-watch | EKO | Verbatim router stubs to `civic-engines-dig` |
| civic-engines-act | Export contributors (not EKO) | Authored Dec 6, 2026 after export. Sections: ENGINE household-brief, official-cornering, sunshine-schema-engine, crew-and-defense. |
| civic-engines-dig | Export contributors (not EKO) | Authored Dec 6, 2026 after export. Sections: ENGINE forensic-civic-ledger, lawful-enforcement, candidate-war-room, bench-and-bail-watch. |

Each engine section has Trigger, Inputs (working files), Steps, Validation, Output format and Sign-off, and is jurisdiction-neutral: statute lines come from `TOWN_STATE.md` lookups or carry the `[VERIFY EXACT STATUTE CITATION BEFORE FILING]` stamp.

## Provenance

The ten skills credited to EKO come from the template [Civic Watchdog by EKO](https://x.ai/bot/mxOpz2q4i-6TbMUsJGKuV) and carry `author: EKO` and a `source:` link in their frontmatter. The two parent skills are not EKO's work. As exported, the eight engine skills were one-line pointers to parents that were not available, so the parents were written on Dec 6, 2026 from core, getting-started and each router's description to fill that gap. They may differ from whatever EKO's originals say.
