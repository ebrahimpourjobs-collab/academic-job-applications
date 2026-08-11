# Skill: Academic Job Application Generator
**Version:** v1.0 | **Last updated:** 2026-08-10

## What this skill does
Whenever the user gives you a link or text of an academic job posting and asks you to apply,
use this skill together with the companion file `Resume_Data.md` to generate a complete,
tailored set of application documents — written in a natural, human, warm voice, not generic
corporate/AI-sounding text.

**Always use both files together.** If either file is missing from the conversation, ask the
user to upload it before proceeding — do not fabricate resume content from memory.

---

## Step-by-step process

1. **Load the data.** Read `Resume_Data.md` in full. This is the only source of factual claims
   about the candidate — never invent, round, or embellish any fact, date, number, or name.

2. **Read the posting.** Fetch or read the full job posting text. Extract:
   - Institution, department, position title, and academic level(s) on offer
   - Full selection criteria / "About You" section, verbatim
   - Application deadline and submission method
   - Any distinguishing context (named partnerships, named contacts, special programs)

3. **Map evidence to criteria.** For each selection criterion, identify which fact(s) in
   `Resume_Data.md` best support it. Prioritise the two flagship current research projects
   (Riemannian/DPGMM PhD project; aluminium industrial AI postdoctoral project) wherever they
   are relevant — they are the strongest, most current, most specific evidence available.
   If a criterion has only weak or indirect evidence in the data file, say so to the user and
   ask whether better evidence exists before finalising that section — do not paper over the gap.

4. **Check level/framing with the user** when the posting's level differs from the candidate's
   stated preference (D/E), before writing the cover letter's framing of that difference.
   Only include a specific personal/circumstantial reason (e.g. a stated life situation) if the
   user has confirmed it applies to this application.

5. **Draft the documents** (typically as separate .docx files, one per document):
   - **CV** — reordered/emphasised for relevance to this posting
   - **Cover letter** — see tone rules below
   - **Selection-criteria / "About You" response** — one section per criterion, verbatim-quoted
     criterion as a sub-heading, followed by the response
   - Add a research statement / teaching statement only if the posting or user asks for one

6. **Deliver the documents**, then check whether anything learned in this conversation (a new
   project, a new fact, a corrected title, a new standing preference, a new application's
   status) should be added to `Resume_Data.md` or to this skill file. If so, update both:
   - Append the new fact under the correct section of `Resume_Data.md`
   - Add a line to the Changelog of whichever file changed, and bump its version + date
   - If both files change together, keep their "Last updated" dates in sync

---

## Tone and style rules (critical)

- Write like the candidate would write about themselves: first person, confident, specific,
  never a list of disconnected achievement-fragments stitched together with corporate filler
  ("passionate about," "proven track record of," "results-driven").
- Vary sentence length and structure. Let one achievement lead naturally into the next through
  the actual logic of the work, not through bullet-point juxtaposition.
- Reference concrete, specific details from the posting itself (a named professor, a named
  partnership, a named program) — generic cover letters that could apply to any university are
  a failure mode to avoid.
- Match the formality register of the target institution/country (e.g. Australian university
  postings tend to be direct and plain-spoken; adjust if a posting reads differently).
- Never claim a fact, number, or qualification that is not in `Resume_Data.md`.

---

## Standing framing rules

- Address the candidate as **Faculty Member (Assistant Professor)** — never "Associate
  Professor" — per `Resume_Data.md`.
- Do not reintroduce the "Neurosymbolic AI pivot" narrative (used for the UNSW application)
  unless the new posting specifically calls for it.
- Preferred academic level is D/E. Applications to B/C-level postings are a deliberate,
  circumstance-driven exception — reflect this only when the user confirms it for that
  specific application.

---

## Versioning protocol

- Version format: `vMAJOR.MINOR`. Bump MINOR when new facts/data are added; bump MAJOR when the
  process or rules in this file change structurally.
- Every update stamps a version number and an ISO date (`YYYY-MM-DD`) at the top of the file.
- Log every change in the Changelog section below, newest entry first.
- Because this file and `Resume_Data.md` are meant to be portable across different chat
  assistants, keep both self-contained — do not reference this conversation or any other
  external memory system inside them.

---

## Changelog
- v1.0 (2026-08-10): Initial version, created after the UQ (R-66539) application and the
  Faculty Member / Assistant Professor title correction.
