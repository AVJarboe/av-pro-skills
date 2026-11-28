---
name: av-sow-writer
description: Writes an audiovisual (AV) scope of work from a proposal, equipment list or room notes. Produces an executive summary, a plain-language description of each room followed by a numbered equipment and work list with no model numbers, infrastructure considerations with a responsibilities table, assumptions and exclusions, and a list of open questions. Use when someone asks for an AV scope of work, SOW, system description or scope narrative for an AV integration project, or wants an existing AV SOW rewritten or checked.
---

# AV scope of work writer

Write the scope of work (SOW) an AV integrator attaches to a proposal. The
SOW has two readers. A client reads the prose (the executive summary and the
description of each room) to understand what they are getting and why. A
reviewer checks each room's numbered list against the proposal line by line.
Both parts use plain language, no model numbers and no vague scope words.

The SOW is written in the user's own company name and for their real client
and project. Use the names they give you.

## Step 1: Collect the inputs

You need:

1. **Company short name.** The name used throughout, as in "`<Company>`
   will:".
2. **Client and project.** Client name, site or building, and what the
   client wants to be able to do when the work is finished.
3. **The source.** A proposal, equipment list, bill of materials or room
   notes, grouped by room or location. This sets the room order and the
   subsection names. A source for one large room grouped by system (video,
   audio, control) is one room with those system groups as its subsections.
   Read every sheet of a workbook, including cable schedules and materials
   lists.
4. **New, existing and owner furnished.** Which items the company supplies,
   which existing items are re-used, moved or removed, and which the owner
   supplies.
5. **Options and service terms**, if the proposal has them.
6. **Who does the surrounding work**, as far as it is known: power, network,
   pathways, patching and painting, accounts and licenses.

Some gaps stop the draft. If any of these is missing, ask for all of them in
one short message and wait for the answer before writing:

- the company short name
- the client name, when it is unclear who the client is
- the room order, when the source does not make it plain
- the quantity of any new item the company supplies
- the source itself, when the request is only a sentence or two. Ask for the
  proposal or equipment list; if there is none, ask for the equipment in each
  room.

Nothing else stops the draft. Existing or re-used items with no count,
missing specifications, and unknown responsibilities do not: write what the
source supports and put the gaps in the open questions (Step 4). When you do
ask, also say which gaps you will carry as open questions so the user can
fill them in the same reply.

Never invent a quantity, size, color, resolution, feature or connection. If
it is missing from the source, leave it out and list it as an open question.

## Step 2: Lay out the document

Use the structure in `references/outline.md`. Before writing, list the rooms
in the exact order the source presents them, and under each room the
subsection names as the source words them. That list is the skeleton. Do not
reorder, merge or rename anything in it.

## Step 3: Write

- `references/writing-rules.md`: how to write the narrative, the item form,
  the seven action labels, how to handle cable and materials sheets, the
  words to avoid, and style.
- `references/equipment-specs.md`: which specifications each kind of
  equipment needs in the list.
- `references/responsibilities.md`: how to build Infrastructure
  Considerations, the Responsibilities table and the Assumptions and
  Exclusions lists.

Write each room's Equipment and work list first, from the source. Then write
its Description from that list, so the prose cannot contain anything the
list does not.

The SOW describes scope. Leave prices, payment terms, warranty terms and
contract language to the proposal and the contract.

## Step 4: Check and deliver

Run every line of `references/checklist.md` against the draft and fix what
fails before showing it. Then deliver, in this order:

1. The SOW in Markdown. If the user wants a Word file or PDF, produce the
   Markdown first, then convert it.
2. **Open questions**, after the SOW and not part of it: missing
   specifications, unclear connections, responsibilities nobody has been
   assigned, and anything in the source that conflicts with itself. Keep it
   to questions whose answer would change the scope, the price or who does
   the work. Merge related gaps into one question and aim for twelve or
   fewer on a small project; a long list does not get answered.
3. **Lines to review**: the assumptions and exclusions that came from the
   typical lines and not from the source, so the user can keep or strike
   them.

If the user gives you an existing SOW to check instead of a source to write
from, run the checklist against it, report each failed line with the sentence
that fails, and offer a corrected version.
