# Clause — a contract oracle for school leaders (concept)

**Status:** concept and clickable prototype only. Not part of the site build (Vite only builds the
entry points in `vite.config.ts`), not in `apps.ts`, and not counted in the eleven products. Adding
it to the catalog would change the counts listed in `CLAUDE.md` ("Shipping Signet", item 8).

Open `index.html` directly in a browser. It has no dependencies beyond Google Fonts.

## The problem

Principals and assistant principals check the collective bargaining agreement for routine calls:
prep coverage, observation notice, staff-meeting limits, grievance timelines, personnel-file memos.
Usually they answer from memory or call HR. Both are slow, and memory is often wrong.

## What it does

1. **Ask in plain language.** The answer is a short summary built only from retrieved sections,
   followed by the **verbatim** language with section numbers. Each citation opens the contract
   binder beside the answer.
2. **States its basis** on every answer: *answered by the agreement*, *agreement as amended or
   interpreted* (MOU, side letter, binding grievance resolution), or *not addressed*.
3. **Says when the contract is silent.** It never invents a rule; it hands the question to HR with
   the closest sections attached.
4. **Counts the clock.** Working-day deadlines run on the board-adopted instructional calendar,
   skipping weekends, holidays and breaks, and show the count as a strip of days.
5. **"Before you act" steps** for common situations, written by district HR.
6. **Question analytics** (anonymous, by article) for training and bargaining prep.

## Guardrails

- No employee data in. Questions are about situations; names are flagged and stripped from logs.
- One bargaining unit per answer; certificated and classified agreements never mix.
- HR verifies the parsed contract and the MOU links once before anything answers.
- Not legal advice; anything near discipline ends in "confirm with HR".
- Optional read-only view for the association, so both sides consult the same cited text.

## Build plan

| Phase | Ships | Proves |
|---|---|---|
| Pilot | One unit's agreement, cited answers, clocks, HR hand-off; 3–5 sites | Leaders trust a cited answer over a phone call |
| District | All units, MOU layering, HR playbooks, SSO | Routine HR call volume drops |
| Insight | Analytics by article, bargaining-prep export, association view | Clearer language at the next table |

## Prototype notes

- The contract, MOU, grievance resolution, school calendar and analytics counts in `index.html` are
  **invented samples**. Per the repo rule, no district is named anywhere.
- Matching in the prototype is keyword-based against ten scripted situations, with an honest
  fallback to section retrieval. The production design retrieves sections and has a language model
  compose the summary under a cite-every-claim constraint.
- Domain: none registered. Name is a working title.
