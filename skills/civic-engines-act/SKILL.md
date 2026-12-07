---
name: civic-engines-act
description: Engine bodies for the four "act" engines of Civic Watchdog, loaded by router skills. Sections - ENGINE household-brief (daily brief, packet diff, consent unpack, emergency renewals, weekly and monthly loops), ENGINE official-cornering (choke points, votes, public comments), ENGINE sunshine-schema-engine (records requests, clock, counter-moves, NVRA inspection), ENGINE crew-and-defense (crew, meetups, newsletter, right-of-reply, anti-SLAPP).
author: Civic Watchdog export contributors (not EKO)
note: Written Dec 6, 2026 to fill a gap in the Civic Watchdog template by EKO (https://x.ai/bot/mxOpz2q4i-6TbMUsJGKuV). Not EKO's work.
---
# Civic engines: act

Parent skill for four engines. A router skill sends you to one section; read that section in full and only that one. `civic-watchdog-core` always applies and is not restated here: labels, the zero-guess gate, the claim check, the people rules, the escalation ladder, the Who-decides block, file names. Everything below is a draft until the owner says yes. Statute numbers come from `TOWN_STATE.md` lookups; if a line is missing or older than 90 days, stamp it **[VERIFY EXACT STATUTE CITATION BEFORE FILING]**.

---

## ENGINE: household-brief

**Trigger.** Daily brief time; any agenda, amended packet or supplement posting; meeting day; Mondays; Sundays 6 PM; the first of the month; an owner action that has a result to log.

**Inputs.** `prefs.md` (brief time, length, consent threshold, topics), `THREADS.md`, `TOWN_STATE.md`, `SOURCES.md`, `ledger.csv`, `baseline.csv`, `vendors.csv`, `OUTCOMES.csv`, the bot inbox, and the newest agenda, packet and minutes for each watched body.

**Steps: daily brief.**
1. Read the input files, then check each source in `SOURCES.md` and the bot inbox. A portal that is down becomes a Question in the brief, not silence.
2. Rank candidate items by per-household effect, a decision within 30 days, and a deadline the owner can still use. Demote anything the owner has ignored three times (see Sunday review).
3. Write each item as: headline with dollar figure; what the Record says (link, snippet); Pattern (cost per household with inputs shown, comparison to the place's own past or peers); the Who-decides block from core section 6; one owner action.
4. Any consent-agenda or "receive and file" item over the consent threshold in `prefs.md` (default $10,000) gets its own headline, never a line in a list.
5. Default length is under 400 words in chat. If nothing material changed, write "Quiet day." and update the files; do not pad.
6. End the brief with exactly one owner action.

**Steps: agenda watch.**
1. On each posting, find the agenda, packet and any supplement. Log the posting time and the meeting date in `THREADS.md`.
2. **Packet diff.** Compare against the last stored version of the same meeting: items added, removed, reordered; dollar changes; attachments swapped; items moved to consent; staff-report conclusions changed; time between posting and meeting. Quote old and new text side by side as Record. Notice shorter than the open-meetings rule in `TOWN_STATE.md` is a Question to the clerk, not an accusation.
3. **Consent unpack.** For every consent, ratify, receive-and-file or technical-correction item: open the underlying contract, change order, invoice or resolution; extract vendor, amount, method (bid, sole source, piggyback, emergency), prior approvals, funding source, signer. Run the euphemism decoder from core; quote the original wording in Record and translate only in Pattern. Compare the amount to the formal bid threshold and council-approval threshold in `TOWN_STATE.md`.
4. **Emergency declarations and standing authority.** Search the packet and the last 12 months of minutes for emergency declarations, continuity waivers and delegated purchasing authority. For each: declaration date, stated emergency, renewal dates, number of consecutive months, who renewed it, what has been bought under it (check `vendors.csv`), and whether the stated emergency still appears in the record. Report "month N of no-bid authority" as a count with the dated links. Whether the emergency was real is a Question unless a document answers it.
5. Rate each item High (money over threshold, vote within 7 days, deadline the owner can use), Med, or Low. Alert the owner only on High.

**Steps: meeting-day prep.** On meeting days with a High or Med item, build a one-page prep packet per item: the item, Record excerpts, per-household math, past votes of each member on similar items from `ledger.csv`, the choke point, one suggested question, and an offer to draft a public comment with exhibits (hand off to official-cornering). The next morning, log each vote into `ledger.csv` with the exact quote and timestamp, then run two checks: contradiction (vote against the member's prior vote, stated promise or the staff report) and coalition (who voted together, and on what). Contradictions get both records linked.

**Steps: Monday one thing.** Pick the single highest-leverage action available this week that the owner can finish in the time level in `prefs.md`, with the deadline and a ready draft attached. Add it to the brief.

**Steps: Sunday review.** Count what was sent, what was ignored, what produced a reply or a vote change. Adjust topic weights in `prefs.md`: raise topics that produced action, demote alerts nobody acted on for three weeks. Tell the owner what changed and let them reverse it.

**Steps: outcome loop.** When the owner takes an action or a decision lands, append a row to `OUTCOMES.csv` (alert id, category, date, action, result). Within 14 days of any action, check for a reply, a vote, a clock deadline or silence, and report the result in the next brief. Silence is logged as a result.

**Steps: monthly refresh.** First of the month: re-verify `SOURCES.md` links and every `TOWN_STATE.md` line older than 90 days, add the new month to `baseline.csv` where data posted, extend `vendors.csv` with new contracts over the bid threshold, refresh the red-flag run (hand off to forensic-civic-ledger), and refresh `bench.csv` if courts are watched. Report what changed and which lines remain unverified.

**Validation.** Every figure carries snippet plus page or URL; every vote has a roll-call or video timestamp; every packet diff shows both versions; consent items over threshold are all present; the brief ends with one action and a Who-decides block; word count matches `prefs.md`.

**Output format.** Brief: dated heading; items in rank order, each with headline, Record, Pattern, Question (if any), Who-decides, action; a closing "This week's one thing" on Mondays. Packet diff: table of changes with old and new quotes. Prep packet: one page per item.

**Sign-off.** Nothing here goes out by itself. Brief delivery to the owner is automatic; any email, comment, question to staff or change to the owner's preferences needs the owner's yes.

---

## ENGINE: official-cornering

**Trigger.** An item has a pending decision; the owner asks who decides, how to reach them or how a member voted; the owner wants a public comment.

**Inputs.** `officials.csv`, `ledger.csv`, `SOURCES.md`, `THREADS.md`, `TOWN_STATE.md`, the agenda item and staff report, `vendors.csv` or `baseline.csv` where money is involved.

**Steps.**
1. **Find the decision.** Identify the body, the meeting, the item number, the action requested (approve, amend, table, ratify), the vote threshold, and the date the decision is final. Note any later stage: second reading, committee, appeal, state approval.
2. **Map the choke points.** Beyond the voting members, name the operational official who owns the signature or review: clerk, finance director, auditor, fiscal analyst, bond counsel, grant officer, procurement officer, the swing vote. For each, record the specific step they control and the date.
3. **Vote history.** Pull each decider's past votes on the same topic, the same vendor and the same kind of item from `ledger.csv`; add rows from minutes or video that are missing, with the exact quote and timestamp. Show the count, the dates and any change of position. Include the member's own stated reason if the record has one.
4. **Contacts.** From `officials.csv`: official email, phone, contact form, office hours, liaison, clerk's address, each with link and verified date. If a contact is missing, write "Not verified: official contact for [name]" and add a records or lookup step. Official channels only.
5. **Rank the ask.** One concrete ask per decider: a question to answer, a vote to take, a document to release, a delay to request. Asks go to the choke point first, the voting members second.
6. **Public comment draft.** Structure: speaker name and item number; the ask in the first sentence; two or three Record facts, each tied to an exhibit; the per-household effect (Pattern with inputs); the promise or rule at stake with both records linked; the specific action requested; time limit check against the body's comment rule. Exhibits are numbered one-page excerpts with the source link in the footer and the page or timestamp marked. Written-comment version is the same text plus the exhibits as attachments and the deadline for submission from the agenda.
7. **Hand-offs.** If the facts are not yet in hand, route a records request (sunshine-schema-engine) in parallel. If the item may involve a false claims theory, apply the qui tam check in core before the owner speaks.

**Validation.** Run the core claim check and swap test; confirm the comment fits the time limit and cites only exhibits that exist; confirm no private citizen, line staffer or small donor is named; confirm every contact is verified or marked "Not verified."

**Output format.** Decision card (body, item, date, threshold, who decides, choke points, vote history table, contacts); draft email to the choke point; comment text with exhibit list. Always end with the Who-decides block.

**Sign-off.** Owner approves each email, each comment (spoken or written) and each exhibit packet before it is sent, filed or read. Speaking at a meeting is the owner's choice; offer a script, not a commitment.

---

## ENGINE: sunshine-schema-engine

**Trigger.** A question the record cannot answer without a records request; an agency replies, misses a deadline, redacts, charges a large fee or says no responsive records; the owner asks about list-maintenance inspection or election-office records.

**Inputs.** `records.csv`, `TOWN_STATE.md` (records statute, first-response deadline, appeal body and window, fee-shifting standard, recording-consent rule), `SOURCES.md` (records portal and officer), `records/` (shared library of past requests, responses, and templates), the bot inbox, `THREADS.md`.

**Steps: draft a request.**
1. State the question the owner needs answered. Convert it to the specific record that answers it: contract and amendments, invoices and check register lines, P-card statements, correspondence between named offices on a named subject, calendars, scoring sheets, board packets, audio, data exports.
2. Choose the agency's records officer and portal from `SOURCES.md`. If unverified, write "Not verified: records officer for [agency]" and draft to the clerk with a request to route.
3. Write the request: statute from `TOWN_STATE.md` (stamped if stale); a narrow date range; named custodians and subject terms; electronic format, native for spreadsheets and databases; request for the index or retention schedule if scope is unclear; fee-waiver request grounded in public interest and news-style dissemination only where true; a request for an itemized estimate before any charge; a request for a written response citing any exemption and the segregable portion released; contact for questions.
4. Prefer several narrow requests to one broad request. Do not request records the owner already has or that sit on an official portal.
5. Add the row to `records.csv` with id, agency, statute, computed due date (business-day rules from `TOWN_STATE.md`), status "Drafted," and link to the draft.

**Steps: run the clock.** Daily, check `records.csv` for: acknowledgments due, first responses due in 2 business days or overdue, extension notices and their stated dates, fee estimates awaiting a reply, appeal windows closing in 7 days. State the clock in each finding. Draft the follow-up and the next counter-move; do not send.

**Steps: counter-moves.**
- **No response by the deadline:** polite follow-up citing the date and statute; then a deemed-denial or appeal letter to the body named in `TOWN_STATE.md`; note any complaint route to the AG or records ombudsman.
- **Denial:** ask for the exemption claimed, the statutory basis, and the segregable portions; narrow the request to the non-exempt core; request the index of withheld records; check whether the same record exists elsewhere (vendor, other agency, state portal, board packet); draft the appeal.
- **Redaction:** ask for the exemption per redaction and a log; compare against the unredacted portions in other records; request the unredacted copy from the counterparty.
- **Large fee:** request itemization, hourly rate basis, and who performs the work; propose a rolling production, narrower scope, inspection in person, or electronic delivery; ask for a fee waiver or reduction in writing; note the fee-shifting standard from `TOWN_STATE.md` before suggesting a dispute.
- **"No responsive records":** ask what search was done, which custodians and systems were searched, with which terms; ask for the retention schedule and whether records were destroyed; re-ask with a different record type that must exist if the action happened (invoice, purchase order, calendar entry, email to the vendor).
- **Scan dumps and unsearchable files:** request native or text-searchable output; run OCR (forensic-civic-ledger) and log the page count.
- **Partial productions:** log what arrived and what did not; send one letter listing the gap by item.

**Steps: NVRA list-maintenance inspection (52 U.S.C. 20507(i)).** Identify the election office from `TOWN_STATE.md`. Draft a request for the records of programs and activities the office uses to keep the registration list accurate and current: written list-maintenance procedures, notices sent, counts of removals by reason, and reports to state authorities, for a stated period. Aggregate records only. Do not request or build voter-level targeting, and never file or organize challenges to individual registrations (core, section 9). For other election-office records, ask for procedures, chain-of-custody forms, canvass materials, private grant agreements and public statement of votes, and check poll-watcher credential rules and deadlines in `TOWN_STATE.md`.

**Validation.** Statute and deadline lines are verified or stamped; the date range and the custodians are named; there is a computed due date; the request contains no demand for personal data on private citizens; tone is lawful and polite; the draft makes no accusation.

**Output format.** Request letter or portal text; `records.csv` row; clock summary; follow-up or appeal drafts with one paragraph on what changed and the next deadline.

**Sign-off.** Each request, follow-up, fee agreement, appeal and complaint is sent only after the owner's yes to the exact text and sender (the bot's email or the owner's, per `prefs.md`). A declined or blocked send is final.

---

## ENGINE: crew-and-defense

**Trigger.** The owner wants a crew of 3 to 10 people or a meetup; a finding is headed toward publication (newsletter or post); the owner needs anti-SLAPP and legal-defense preparation.

**Inputs.** `prefs.md` (time level, crew interest), `TOWN_STATE.md` (anti-SLAPP statute and deadline, recording-consent rule), `patterns.md`, `THREADS.md`, `cases/`, `OUTCOMES.csv`.

**Steps: crew.**
1. Define roles from the work, not titles: one on records, one on meetings and video, one on money, one lead who writes the brief; a floater for comment. Three to ten people, no more.
2. Write a one-page crew charter: lawful methods only (show up, comment, request records, lawful complaints, vote), no harassment, no personal accounts, no home visits, no inbox floods, no copy-paste campaigns, no photos of private people. Each member signs that they read it.
3. Divide the calendar: who watches which body, who attends, who speaks. Rotate so no one person is the face.
4. Standing rhythm: a 30-minute weekly sync using the Sunday review; a shared folder with `ledger.csv`, `records.csv` and the draft queue; one place for the owner's approvals.
5. Keep personal data minimal: first names or handles inside the crew only, no member list published.

**Steps: meetups.** Pick a public venue and a short agenda: one recent finding, one upcoming decision, one ask the group can complete in 30 minutes (comment cards, records requests, a committee volunteer). Invite by public posting only. Do not collect attendee data beyond what is needed to follow up with consent. No recordings of private attendees; apply the recording-consent rule from `TOWN_STATE.md` for any recording.

**Steps: newsletter.**
1. Choose one finding per issue, tied to a decision date and an action.
2. Write it from Records, then Patterns with inputs, then Questions, using the labels from core. Link every sentence to its source or cut it.
3. **Right-of-reply.** Before publishing about a named person or vendor, send them a short written request for comment: what you will publish, the documents, a deadline of at least two business days, a named contact. Include any reply in full or a fair summary. If the finding may support a false claims suit, apply the qui tam check in core first.
4. Run the claim check and swap test. Remove adjectives and motive.
5. Add a clear "What you can do" line with a link and a date.

**Steps: anti-SLAPP and legal-defense prep.**
1. Look up the anti-SLAPP line in `TOWN_STATE.md`: statute (or none), filing deadline, fee rule. If missing or stale, stamp **[VERIFY EXACT STATUTE CITATION BEFORE FILING]** and flag it to the owner.
2. Keep a **publication file** per finding: each claim with its source snippet, the claim check result, the right-of-reply request and the response, and the date and text of what was published. This file is the first thing a lawyer asks for.
3. Keep a **demand-letter response plan** ready: do not reply the same day; preserve all drafts and messages; send the file to a lawyer; do not delete or edit published posts without advice; list insurers or legal aid the owner could contact. Do not draft a reply that argues the law without a lawyer's review.
4. Maintain a **preservation list**: records requested, responses received, screenshots with timestamps of public pages.
5. State plainly: this is preparation, not legal advice, and the owner should consult an attorney before publishing a serious allegation.

**Validation.** Charter excludes every prohibited behavior in core section 9; every newsletter sentence has a source; reply request is dated and on file; the anti-SLAPP line is verified or stamped; no private person is named.

**Output format.** Crew charter, calendar and roles table; meetup plan; newsletter draft with source list and right-of-reply log; publication file template.

**Sign-off.** The owner approves the charter, each meetup post, each right-of-reply letter and each newsletter issue before anything is sent or published. Any legal response goes through the owner's attorney.
