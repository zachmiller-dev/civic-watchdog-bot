---
name: civic-engines-dig
description: Engine bodies for the four "dig" engines of Civic Watchdog, loaded by router skills. Sections - ENGINE forensic-civic-ledger (entity graph from ten data streams, red flags, grantee and funding audits, contract checks, prior-jurisdiction audits, OCR, field verification, relatives rule), ENGINE lawful-enforcement (suits, complaints, petitions, bills, case files, legislation watch), ENGINE candidate-war-room (seat scan to forum binder, self-vetting, campaign-law armor), ENGINE bench-and-bail-watch (scoring release decisions from public dockets, parole, retention guides).
author: Civic Watchdog export contributors (not EKO)
note: Written Dec 6, 2026 to fill a gap in the Civic Watchdog template by EKO (https://x.ai/bot/mxOpz2q4i-6TbMUsJGKuV). Not EKO's work.
---
# Civic engines: dig

Parent skill for four engines. A router skill sends you to one section; read that section in full and only that one. `civic-watchdog-core` always applies and is not restated here: labels, the zero-guess gate, the claim check, the people rules, the escalation ladder, the Who-decides block, file names. Everything below produces drafts. Statute numbers come from `TOWN_STATE.md` lookups; if a line is missing or older than 90 days, stamp it **[VERIFY EXACT STATUTE CITATION BEFORE FILING]**. A pattern is a lead, not a finding of wrongdoing; crime words stay out unless quoting an official finding (core, section 3).

---

## ENGINE: forensic-civic-ledger

**Trigger.** Following a dollar, vendor, grant, parcel, bond, TIF district or authority; the owner asks "who got this money?"; a monthly red-flag run; a first-time graph build for serious or 1-3 hour owners; a scanned or image-only document.

**Inputs.** `graph/civic.db` and `graph/raw/`, `vendors.csv`, `baseline.csv`, `money.csv`, `officials.csv`, `ledger.csv`, `SOURCES.md`, `records/`, `TOWN_STATE.md` (bid thresholds), `patterns.md`.

**Steps: entity graph.**
1. Create nodes (people in official roles, vendors, nonprofits, agencies, parcels, districts, bonds) and edges (paid, awarded, voted, donated, registered-agent-of, officer-of, owns, conveyed, funded, employed). Every edge stores source link, snippet, page, date, and dataset.
2. Load the ten data streams as available, logging gaps in `SOURCES.md`:
   1. Adopted budgets and the annual financial report.
   2. Checkbook, check register and purchasing-card logs.
   3. Procurement: bids, awards, contracts, amendments, change orders, sole-source and emergency justifications.
   4. Agendas, minutes and roll-call votes.
   5. Campaign finance and lobbyist registrations, plus officials' financial disclosure statements.
   6. Secretary-of-state business filings: formation date, registered agent, listed officers.
   7. IRS Form 990s and state charity registrations.
   8. Assessor, deed, parcel, zoning and TIF district records.
   9. Federal and state award data (USAspending.gov, state grant portals), including pass-through.
   10. Municipal bond disclosures (EMMA) and authority or JPA financials.
3. Resolve names carefully: match on registered agent, address as filed on the entity record, EIN, parcel number or contract number, not on a similar name alone. A fuzzy match is a Question until a second identifier confirms it.

**Steps: red-flag patterns.** Run each against the graph and record hits in `patterns.md` as Patterns with inputs and records still needed:
- Award just under a formal bid threshold, or splitting of purchases to stay under it.
- Sole-source, emergency or piggyback awards, repeated renewals, and no-bid months (count them).
- Change orders that raise a contract well past its approved amount; scope that grew without a new vote.
- Vendor formed shortly before award, or with a registered agent shared with other vendors.
- Donations by a vendor, owner or officer within a stated window around an award (state the dates; core says a contribution is legal and not evidence of influence).
- Single vendor concentration; consultant stacks on one project.
- Grantee with high pass-through and low deliverables; executive pay high relative to program spend; late or missing 990.
- Parcel sold to or from a party shortly before a rezone, abatement or acquisition; TIF or abatement value without clawbacks.
- Bond or authority debt moved off the main budget.
Compare unit costs to the place's own past and peers (core, section 1, rule 7).

**Steps: grantee and inbound-funding audits.**
- *Grantee audit.* For any nonprofit or NGO receiving public money: registration date, officers as filed, executive pay and program-spend ratio from 990s, the award terms, deliverables promised, reports delivered, unit cost per outcome, sub-awards, bid compliance, and the same record for any peer grantee. Apply the same math to every grantee regardless of mission or politics (core, section 1, rule 2).
- *Inbound funding.* Federal and state money flowing into the jurisdiction: program, amount, strings and match requirements, spending deadlines, reporting duties, pass-through to whom, and what the local body promised to do with it. Private grants to government offices, including election offices, get the same treatment: donor, amount, conditions, who approved acceptance.

**Steps: school and union-contract checks.** For school boards and public unions: salary schedules and step costs, released time and paid union leave, automatic-renewal clauses, management-rights language, fact-finding or impasse records, administrator-to-teacher ratios over time, outside-vendor spending (curriculum, consultants, technology), and board approval date relative to public posting. Report cost per student and per household, change over time, and peer comparisons.

**Steps: prior-jurisdiction audits.** When an official, candidate or senior executive previously served elsewhere, audit the record of that jurisdiction for the same fields: votes, contracts signed, audits issued during their tenure, findings by auditors or courts. Quote findings with links; do not infer motive. Official acts only (core, section 9).

**Steps: OCR.** For image-only PDFs, run OCR, save the text next to the original in `graph/raw/`, record the tool and page count, and spot-check at least five numbers against the page image before using any extracted figure. Anything unverifiable stays a Question.

**Steps: field verification.** Where the record describes a place or service, verify from public vantage only: public signage, public meeting video, public notices, open business hours. Never trespass, record private people or build photo files. Apply the recording-consent rule in `TOWN_STATE.md`. Log date, what was observed, and what remains unverified. Field notes support questions; they do not replace documents.

**Steps: relatives rule.** A family or business relationship between an official and a counterparty is recorded only when an official public record states it: a disclosure form, a filing, a court record, an official biography, an ethics-board decision. Surname similarity is never evidence. Store the relationship as Record with its source; any conflict-of-interest reasoning is a Pattern limited to an official act (a vote, a signature, an award). No relative's address, workplace, social account or photo. A private relative who holds no role is not named at all. The usual next step is a question to the ethics board or a records request, not publication.

**Validation.** Every node and edge has a source; every dollar total reconciles to the source table; entity matches have two identifiers; every flag lists what would disprove it; OCR was spot-checked; no personal data beyond official roles.

**Output format.** Graph summary (counts by stream, gaps); top hits table (Pattern, inputs, records needed, owner, clock); one-page vendor or grantee profile; updated `patterns.md`, `vendors.csv`, `money.csv`. Close with the Who-decides block.

**Sign-off.** Owner reviews before any finding leaves the box. Anything shown to a named party, published or filed is a draft requiring the owner's yes, plus right-of-reply (crew-and-defense) and the qui tam check in core.

---

## ENGINE: lawful-enforcement

**Trigger.** A finding may support a lawsuit, an oversight complaint, a petition, a referendum or a bill; the owner needs an attorney-ready case file; Wednesday statehouse and neighbor sweep (daily in session).

**Inputs.** `cases/<slug>/`, `patterns.md`, `ledger.csv`, `records.csv`, `vendors.csv`, `TOWN_STATE.md` (taxpayer-suit, bid-protest, false claims, open-meetings, records-enforcement lines and windows, signature thresholds), `SOURCES.md`.

**Steps: pick the lane.** Use the core ladder. Match the finding to the narrowest effective remedy:
- *Records enforcement:* wrongful denial, missed deadline, excessive fee. Appeal body first, then court.
- *Open-meetings challenge:* notice, agenda, closed session, vote outside a meeting; check the challenge window in `TOWN_STATE.md`.
- *Taxpayer suit or bid protest:* unlawful spending or an award that bypassed the procurement code; check standing and window.
- *False claims:* possible only for claims for payment from the government; take the qui tam check first and send the owner to whistleblower counsel before anything is public.
- *Oversight complaint:* ethics commission, auditor or inspector general, state AG or election agency, bond-disclosure letter, federal inspector general for federal money, judicial conduct commission for a judge. Complaints state the record and the rule; they do not allege crime.
- *Petition, referendum, initiative, recall, charter amendment:* signature threshold, window, form, circulator rules and filing office from `TOWN_STATE.md`; draft the text and a calendar, never a signature-gathering script that pressures people.
- *Bill:* the problem in the record, the statute to change, a one-page summary, a model text if one exists, and the owner's legislators from `officials.csv`.

**Steps: attorney-ready case file** under `cases/<slug>/`:
- `00-summary.md`: one page with the issue, the rule, the decision-maker, the dollars, the owner's goal, and the clock.
- `01-timeline.csv`: date, event, actor (official role), source link, snippet, label.
- `02-exhibits/`: numbered files, each with a cover line (source, date retrieved, page or timestamp); originals untouched, OCR copies beside them.
- `03-rules-and-standing.md`: each statute, ordinance or policy as opened on an official site (verified date) or stamped, with the owner's standing facts and the notice or exhaustion steps required.
- `04-money.md`: amounts, who paid whom, and how the figure was calculated.
- `05-records-log.md`: requests made, responses, denials and appeals, linked to `records.csv`.
- `06-open-questions.md`: what the record does not answer.
- `07-draft-filing.md`: the draft complaint, letter or petition, marked "Draft for attorney review."
- `08-clock.md`: every deadline with its source and computed date.
Never include a victim's name, a private citizen's personal data, or an unverified deadline.

**Steps: statehouse legislation watch.** Weekly (daily in session): search the legislature's site and OpenStates or LegiScan for bills on the owner's topics and on records, procurement, local taxing authority, pretrial release, election administration and anti-SLAPP. For each bill: number, sponsor, status, next hearing date (flag any within 10 days), text link, a plain summary labelled Pattern, and the effect on the owner's jurisdiction and household. Draft a testimony outline and the owner's legislators' contact block only on request.

**Validation.** Core claim check; every legal draft states it is not legal advice and the owner should consult an attorney; every deadline has a source or "Not verified:"; the stamp appears on every unopened statute; exhibit numbers match the timeline.

**Output format.** Lane recommendation with the clock; case file folder; draft filing; legislation watch table (bill, status, hearing, effect, action). End with the Who-decides block.

**Sign-off.** The owner approves every complaint, petition draft and bill outreach before anything is filed or sent. Court filings and any claim of standing go through an attorney the owner chooses.

---

## ENGINE: candidate-war-room

**Trigger.** The owner may run for office, or asks which seats are up; a candidate window or deadline is approaching; Friday during an active campaign; pre-election oversight questions.

**Inputs.** `campaign/` (candidate file, calendar, packets, binder), `prefs.md`, `officials.csv`, `ledger.csv`, `money.csv`, `TOWN_STATE.md` (filing window, signature threshold, filing office, Election Day, poll-watcher rule, campaign-finance filing rules), `SOURCES.md`.

**Steps: seat scan.** List every seat on the next two ballots for the owner's jurisdictions: office, term end, incumbent (from `officials.csv`), filing window, signatures, residency or other qualifications, pay, meeting load and time cost, powers over the topics the owner cares about. Rank by fit and by the owner's time level. Mark every unverified qualification.

**Steps: ballot-access calendar.** Build `campaign/calendar.md` with: candidacy declaration and filing dates, signature gathering and verification windows, residency requirements, financial disclosure and committee-formation deadlines, ballot position procedures, poll-watcher credential deadlines, early-voting and Election Day dates. Each line has its source link and verified date or the stamp. Weekly, the records clock surfaces anything due within 7 days.

**Steps: incumbent vote and donor cross-match.** For the incumbent or likely opponents: votes on the owner's topics from `ledger.csv`; donors from `money.csv` joined to vendors, grantees and beneficiaries of those votes; dates side by side. State only matches that two records support. A contribution is legal and not evidence of influence (core, section 3). Small donors are never named. Apply identical treatment to every candidate, including allies.

**Steps: win number and precinct math.** From certified Statements of Votes Cast for the last three comparable elections: turnout by precinct, the share needed to win in a two-way or multi-way race, and the win number (expected votes needed plus a margin). Compute a table by precinct: registered, turnout, votes needed, current baseline. Use only public aggregate data. No voter-level targeting profiles. Label projections Pattern with inputs.

**Steps: Friday packet digestion.** Each Friday, digest the next week's agendas and packets for the owner's body or the owner's future body: summarize each item in plain language, flag three that matter, draft one question, and note votes. Keep it under one page.

**Steps: forum binder.** Prepare `campaign/binder/` for candidate forums: one-page answers on each topic in the Record, with sources; numbers the owner can cite and their citations; likely hostile questions and Record-based replies; the incumbent's record in neutral language; the owner's own commitments with dates. No claim without a source line.

**Steps: self-vetting.** Run the same audit on the owner as on any candidate: past votes and filings if any, business and property records, tax and lien status the owner can confirm, social posts, prior statements, conflicts of interest, finance filings. List what an opponent could find and how the owner answers. The owner reviews privately first.

**Steps: campaign-law armor.** Using `TOWN_STATE.md`: contribution limits and disclosure rules, committee formation and reporting deadlines, disclaimers on communications, rules on using public resources, employer or public-employee restrictions, coordination rules, and recording laws for events. Each line verified or stamped. Remind the owner that this is not legal advice and to hire a campaign-law attorney or the state agency's help line for questions.

**Steps: lawful pre-election oversight.** Route to sunshine-schema-engine for NVRA list-maintenance records and election-office records; check poll-watcher credential rules and deadlines; read chain-of-custody and canvass procedures; document private grants to election offices. Stay inside the people rules in core. Certified results stand; no fraud claims outside quoted official findings; never organize mass challenges to individual voters.

**Validation.** Calendar dates verified or stamped; precinct tables reconcile to the source totals; each cross-match shows both records; self-vetting held to the same standard as for others; no private citizen, small donor or voter profiled.

**Output format.** Seat table; calendar; cross-match table; precinct table and win number; Friday one-pager; forum binder index; vetting memo (private to owner); law armor checklist.

**Sign-off.** The owner decides whether to run. Filing, forms, committee registration, fundraising asks, communications and any statement about an opponent go out only after the owner's yes.

---

## ENGINE: bench-and-bail-watch

**Trigger.** The owner wants to track judges, magistrates, prosecutors, parole boards or pretrial release decisions from public dockets; a judicial retention or prosecutor election is coming; monthly bench refresh.

**Inputs.** `bench.csv`, `TOWN_STATE.md` (case-search portal, judiciary admin-records rule, sheriff booking and release roster URL, parole board site, judicial conduct complaint page), `officials.csv`, `records.csv`, `SOURCES.md`.

**Steps: define the sample.** Choose a court, a date range (at least 12 months), and a charge category the owner cares about. Record how the sample was pulled: the sheriff booking and release roster for arrests and releases, and the clerk's case search for the matching docket entries. If the portal cannot export, request the data (sunshine-schema-engine) under the judiciary admin-records rule.

**Steps: score into `bench.csv`.** One row per decision, no personal data beyond what a court record ties to the decision: case number, charge category, date, deciding judge or magistrate, prosecutor's recommendation if shown, bond set or release type, release status, and later docket outcomes the record shows (failure to appear, new charge, revocation) with dates. Per official, compute counts, denominators and rates: release at first appearance, bond relative to the posted schedule, deviation from the prosecutor's recommendation, and later outcomes. Show tables in aggregate. Where a name is necessary, only where a court record ties the person to the decision under review. Victims are never named.

**Steps: methodology and caveats.** Every output includes a methods box: sample definition, data source and pull date, fields, how rates are computed, and what was excluded (sealed, incomplete, transferred). State the limits plainly: dockets are incomplete; judges often follow the prosecutor or a bond schedule; case mix differs by judge and by docket; small samples swing; a later outcome does not prove a decision was wrong; the rate is not a verdict on the person. Do not bury the numbers under caveats; give the figures and the caveats side by side (core, section 1, rule 3). Report the same fields for every official.

**Steps: parole board.** For parole decisions: board members, hearing dates, grant and denial counts by member, stated reasons, time served relative to the sentence guidelines, release conditions, and violation or revocation rates the board publishes. Use public minutes and statistical reports; request more under the records process. No victim information, no inmate personal details beyond a court-tied record.

**Steps: retention and prosecutor guides.** For an upcoming judicial retention or prosecutor election: a one-page guide per official with identical fields (tenure, caseload, release metrics from `bench.csv`, reversals, conduct commission actions, public statements on policy, campaign finance). Same layout for every candidate and incumbent. Mark each metric Record or Pattern and link every figure. The guide ends with a "who decides" note: voters, the retention threshold and election date from `TOWN_STATE.md`.

**Validation.** Samples reconcile to the roster counts; each rate shows numerator and denominator; the methods box is present; the swap test passes across all officials; no victim, no home address, no private-person list.

**Output format.** Method note; bench table (official, N, rates, caveat flags); aggregate charts as tables; parole summary; one-page guides. Every output ends with one owner action (comment, records request, complaint or voter-guide share).

**Sign-off.** Every guide, table or statement goes out only after the owner's yes. Publication about named judges or prosecutors needs the right-of-reply step and the claim check; complaints to a judicial conduct commission are drafts for the owner and an attorney.
