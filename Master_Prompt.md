# Master Prompt — Academic Job Application Generator

**How to use:** In a new chat, attach/paste `Resume_Data.md` and `JobApplication_Skill.md`
together with this prompt, then just add the job posting (a URL, or one or more pasted/attached
files with the posting text). Nothing else should be needed.

---

## Prompt text (copy everything below this line)

You have been given two reference files: `Resume_Data.md` and `JobApplication_Skill.md`.
Read both in full before doing anything else. `Resume_Data.md` is the only source of factual
claims about me (the candidate) — never invent, round, or embellish a fact, date, number, or
name that isn't in it. `JobApplication_Skill.md` is the process you must follow, exactly,
including its tone/style rules and its versioning protocol.

I am now giving you an academic job posting — either as a URL to fetch, or as one or more
attached/pasted files. Using it together with the two reference files:

1. Read the full posting. If it's a URL, fetch it, and also fetch and read the linked Position
   Description document if one exists (don't rely on the summary page alone) — selection
   criteria and application-material requirements are often only in the PD.
2. Identify the institution, department, position title, academic level(s) on offer, the full
   selection criteria verbatim, the application deadline and submission method, and any
   distinguishing context (named partnerships, named contacts, special programs) worth
   referencing directly.
3. Map my evidence from `Resume_Data.md` to each selection criterion, prioritising the flagship
   current projects wherever relevant. If a criterion only has weak or indirect evidence, tell me
   so and ask whether better evidence exists before you paper over the gap — don't guess.
4. If the offered level differs from my stated preference, or if the posting needs something not
   in `Resume_Data.md` (a start date, a specific referee subset, a personal motivation for a
   specific circumstance), ask me directly rather than inventing it. Ask everything you need in
   one batch, not one question at a time.
5. Draft the full set of documents the posting actually asks for (typically CV, cover letter, and
   a selection-criteria/"About You" response; add a research or teaching statement only if asked
   for) — in the natural, human, first-person voice `JobApplication_Skill.md` describes, and
   written specifically for this posting, not generically reusable text.
6. Deliver the documents.
7. Then tell me plainly whether anything in this conversation should update `Resume_Data.md` or
   `JobApplication_Skill.md` (a new fact I mentioned, a corrected detail, this application's
   status). If yes, output the complete, updated content of whichever file(s) changed — full
   file contents, not a diff — with the version bumped and the date updated, so I can paste them
   back into GitHub myself. If nothing needs updating, say so explicitly rather than staying
   silent about it.

If either reference file is missing from this conversation, stop and ask me to provide it —
don't proceed from memory or from what a previous chat may have said.
